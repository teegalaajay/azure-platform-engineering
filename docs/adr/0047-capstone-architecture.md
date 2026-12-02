# ADR-0047: Capstone architecture: one workload path from image to secret to log, AKS egress through the hub firewall, a Premium registry endpoint for the proof only

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** platform-team (@teegalaajay)
- **Relates to:** ADR-0007 (network ranges); ADR-0010 (platform Key Vault); ADR-0013 (apply identity condition); ADR-0036
  (container registry); ADR-0038 (AKS cluster); ADR-0039 (hub firewall); ADR-0041 (identity design); ADR-0042 (private DNS);
  ADR-0044 (workspace and its daily cap); ADR-0045 (backup and disaster recovery); ADR-0046 (private endpoints for shared
  services); `docs/architecture.md`

## Context

Weeks 1 to 9 built the platform one root at a time, and no workload has used the pieces together. This ADR is the design
for putting one workload, `hello-web` on AKS in dev, through them, and it records the constraints the build must respect.
Nothing is built by this change: it adds documents only. Sources are the ADRs listed above, the code of `platform/firewall`,
`platform/aks`, `platform/registry` and `platform/security` (read), and Microsoft's pages on AKS egress with a
user-defined route and on Azure Firewall with a load balancer (read, not tested). Prices are list prices taken from the
earlier ADRs and were not compared with Cost Management.

The path to prove, in order: the cluster pulls `hello-web` from the registry through a private endpoint; the pod gets an
Entra token through workload identity; it reads one secret from the platform Key Vault through its private endpoint; its
container logs reach the workspace; every other outbound packet passes the hub firewall.

## Options considered and decisions

1. **Scope: one end-to-end path in dev, not a document alone and not every layer built.** No reason recorded. Cost: the
   claim covers one workload in one environment. Prod and recovery stay on paper and are labelled that way (decision 8).
2. **Documentation: two Mermaid diagrams in `docs/architecture.md`** (platform structure; the request path), linked from
   README section 2, which keeps a compact diagram of its own. No reason recorded. Cost: the diagrams are text and can drift
   from the code; each carries an as-of date and a state per element, and nothing checks them automatically. A whiteboard
   version used for practice is not kept in this repository.
3. **How the work is split.** This ADR holds the path and the constraints; it is amended after the build with Observed and
   Unproven sections. Container logs are a constraint only: they go to `log-plat-shared-at01` and must fit the 0.2 GB per
   day cap of ADR-0044; the collection method is chosen after the build, from the measured volume. The identity, its federated
   credential and the role assignment extend `platform/aks`. The route table for the node subnet goes in `platform/firewall`.
   The order firewall-before-cluster is enforced by a `precondition` in `platform/aks` that reads the subnet's route
   association from Azure, as the NSG check of ADR-0038 does, plus one line in the runbook. No reason recorded. Cost: the
   cluster can no longer be built without a billed firewall, and the check is designed, not tested.
