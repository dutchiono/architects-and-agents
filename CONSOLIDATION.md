# Architecture repo consolidation

**Keep `architects-and-agents` as the one reference library.** These are design notes, not eight independently deployed services. Keep live implementations and deploy files in their owning project repos. This PR does not archive or delete anything. The operating notes below stand on their own; the deletion candidates are identified by repository, revision, and file path rather than by links.

## What’s worth keeping here

- **Deploy and roll back:** record the exact revision, validate first, then check the route the user actually opens. Keep the previous good release and document how to restore it. Examples: `dutchiono/deployment-architect@7688e8d5d1d0920f7eca6f057e1d0a22c71787e8:WORKFLOWS.md`.
- **Data changes:** test restoration on disposable data, and separate schema changes from release rollback. The database notes are a reference, not a claim that any given project has backups configured. Examples: `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046:WORKFLOWS.md`.
- **Monitor real targets:** distinguish endpoint reachability from a successful end-user flow. Put the actual URLs, ownership and alert criteria in the project’s own runbook, not this library. Examples: `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2:INTEGRATION.md`.
- **Billing and customer experience:** the two repos’ `INTEGRATION.md` files are byte-identical, as are their `WORKFLOWS.md` files. Don’t import the generic examples twice. Keep the short domain summaries. The original paths and revision IDs below identify what a repository backup must preserve.

## Practical handoff for current projects

| Situation | Minimum useful record |
| --- | --- |
| Static or client app deployment | Owner repo and release SHA; hostname and served root or service; a route to check before declaring success; previous release and the exact rollback mechanism. Keep separate static and application deployments independent even when they share a server. |
| Data migration | Name the schema and writer affected. Record the backup or snapshot and the result of restoring to a disposable target before touching live data. Verify representative reads and writes after migration. If the schema is not compatible with the previous release, roll the schema forward or restore the tested backup rather than reverting only the app. |
| Availability | Check the real hostname, certificate, and meaningful route. Record what the response should contain, not just HTTP 200. Test the public path after a routing change, and confirm other sites sharing the host still respond. |
| API routing | Document which service owns each route, whether authentication is required, and what a healthy response looks like. Separate authentication failures from upstream connectivity failures when triaging. |
| Billing / customer records | Keep commercial rules, customer identifiers, and integration details with the implementation. Avoid copying reference defaults into a client app; record the actual provider, event of record, and how a duplicate event is handled. |

These are checklists, not verified statements about any deployment or backup. References to particular vendors, benchmarks, mock API contracts, and generic HR workflows are not operational instructions.

## Review list

The default branches below contained only Markdown at the revisions checked: no executable app or repository-local Actions workflow. The prior import consolidated six overviews, not all their source guides. The exact revision and source paths are recorded independently below. These text references identify what to retain in an independently verified backup before removing any original.

