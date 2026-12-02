# Azure Platform Engineering — Regulated Pharma Reference Platform

A reference implementation of an enterprise Azure platform for a regulated (GxP/SOX-style)
pharmaceutical workload, designed and built to production standards: infrastructure as code,
pull-request change control, identity-based access and documented decisions.

> **Scope and framing.** The company in the scenario is fictional. This is a reference platform
> I designed and built to show how such a platform should be engineered; it is not a production
> system and contains no employer code, systems or data.

## 1. Scenario and requirements

A mid-size pharmaceutical company runs validated (GxP) and financially controlled (SOX)
applications on Azure. Its platform team must provide:

- **Traceable change** — every change is reviewed, recorded and reversible; no manual changes
  in the portal.
- **No standing secrets** — automation authenticates with federated identity; unavoidable
  secrets live in Key Vault.
- **Reproducibility** — any environment can be rebuilt from this repository alone.
- **Separation of environments** — dev and prod isolated by resource group, RBAC scope and tags.
- **Cost control** — persistent foundation at near-zero cost; workloads are ephemeral.

## 2. Target architecture

```mermaid
flowchart LR
  dev["Workstation"] -->|pull request| gh["GitHub: protected main"]
  gh -->|"plan on PR (Reader), apply after approval"| az
  subgraph az["Azure subscription, mg-platform policy baseline"]
    hub["Hub: firewall, DNS resolver, private endpoints, runner and agent"]
    spokes["Dev and prod spokes: VMs, AKS"]
    shared["Shared services: state, Key Vault, registry, workspace, backup and recovery vaults"]
  end
  hub <-->|peering| spokes
  hub --> shared
```

The detailed structure, the workload request path designed in ADR-0047 and the address plan are in
[docs/architecture.md](docs/architecture.md). Section 7 shows what is built today.

## 3. Repository layout

| Path | Purpose |
|---|---|
| `bootstrap/` | Idempotent scripts for what Terraform cannot create for itself (repository settings, state backend, CI identities) |
| `modules/` | Reusable Terraform modules, never applied directly, versioned by tag |
| `platform/` | Root modules: persistent (foundation network, security, cost, agent identity) and ephemeral (self-hosted runner, Azure DevOps agent) |
| `workloads/` | Ephemeral root modules (apply → verify → destroy) |
| `ansible/` | Configuration management: roles, inventories, playbooks |
| `containers/` | Container image sources, one folder per image (Dockerfile, application code, `.dockerignore`) |
| `pipelines/` | Azure DevOps pipelines (auth check, Terraform validate, agent check, multi-stage Terraform deploy and shared templates) |
| `docs/adr/` | Architecture Decision Records |
| `docs/runbooks/` | Operational runbooks for every persistent component |
| `scripts/` | Local helper scripts and the repository consistency checks (Terraform version, shared boot block) |
| `.github/workflows/` | CI workflows (`validate.yml` and `plan.yml` on pull requests; `apply.yml` on merge, on the self-hosted runner) |

## 4. Deploying from zero

1. Build the workstation: `docs/runbooks/workstation-setup.md`.
2. Clone the repository and run `pre-commit install` (hooks are per clone).
3. Apply repository settings: `bootstrap/github-repo-settings.sh`.
4. Create the state backend: `bootstrap/state-backend.sh`.
5. Create the CI identities with OIDC federation: `bootstrap/github-oidc.sh` (GitHub Actions) and `bootstrap/ado-oidc.sh` (Azure DevOps).
6. Apply the persistent roots through pull requests: `platform/foundation/hub`, then the spokes (`dev`, `prod`), `platform/dns`, `platform/management`, `platform/backup`, `platform/security`, `platform/private-endpoints`, `platform/cost`, `platform/registry` and `workloads/storage-demo/prod`. Roots listed in `SKIP_ROOTS` of `.github/workflows/apply.yml` (`platform/agent-identity`, `platform/ado-agent`, `platform/runner`, `platform/aks`, `platform/firewall`, `platform/governance`, `platform/dns-resolver`, `platform/dr`, `platform/dr-replication` and the two dev demo workloads) are applied by hand; the runner, the agent, the AKS cluster, the firewall, the DNS resolver and the replication of `platform/dr-replication` are ephemeral and are destroyed after use; after a resolver destroy, re-apply `platform/foundation/hub` (ADR-0015, ADR-0024, ADR-0038, ADR-0039, ADR-0040, ADR-0042, ADR-0044, ADR-0045, ADR-0046).