4. **Egress: `userDefinedRouting`, with a route table of its own, `rt-snet-aks-nodes-dev`, in `platform/firewall`.** The
   association with `snet-aks-nodes` is an association resource in the same root, the pattern of ADR-0039, so destroying the
   firewall root removes the route with it. The firewall gets an application rule for the `AzureKubernetesService` tag
   from `10.10.8.0/22`; the exact ports and names are taken from the Azure Firewall page for AKS when the rule is written,
   not from memory. This replaces the egress choice and the exit line of ADR-0038 decision 4. Options rejected:
   `loadBalancer` (the cluster would bypass the firewall) and sharing `rt-snet-app-dev` (a change to the `snet-app` routes
   would change the cluster's egress). No reason recorded. Costs: the firewall is on the cluster's critical path, so a
   missing rule stalls or fails the cluster create (reasoned); the two ephemeral roots run together, about USD 1.91 per hour
   at list price (the firewall's 1.25 from ADR-0039 plus ADR-0038's estimate of 0.66 for the cluster, not compared with
   Cost Management); the cluster must be destroyed before the firewall root, or its nodes lose their route (reasoned); and
   the deny rule `deny-dev-to-prod` of ADR-0039 now also covers traffic from the node subnet that reaches the firewall,
   because its source is the whole dev address space (reasoned from the rule's code).
5. **Registry: Premium with a private endpoint in the hub `snet-pe`, owned by `platform/private-endpoints`; Premium for the
   proof only, then back to Basic.** Private endpoints need Premium (read). The list prices of ADR-0046 are 1.6666 per day
   for Premium and 0.1666 for Basic, about USD 1.50 more per day, plus 0.01 per hour for the endpoint, about USD 1.74 per
   day together and about USD 52 over 30 days, which exceeds the USD 50 monthly budget on its own. One registry endpoint
   carries two addresses, one for the registry name and one for each regional data endpoint (read), and the pull needs both;
   whether the zone group writes both records is unproven. The proof runs in this order: push a scanned `hello-web` from the
   workstation, which has no route into the hub; switch public network access off, so a successful pull can only have used the
   endpoint; pull from the cluster; switch access back on. Afterwards the endpoint is removed before the SKU is lowered,
   because Azure probably refuses a downgrade while an endpoint exists (reasoned, not tested). This replaces the SKU and the
   exit line of ADR-0036 decision 2 and the capstone plan in ADR-0046 decision 5. No reason recorded for any of these.
   Costs: the standing platform has no private registry path, only a proven and recorded one; the proof cannot be re-run
   cheaply; and the registry root and the endpoint root change in step on the branch (decision 9).
6. **Workload identity: a user-assigned identity for the workload, its federated credential and one role, all in
   `platform/aks`; the role is Key Vault Secrets User scoped to one secret, `hello-web-canary`.** The credential trusts the
   cluster's OIDC issuer and one service account. The issuer URL belongs to the cluster, so a rebuilt cluster has a new one
   and the credential must be recreated with it (reasoned); that is why it lives in the ephemeral root. The CI apply
   identity can assign only Key Vault Secrets Officer (ADR-0013), so the root stays hand-applied and in `SKIP_ROOTS` (as ADR-0038
   already has it). The secret is created with the CLI outside Terraform, like `ado-check-canary`, and is a documented
   exception to the no-hand-fix rule. Rejected: the role on the whole vault, which also holds the Ansible vault passwords and
   the ADO agent PAT; and a separate vault for the workload, which adds a vault, 90-day purge protection, a firewall, an
   endpoint and DNS. No reason recorded. Costs: the secret must exist before the assignment; secret-level scope is believed
   to be supported and was not confirmed for this vault.
7. **Ingress: none on Day 3.** `hello-web` is a ClusterIP service, tested from another pod or with `kubectl port-forward`.
   With `userDefinedRouting` AKS creates a standard load balancer only when the first service of type LoadBalancer is
   deployed, with a public IP for inbound requests and no outbound rules (read). No LoadBalancer service means no load
   balancer and no public IP. The documented public path is a DNAT rule on the firewall to the load balancer frontend (read).
   It has a known trap: a public load balancer behind the firewall can cause asymmetric routing, because the stateful
   firewall drops the returning packet, and the documented fix without a NAT Gateway is a route for the firewall's public IP
   that goes through the Internet (read). That path is the designed next step and is not built. No reason recorded. Cost: the
   request-path diagram has no user entry point and shows the designed path dashed.
8. **Prod and recovery stay on paper.** Prod repeats the dev pattern with its own spoke (`10.11.0.0/16`), its own route
   table and its own cluster; there is no dev-to-prod peering and the firewall denies the flow (ADR-0007, ADR-0039). The
   recovery objectives of ADR-0045 were measured for one VM, not a cluster. The cluster is stateless by design (no volumes
   in `hello-web`, reasoned) and recovers by rebuild from Terraform, not by failover. The gaps in that statement, each
   listed as a gap: centralus holds only the Site Recovery vault and the two DR networks of ADR-0045 (no peering, no route,
   no firewall), so a rebuild there needs a second hub that does not exist; the registry has no second-region copy and the
   image would be rebuilt from `containers/hello-web` in CI; the platform vault is single-region as coded, and Azure's own
   redundancy for vaults was not read; no rebuild time exists for a cluster, and the build gives one number for dev. No reason
   recorded. Cost: an honest "designed, not proven" answer to the recovery question.
9. **Apply lists and floors; how the Premium state reaches `main`.** No new root: `platform/aks` and `platform/firewall` stay
   in `SKIP_ROOTS`, and the floors of `plan.yml`, `validate.yml` and `pipelines/ado-terraform-validate.yml` do not change.
   `platform/private-endpoints` is in `APPLY_ROOTS` and the registry SKU is a fixed value in code (ADR-0036), so an endpoint
   merged while the registry is Basic would fail on the runner after approval. The Premium and endpoint changes therefore
   stay on the build branch and are applied by hand; the pull request that merges carries the end state (Basic, no
   endpoint), the evidence in an amended version of this ADR, and the exact change as a diff in the runbook. Rejected: merging
   both behind a variable that defaults to off. No reason recorded. Costs: `main` has no code that reproduces the proof
   without applying the diff by hand, and the branch must not be deleted or forgotten while the Premium state is live.

## What the build must show

1. The cluster nodes have the route table, and an effective-routes read shows `0.0.0.0/0` to the firewall and the hub range
   on the peering route (reasoned that endpoint traffic therefore skips the firewall).
2. The cluster creates with the `AzureKubernetesService` rule, or fails with a message that names the missing rule.
3. The registry endpoint's records: both addresses resolved from a node, or the missing one named.
4. A pull succeeds with public access off, and is refused or fails with it off and no endpoint reachable.
5. The token exchange from the pod works through the firewall, or the rule that was missing is named.
6. The secret `hello-web-canary` is read from the pod over `10.20.4.36`; a second secret, `ado-check-canary`, is refused.
7. Container logs land in `log-plat-shared-at01` and the day's volume is read against the 0.2 GB cap.
8. Teardown in order (cluster, firewall root, endpoint, SKU back to Basic) with `az group exists` and a resource list of the
   hub group; the cost of the session read afterwards.

## Open before the build

- **A scanned image to pull.** ADR-0036 says nothing should run `bootstrap-unscanned`, and the CI image job builds and scans
  but does not push. The build pushes a scanned build from the workstation; its tag and provenance are recorded with it.
- **Whether the Entra token endpoint needs its own firewall rule.** Unknown; the proof in item 5 settles it.

## Reasoned, not tested

- Traffic from the cluster to the hub endpoints follows the peering route for `10.20.0.0/16`, which is more specific than
  the default route, so it does not pass the firewall. ADR-0039 read effective routes for `snet-app`; none were read for the
  node subnet.
- Pod traffic leaves the node translated to the node address, so firewall rules match the node subnet.
- The endpoint connection is not subject to the vault's firewall (Deny, bypass None). ADR-0046 lists this as unproven; the
  pod's secret read is the first test.
- A route table with the default route and the endpoint private DNS zones, linked to dev already (ADR-0042), are enough for
  the nodes to resolve and reach both endpoints.

## Unproven

- Everything in What the build must show: nothing in this ADR has been run.
- A workload identity token exchange of any kind (open since ADR-0038).
- The cluster cost, with or without the firewall, against Cost Management; the data processing price of the firewall.
- The first CI apply of `platform/private-endpoints`, and what a registry endpoint does to its plan.
- Secret-level RBAC scope for a Key Vault secret on this vault.
- Prod, DNAT ingress, a cluster rebuild in centralus, and the recovery time of a cluster.

## Consequences

- A build session costs about USD 1.91 per hour for the firewall and cluster plus about USD 1.74 for the day's Premium
  registry and endpoint, so about USD 9.40 for four hours at list price, before data processing.
- The cluster root depends on the firewall root being applied first, and the firewall root on the cluster being destroyed
  first. Both are hand-applied; the runbook carries the order.
- The platform has a recorded private registry path that is not standing. A reader who wants the proof reads the amended
  version of this ADR.
- ADR-0036, ADR-0038 and ADR-0046 get a one-line pointer to this record; their decisions are not edited.
