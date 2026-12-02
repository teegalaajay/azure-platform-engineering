# Architecture

State as of 2026-12-02. This page shows the platform as built and the workload path designed in ADR-0047. Each element
carries a state: **persistent** (in `main`, applied), **ephemeral** (in `main`, applied by hand for a session and then
destroyed) or **designed** (decided in an ADR, not built). Nothing on the request path has been run yet.

## 1. Platform structure

```mermaid
flowchart TB
  subgraph ci["Change path"]
    ws["Workstation"] -->|pull request| gh["GitHub: protected main"]
    gh -->|"plan on PR, hosted runner, Reader"| plan["plan identity"]
    gh -->|"apply after approval"| runner["Self-hosted runner and ADO agent in hub snet-mgmt, ephemeral"]
  end

  subgraph mg["Management group mg-platform: Azure Policy baseline, Deny"]
    subgraph hub["Hub VNet 10.20.0.0/16, eastus2"]
      fw["AzureFirewallSubnet 10.20.0.0/26: Azure Firewall, ephemeral"]
      mgmt["snet-mgmt 10.20.3.0/26"]
      dns["snet-dns-in and snet-dns-out: DNS Private Resolver, ephemeral"]
      pe["snet-pe 10.20.4.32/27: private endpoints, persistent"]
    end
    subgraph dev["Dev spoke 10.10.0.0/16"]
      app["snet-app 10.10.1.0/24"]
      aks["snet-aks-nodes 10.10.8.0/22: AKS, ephemeral"]
    end
    subgraph prod["Prod spoke 10.11.0.0/16"]
      papp["snet-app and snet-data"]
    end
    subgraph shared["Shared services, persistent"]
      kv["Key Vault kv-plat-shared-at01"]
      st["State account stattfstate01"]
      acr["Registry crplatsharedat01, Basic"]
      law["Log Analytics, 0.2 GB per day cap"]
      bv["Backup vault, eastus2"]
    end
    zones["Private DNS zones: blob, vault, acr, linked to hub, dev, prod"]
  end

  subgraph dr["centralus"]
    asr["Site Recovery vault, DR networks 10.40 and 10.41, no peering"]
  end

  runner --> mgmt
  hub <-->|peering| dev
  hub <-->|peering| prod
  app -. "route to firewall, rt-snet-app-dev" .-> fw
  aks -. "designed: rt-snet-aks-nodes-dev" .-> fw
  pe --> kv
  pe --> st
  zones -. "name resolution" .-> pe
  bv -. "protects VMs" .-> asr

  classDef persistent fill:#e8f1fb,stroke:#2b6cb0;
  classDef ephemeral fill:#fff4e0,stroke:#c05621,stroke-dasharray: 4 3;
  class pe,kv,st,acr,law,bv,zones,asr persistent;
  class fw,dns,aks,runner ephemeral;
```

There is no peering between dev and prod, and the firewall denies the flow when a route sends it there (ADR-0007, ADR-0039).
A rebuilt cluster in centralus would need a second hub that does not exist (ADR-0047, decision 8).

## 2. Workload request path (design, ADR-0047)

```mermaid
flowchart LR
  subgraph dev["Dev spoke 10.10.0.0/16"]
    pod["hello-web pod: service account and federated credential"]
    node["AKS node in snet-aks-nodes, route table to the firewall"]
  end
  subgraph hub["Hub VNet 10.20.0.0/16"]
    fw["Azure Firewall"]
    peacr["Endpoint: registry, two addresses"]
    pekv["Endpoint: Key Vault 10.20.4.36"]
  end
  acr["Registry: Premium for the proof only"]
  kv["Key Vault: one secret, hello-web-canary"]
  entra["Microsoft Entra ID"]
  law["Log Analytics workspace"]
  net["Internet"]
  user["User"]

  node -->|"1 image pull, peering route, reasoned"| peacr --> acr
  pod -->|"2 token exchange through the firewall, rule unconfirmed"| fw --> entra
  pod -->|"3 secret read with the Azure token"| pekv --> kv
  pod -->|"4 container logs"| law
  node -->|"5 all other egress"| fw -->|"allowed names only"| net
  user -.->|"designed, not built: DNAT to the load balancer"| fw
```

Steps 1 to 5 are the proofs listed in ADR-0047. Step 1 is expected to skip the firewall because the peering route for
`10.20.0.0/16` is more specific than the default route (reasoned, not read from the node subnet). The dashed line is the
documented public path, which has an asymmetric-routing trap and is not part of the first build.

## 3. Address plan

| Range | Use | Source |
|---|---|---|
| `10.20.0.0/16` | Hub: `AzureFirewallSubnet` `10.20.0.0/26`, `snet-mgmt` `10.20.3.0/26`, `snet-dns-in` `10.20.4.0/28`, `snet-dns-out` `10.20.4.16/28`, `snet-pe` `10.20.4.32/27` | ADR-0007, 0039, 0042, 0046 |
| `10.10.0.0/16` | Dev spoke: `snet-app` `10.10.1.0/24`, `snet-data` `10.10.2.0/24`, `snet-aks-nodes` `10.10.8.0/22` | ADR-0007, 0038 |
| `10.11.0.0/16` | Prod spoke | ADR-0007 |
| `10.244.0.0/16` | AKS pod range (overlay), not routable from the VNet | ADR-0038 |
| `10.30.0.0/16` | Simulated on-premises range | ADR-0042 |
| `10.40.0.0/16`, `10.41.0.0/16` | Disaster recovery network and its test network, centralus, no peering | ADR-0045 |

## 4. What is proven and what is not

| Element | State | Evidence |
|---|---|---|
| Hub, spokes, peerings | persistent, applied | ADR-0007 |
| Firewall, route table on dev `snet-app` | ephemeral, observed once | ADR-0039 |
| AKS with the registry pull | ephemeral, observed once, with the load balancer egress | ADR-0038 |
| Private endpoints for the vault and the state blob | persistent, resolution observed from dev | ADR-0046 |
| Backup restore and Site Recovery test failover for one VM | observed once | ADR-0045 |
| Cluster egress through the firewall, registry endpoint, workload identity, a secret read from a pod | designed | ADR-0047 |
| Public ingress, prod cluster, recovery of a cluster | designed on paper only | ADR-0047 |