## 5. Security model

- Identity first: OIDC for GitHub Actions, workload identity federation for Azure DevOps,
  managed identity for VMs, Entra ID auth for Terraform state (ADR-0002).
- `main` accepts changes only through pull requests; nobody can bypass the ruleset (ADR-0003).
- Every pull request must pass the `validate-gate` check (format, validate and tflint on every Terraform
  directory, with no cloud credentials) before it can merge (ADR-0012).
- Pre-commit hooks on every commit: formatting, validation, tflint, yamllint and `gitleaks`
  secret scanning.
- Terraform state and plan files are treated as secrets and never committed.
- See [SECURITY.md](SECURITY.md).

## 6. Decisions

| ADR | Decision |
|---|---|
| [0001](docs/adr/0001-record-architecture-decisions.md) | Record architecture decisions |
| [0002](docs/adr/0002-secrets-and-identity.md) | Secrets and identity |
| [0003](docs/adr/0003-repository-governance.md) | Repository visibility and change control on `main` |
| [0004](docs/adr/0004-subscription-and-environment-layout.md) | Subscription and environment layout |
| [0005](docs/adr/0005-remote-state-backend.md) | Remote state backend |
| [0006](docs/adr/0006-storage-module-and-environment-roots.md) | Storage module and per-environment root modules |
| [0007](docs/adr/0007-network-topology.md) | Network topology: minimal hub and per-environment spokes |
| [0008](docs/adr/0008-linux-vm-module-and-workload-root.md) | Linux VM module and the vm-demo workload root |
| [0009](docs/adr/0009-storage-network-access.md) | Storage network access (firewall and allow-lists) |
| [0010](docs/adr/0010-platform-key-vault.md) | Platform Key Vault (authorization, network access, protection) |
| [0011](docs/adr/0011-cost-budget.md) | Subscription cost budget in Terraform |
| [0012](docs/adr/0012-validate-workflow.md) | Validate workflow for every Terraform directory |
| [0013](docs/adr/0013-github-oidc-identities.md) | GitHub Actions identities for Azure (OIDC, plan and apply) |
| [0014](docs/adr/0014-plan-on-pull-request.md) | Plan on pull request for every Terraform root |
| [0015](docs/adr/0015-github-runner-and-apply-on-merge.md) | Self-hosted GitHub Actions runner and apply on merge |
| [0016](docs/adr/0016-ansible-practice-target.md) | Ansible practice target outside the platform network |
| [0017](docs/adr/0017-handler-failure-policy.md) | Handler failure policy for playbooks (`force_handlers`) |
| [0018](docs/adr/0018-ansible-role-layout.md) | Ansible role layout, entry playbook and variable policy |
| [0019](docs/adr/0019-ansible-azure-dynamic-inventory.md) | Azure dynamic inventory, dependency pinning and inventory identity |
| [0020](docs/adr/0020-ansible-vault-strategy.md) | Ansible Vault strategy (password in Key Vault, client script, rotation) |
| [0021](docs/adr/0021-ansible-lint-and-molecule.md) | ansible-lint (production profile) and Molecule tests for Ansible roles |
| [0022](docs/adr/0022-ado-azure-identity.md) | Azure DevOps identity for Azure (workload identity federation, manual service connection) |
| [0023](docs/adr/0023-ado-terraform-validate-pipeline.md) | Azure DevOps Terraform validate pipeline (pinned image, verified download, validate-level scope) |
| [0024](docs/adr/0024-ado-agent-identity.md) | Self-hosted Azure DevOps agent: identity, secret access and module structure |
| [0025](docs/adr/0025-terraform-version-source-and-drift-checks.md) | One source for the Terraform version, and checks for text that is written twice |
| [0026](docs/adr/0026-ado-terraform-deploy-pipeline.md) | Azure DevOps multi-stage Terraform pipeline: Build, Plan and a manual Deploy, two identities, one shared sign-in template |
| [0027](docs/adr/0027-ado-environment-approval.md) | An approval check and a Branch control check (`main` only) on the Azure DevOps environment that the Deploy stage targets |
| [0028](docs/adr/0028-ado-terraform-setup-template.md) | One setup template for the checkout and the pinned Terraform install, used by all three jobs |
| [0029](docs/adr/0029-ansible-stage-on-the-agent.md) | Ansible stage on the self-hosted agent: platform target root, standalone pipeline, per-run Ansible install, Key Vault SSH key, host-key trust |
| [0030](docs/adr/0030-e2e-terraform-to-ansible-pipeline.md) | Provision and configure the Ansible target in one pipeline run: allowlisted root parameter, job output variable, `configure` job in the Deploy stage, shared Ansible step template |
| [0031](docs/adr/0031-handoff-artifact.md) | Hand the Terraform output to Ansible through a pipeline artifact: a four-field JSON file replaces the job output variable and is read before the shared Ansible template |
| [0032](docs/adr/0032-pipeline-secret-exposure-controls.md) | Secret exposure controls: a full-history gitleaks scan as part of the required check, a pattern check for shell tracing, `TF_LOG` and wildcard `SecretsFilter` in pipelines, and the masking limits observed |
| [0033](docs/adr/0033-pipeline-failure-handling.md) | Failure handling for the Azure DevOps pipelines: a failure-report step, retries on three safe steps, job timeouts from observed durations and a "Build fails" email subscription |
| [0034](docs/adr/0034-rebuild-drill.md) | Rebuild drill: scope (two ephemeral workload roots and the agent), the agent applied by hand, how the timing is measured, failure-path tests on a throwaway branch |
| [0035](docs/adr/0035-container-image-standards.md) | Container images: Docker Engine from Docker's apt repository pinned and held on the workstation, user in the `docker` group, image source under `containers/`, image baseline (multi-stage, numeric non-root user, `.dockerignore`) |
| [0036](docs/adr/0036-container-registry.md) | Container registry: persistent Basic registry `crplatsharedat01`, public endpoint as an accepted risk until Week 10, role assignments owned by consumer roots, images pushed from the workstation (tag `bootstrap-unscanned` until CI scans) |
| [0037](docs/adr/0037-image-ci-job.md) | Image CI job: hadolint and Trivy as release binaries checked by SHA-256, HIGH/CRITICAL fixable findings fail the job, runs on every pull request, part of `validate-gate` |
| [0038](docs/adr/0038-aks-cluster.md) | AKS cluster: ephemeral root applied by hand, Azure CNI Overlay in the reserved node subnet, user-assigned control-plane identity, `AcrPull` owned by the cluster root |
| [0039](docs/adr/0039-azure-firewall-hub.md) | Azure Firewall in the hub: ephemeral root applied by hand, the firewall in the hub's resource group (Azure requires it), a route table on one dev subnet, dev to hub not inspected |
| [0040](docs/adr/0040-landing-zone-governance.md) | Landing zone governance: management group `mg-platform`, one custom and one built-in policy in an initiative assigned with Deny at the group, root applied by hand |
| [0041](docs/adr/0041-identity-design.md) | Identity design on paper: bootstrap scripts kept with an exit condition, PIM and Conditional Access as design only, one human with a direct role assignment |
| [0042](docs/adr/0042-private-endpoint-dns.md) | Private endpoint DNS: one copy of each privatelink zone in `platform/dns`, linked to the hub and both spokes with `NxDomainRedirect`, resolver subnets in the hub, simulated on-premises range 10.30.0.0/16; amended: ephemeral resolver root `platform/dns-resolver`, inbound endpoint 10.20.4.4, re-apply the hub after a resolver destroy |
| [0043](docs/adr/0043-hybrid-connectivity.md) | Hybrid connectivity on paper: ExpressRoute as the primary path with an active-active site-to-site VPN as the backup, one `GatewaySubnet` in the hub, on-premises DNS forwards the public service names to the resolver inbound endpoint over either link; nothing built |
| [0044](docs/adr/0044-platform-observability.md) | Platform observability: one Log Analytics workspace in `platform/management` with a daily cap and 90-day retention, Key Vault diagnostic settings enforced by a `deployIfNotExists` assignment in `platform/governance`, one alert on the cap, Defender for Cloud read only |
| [0045](docs/adr/0045-backup-and-disaster-recovery.md) | Backup and disaster recovery: a backup vault in `eastus2` with a daily and a 4-hourly policy, a Site Recovery vault in `centralus` with two isolated DR networks; observed recovery figures for one VM (RPO 47 s, test VM booted 3 min 11 s after the test failover started), and the hand actions that stay outside Terraform |
| [0046](docs/adr/0046-private-endpoints-shared-services.md) | Private endpoints for shared services: a hub subnet `snet-pe` (10.20.4.32/27), one endpoint for the platform Key Vault and one for the state account blob service, with DNS records written by zone groups; the registry stays public until it moves to Premium, and public access on the state account stays Enabled as a recorded exception because the CI runners and the workstation have no private path |
| [0047](docs/adr/0047-capstone-architecture.md) | Capstone architecture: one workload path in dev (image pull through a private registry endpoint, workload identity, a secret read over the Key Vault endpoint, logs to the workspace), AKS egress through the hub firewall with a route table of its own, Premium registry for the proof only and then back to Basic, no ingress in the first build; prod and recovery on paper; nothing built |