| Original (historical revision) | Guides not imported wholesale | Disposition |
| --- | --- | --- |
| `dutchiono/api-gateway-architect@2453235cf95dcd49fcfc03b5fd758845f53b1516` | `dutchiono/api-gateway-architect@2453235cf95dcd49fcfc03b5fd758845f53b1516:README.md` · `dutchiono/api-gateway-architect@2453235cf95dcd49fcfc03b5fd758845f53b1516:ARCHITECTURE.md` · `dutchiono/api-gateway-architect@2453235cf95dcd49fcfc03b5fd758845f53b1516:INTEGRATION.md` · `dutchiono/api-gateway-architect@2453235cf95dcd49fcfc03b5fd758845f53b1516:WORKFLOWS.md` | Candidate; gateway examples remain reference only. |
| `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046` | `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046:README.md` · `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046:ARCHITECTURE.md` · `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046:INTEGRATION.md` · `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046:WORKFLOWS.md` | Candidate; retain pointers to migration and restore examples. |
| `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2` | `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2:README.md` · `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2:ARCHITECTURE.md` · `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2:INTEGRATION.md` · `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2:WORKFLOWS.md` | Candidate; no monitor or alert schedule is created here. |
| `dutchiono/billing-system-architect@e98e6ae89c20087e1236eaec3e4748311b819737` | `dutchiono/billing-system-architect@e98e6ae89c20087e1236eaec3e4748311b819737:README.md` · `dutchiono/billing-system-architect@e98e6ae89c20087e1236eaec3e4748311b819737:DEPRECATED.md` · `dutchiono/billing-system-architect@e98e6ae89c20087e1236eaec3e4748311b819737:INTEGRATION.md` · `dutchiono/billing-system-architect@e98e6ae89c20087e1236eaec3e4748311b819737:WORKFLOWS.md` | Candidate; confirm the named successor and any inbound links. |
| `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32` | `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32:README.md` · `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32:ARCHITECTURE.md` · `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32:DEPRECATED.md` · `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32:INTEGRATION.md` · `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32:WORKFLOWS.md` | Candidate; confirm the named successor and any inbound links. |
| `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d` | `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d:README.md` · `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d:ARCHITECTURE.md` · `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d:DEPRECATED.md` · `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d:INTEGRATION.md` · `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d:WORKFLOWS.md` | Candidate; confirm the named successor and any inbound links. |
| `dutchiono/deployment-architect@7688e8d5d1d0920f7eca6f057e1d0a22c71787e8` | `dutchiono/deployment-architect@7688e8d5d1d0920f7eca6f057e1d0a22c71787e8:README.md` · `dutchiono/deployment-architect@7688e8d5d1d0920f7eca6f057e1d0a22c71787e8:ARCHITECTURE.md` · `dutchiono/deployment-architect@7688e8d5d1d0920f7eca6f057e1d0a22c71787e8:INTEGRATION.md` · `dutchiono/deployment-architect@7688e8d5d1d0920f7eca6f057e1d0a22c71787e8:WORKFLOWS.md` | Candidate after reviewing external runbooks; no existing canonical summary. |
| [system-architect-agents](https://github.com/dutchiono/system-architect-agents/tree/86ae13a242f0fafd7a3948c6fa5e391fbf7058ab) | [README.md](https://github.com/dutchiono/system-architect-agents/blob/86ae13a242f0fafd7a3948c6fa5e391fbf7058ab/README.md) · [repo-builder-6-summary.md](https://github.com/dutchiono/system-architect-agents/blob/86ae13a242f0fafd7a3948c6fa5e391fbf7058ab/executions/repo-builder-6-summary.md) | Hold until the original repo-builder schedule and its current owner are identified. |

The [February repo-builder log](https://github.com/dutchiono/system-architect-agents/blob/86ae13a242f0fafd7a3948c6fa5e391fbf7058ab/executions/repo-builder-6-summary.md) records an automated batch of four infrastructure architect repos under older names. Treat it as provenance, not proof that the documented systems deployed or that the job is still active.

**Not in this cleanup:** `bushleague-hosting` has deployment manifests, workflows, and scripts. Leave it and client or live application repos alone.

## Original snapshot identities

- `dutchiono/api-gateway-architect@2453235cf95dcd49fcfc03b5fd758845f53b1516`: `README.md`, `ARCHITECTURE.md`, `INTEGRATION.md`, `WORKFLOWS.md`.
- `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046`: `README.md`, `ARCHITECTURE.md`, `INTEGRATION.md`, `WORKFLOWS.md`.
- `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2`: `README.md`, `ARCHITECTURE.md`, `INTEGRATION.md`, `WORKFLOWS.md`.
- `dutchiono/billing-system-architect@e98e6ae89c20087e1236eaec3e4748311b819737`: `README.md`, `DEPRECATED.md`, `INTEGRATION.md`, `WORKFLOWS.md`.
- `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32`: `README.md`, `ARCHITECTURE.md`, `DEPRECATED.md`, `INTEGRATION.md`, `WORKFLOWS.md`.
- `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d`: `README.md`, `ARCHITECTURE.md`, `DEPRECATED.md`, `INTEGRATION.md`, `WORKFLOWS.md`.
- `dutchiono/deployment-architect@7688e8d5d1d0920f7eca6f057e1d0a22c71787e8`: `README.md`, `ARCHITECTURE.md`, `INTEGRATION.md`, `WORKFLOWS.md`.
- `dutchiono/system-architect-agents@86ae13a242f0fafd7a3948c6fa5e391fbf7058ab`: `README.md`, `executions/repo-builder-6-summary.md`.

## Before pruning an original

1. Confirm each candidate has no active Pages or deployment, scheduled workflow outside the repo, or external integration that writes to it. A Markdown-only branch is not proof of no outside dependency.
2. Fix active inbound links to point to this library or the actual implementation. Retain pinned historical links. Verify any successor named by a deprecation note instead of assuming it is current.
3. Recheck the original head SHAs for new material. Verify that the backup can restore all required branches, tags and historical files. Archive if browsable GitHub history should remain; delete only when the owner explicitly wants deletion and the backup and dependencies have been checked. Leave `system-architect-agents` alone until its generating workflow is understood.
