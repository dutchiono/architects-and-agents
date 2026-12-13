# Architects and Agents

One reference library for Dutch Iono’s architecture notes. This is not a collection of deployed products. Code, configuration, and runbooks for running systems belong with the project they operate.

Start with the [consolidation guide](CONSOLIDATION.md) for useful operating notes, pinned source links, and the exact archive review list.

## Historical records

The [history index](history/README.md) preserves dated portfolio and documentation records. These are not current deployment or automation instructions.

## Reference material

### Integrated designs

- [Content management design](consolidated/content-integrated-system.md)
- [Community and feedback design](consolidated/community-integrated-system.md)

These are reference designs, not separately maintained runtimes.

- [Finance](finance-system-architect/README.md)
- [Support](support-system-architect/README.md)
- [Sales](sales-system-architect/README.md)
- [Marketing](marketing-system-architect/README.md)

The six migrated overviews below do not include every guide from the original repositories. See the consolidation guide for source versions and dependency checks.

| Domain | Canonical document | Original repository |
| --- | --- | --- |
| Billing | [Billing architecture](consolidated/billing-system-architect.md) | `dutchiono/billing-system-architect@e98e6ae89c20087e1236eaec3e4748311b819737` |
| Customer success | [Customer experience](consolidated/customer-experience-system-architect.md) | `dutchiono/customer-experience-system-architect@637d3fe6bf477e152143c3a4a62921def5b64d32` |
| Human resources | [HR systems](consolidated/hr-system-architect.md) | `dutchiono/hr-system-architect@cdc4059bbacef642f810512080c7d2bf8a9b4a7d` |
| API gateways | [API gateway](consolidated/api-gateway-architect.md) | `dutchiono/api-gateway-architect@2453235cf95dcd49fcfc03b5fd758845f53b1516` |
| Data architecture | [Database](consolidated/database-architect.md) | `dutchiono/database-architect@0f32b801aafb8818e757ec09d02ce171cc94a046` |
| Observability | [Monitoring](consolidated/monitoring-architect.md) | `dutchiono/monitoring-architect@1f1a7da2568eba2394310c47b4e0cd84ad4d6ac2` |

Keep additions scoped to decisions or procedures someone can reuse. Don’t add new repos for reference-only notes or present sample benchmarks as measured production results.