## 7. Status

| Component | Status |
|---|---|
| Repository governance, quality gates, ADRs | ✅ in place |
| Terraform state backend | ✅ in place |
| Storage module (hardened baseline) with dev/prod roots | ✅ in place |
| Foundation network, Key Vault and cost budget | ✅ in place |
| CI: validate workflow on every Terraform directory, required check on `main` | ✅ in place |
| CI: plan on pull request, read-only OIDC identity | ✅ in place |
| CD: apply on merge, self-hosted runner, `production` approval | ✅ in place; the runner is ephemeral and is rebuilt before an apply run (first apply run succeeded 2026-10-16) |
| Configuration management (Ansible): role, dynamic inventory, Vault, lint and Molecule | ✅ in place, tested against a throwaway sandbox target (ADR-0016 to 0021) |
| Azure DevOps: Azure identity, Terraform validate pipeline, self-hosted agent and its check pipeline | ✅ in place; the agent is ephemeral (ADR-0022 to 0024) |
| Repository consistency checks (Terraform version, shared boot block) | ✅ in place (ADR-0025) |
| Azure DevOps multi-stage Terraform pipeline (Build, Plan, manual Deploy) | ✅ in place; Deploy accepts runs from `main` only (Branch control) and waits for an approval on environment `pipeline-demo-dev` (ADR-0027); the jobs share one setup template (ADR-0028) |
| Azure DevOps Ansible stage: platform target in `snet-app`, configured from the self-hosted agent | ✅ in place; one `ado-terraform-deploy` run provisions the target and configures it with Ansible from the Terraform output (ADR-0030); the agent is applied by hand; both are ephemeral |
| CI: full-history secret scan and a pattern check for risky pipeline steps | ✅ in place; part of the required `validate-gate` (ADR-0032) |
| Azure DevOps pipeline failure handling: failure report, retries, job timeouts, failure email | ✅ in place for `ado-terraform-deploy` (ADR-0033); the email is a personal portal setting; the key-file cleanup after a cancel during the play step is observed (ADR-0034) |
| Rebuild drill: ephemeral workloads and the agent rebuilt from the pipelines, timed | ✅ done once on 2026-11-04 (ADR-0034); two roots rebuilt with 6 m 10 s and 7 m 20 s of run time including approval waits; persistent roots and `storage-demo/prod` not rebuilt |
| Container image `hello-web`: multi-stage, non-root, numeric user | ✅ built and run locally on Docker Engine 29.9.3 (ADR-0035); pushed once to the registry as `bootstrap-unscanned` (ADR-0036); built, linted and scanned in CI on every pull request (ADR-0037); the copy in the registry is still tagged `bootstrap-unscanned` |
| Container registry (Azure Container Registry, Basic): `platform/registry` | ✅ applied 2026-11-06 and in `APPLY_ROOTS`; public endpoint with authentication required (ADR-0036); the only consumer is the ephemeral cluster root, which grants `AcrPull` to the kubelet identity while the cluster exists (ADR-0038) |
| Containers (AKS): `platform/aks` | ✅ built, used and destroyed 2026-11-10; ephemeral, applied by hand, in `SKIP_ROOTS`; pulled `hello-web` with a managed identity (ADR-0038) |
| Azure Firewall and routing: `platform/firewall` | ✅ built, tested and destroyed 2026-11-11; ephemeral, applied by hand, in `SKIP_ROOTS`; a dev VM reached `api.ipify.org` through the firewall and was refused `example.com`; dev to prod and dev to hub were not packet-tested (ADR-0039) |
| Landing zone governance: `platform/governance` | ✅ applied 2026-11-11; persistent, applied by hand, in `SKIP_ROOTS`; management group `mg-platform` holds the subscription, the `platform-baseline` initiative is assigned with Deny, and a storage account with shared key access enabled was refused with `RequestDisallowedByPolicy`; moving the subscription out stopped enforcement (ADR-0040) |
| Private endpoint DNS: `platform/dns` | ✅ applied 2026-11-12; persistent and in `APPLY_ROOTS` (the first CI apply has not run); zones for blob, Key Vault and ACR linked to the hub and both spokes (nine links, `NxDomainRedirect`); a throwaway private endpoint registered its record and resolved to its private IP from a dev VM and through the resolver's inbound endpoint (ADR-0042) |
| DNS Private Resolver: `platform/dns-resolver` | ✅ built, tested and destroyed 2026-11-12; ephemeral, applied by hand, in `SKIP_ROOTS`; about USD 0.50 per hour; inbound endpoint 10.20.4.4, forwarding rule `onprem.internal` to a simulated on-premises server; the `NxDomainRedirect` fallback is not yet observed (ADR-0042) |
| Hybrid connectivity (ExpressRoute and VPN) | 📝 design only, ADR-0043 (2026-11-12); no gateway, circuit or on-premises site exists, no price was read |
| Platform management: `platform/management` | ✅ applied 2026-11-13 from the branch; persistent, in `APPLY_ROOTS` (the first CI apply has not run); workspace `log-plat-shared-at01` (90 days, 0.2 GB per day cap, local authentication off) with a `CanNotDelete` lock; the cap is soft, ceiling about USD 16.56 a month at list price (ADR-0044) |
| Key Vault diagnostics by policy: `platform/governance` | ✅ applied 2026-11-13; a `deployIfNotExists` assignment with a system-assigned identity; a remediation task fixed the existing vault and a new vault received the setting about 1 to 7 minutes after creation; rows land in `AzureDiagnostics`; the compliance report showed no record (ADR-0044) |
| Alert on the daily cap: `platform/management` | ✅ applied 2026-11-13; action group `ag-platform-shared` and a log search rule on the cap event; the rule firing and the email arriving are not tested (ADR-0044) |
| Backup: `platform/backup` | ✅ applied 2026-11-17 from the branch; persistent, in `APPLY_ROOTS` (the first CI apply has not run); vault `rsv-plat-shared-at01` (geo-redundant, Cross Region Restore, immutability `Unlocked`) with a `CanNotDelete` lock and two policies, daily and every 4 hours; a VM was protected, backed up and restored on 2026-11-18 and protection was then removed; the stopped item stays soft-deleted until about 2026-12-02 (ADR-0045) |
| Disaster recovery: `platform/dr`, `platform/dr-replication` | ✅ `platform/dr` applied 2026-11-18; persistent, applied by hand, in `SKIP_ROOTS`; Site Recovery vault `rsv-plat-dr-at01` in `centralus` and two DR networks with no peering; `platform/dr-replication` is ephemeral and was destroyed the same day; enabling took 55 min 22 s, RPO 47 s, test VM booted 3 min 11 s after the test failover started; a real failover, failback and a recovery plan are not built (ADR-0045) |
| Private endpoints: `platform/private-endpoints` | ✅ applied 2026-11-25 from the branch; persistent, in `APPLY_ROOTS` (the first CI apply has not run); endpoints for the platform Key Vault and the state account blob service in the hub `snet-pe`; a dev VM resolved both names to the endpoint addresses and reached them, the workstation still resolves the public addresses; public access stays Enabled on both targets; no registry endpoint (needs Premium); Azure Policy is covered by the governance rows above (ADR-0046, ADR-0042, ADR-0040, ADR-0041, ADR-0044) |
| Capstone architecture | 📝 design only, ADR-0047 (2026-12-02); `docs/architecture.md` has the diagrams; no resource changed |
