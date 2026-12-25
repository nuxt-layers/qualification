# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |

| ADR-0001 | capability repositories and composition shells | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | composition supplied persistence and capability owned schemas | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0005 | iam suite | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0005-iam-suite.md) |
| ADR-0006 | polyglot persistence and data store security | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0007 | break glass emergency access | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0007-break-glass-emergency-access.md) |
| ADR-0009 | headless capability layers | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0011 | content rich text help and internationalisation | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0016 | controlled layer specialisation and composition | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | tenant hierarchy and accountable digital control | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | policy governance and commercial entitlements | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | framework independent software architecture | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0022 | cohesive domain architecture and shared information | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| ADR-0004 | documentation placement | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0004-documentation-placement.md) |
| ADR-0008 | independent layer delivery | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0021 | outcome directed machine assisted development | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| Conceptual design | Canonical intended domain scope and behaviour | [Qualification design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/qualification/capability-record.md) |
| Conceptual descriptor | Provided and consumed interface IDs | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/qualification/artefact.json) |
| Architecture standards | Ownership, security, identity, information, privacy, presentation, package and engineering requirements | [Standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards) |
| Architecture models | Composition, persistence, information and responsibility boundaries | [Models](https://github.com/nuxt-layers/architecture/tree/master/docs/architecture) |
| Capability manifest schema | Root declaration shape | [capability.schema.json](https://github.com/nuxt-layers/architecture/blob/master/schemas/capability.schema.json) |
| Infrastructure requirements schema | Provider-neutral resource declaration | [infrastructure-requirements.schema.json](https://github.com/nuxt-layers/architecture/blob/master/schemas/infrastructure-requirements.schema.json) |
| Toolchain schema | Baseline declaration shape | [toolchain.schema.json](https://github.com/nuxt-layers/architecture/blob/master/schemas/toolchain.schema.json) |
| Infrastructure contract | Scoped database, UTC and operational boundaries | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Toolchain catalogue | Current selected toolchain versions | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) |

## Related artefacts

Normative only for accepted compatible owner contracts and their selected scope. Published target facets are interface proposals, not operational evidence. The reconciled provider conceptual records in [Architecture PR #265](https://github.com/nuxt-layers/architecture/pull/265) establish target projections where an owner facet is absent or narrower; actual compatible owner publication and conformance are production activation gates.

| Provider | Public contract | Conceptual design |
|---|---|---|
| iam-integration | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/compositions/iam-integration/compositions-record.md) |
| clock | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/clock/services-record.md) |
| configuration | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/configuration/capability-record.md) |
| error-normalisation | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/error-normalisation/stateless-library-record.md) |
| audit | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/audit/capability-record.md) |
| logging | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/logging/services-record.md) |
| message-queue | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/message-queue/services-record.md) |
| scheduler | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/scheduler/services-record.md) |
| policy | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/policy/capability-record.md) |
| legal-compliance | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/legal-compliance/capability-record.md) |
| privacy | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/privacy/capability-record.md) |
| verification | [CONTRACT.md](https://github.com/nuxt-layers/verification/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/verification/capability-record.md) |
| workflow | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/workflow/capability-record.md) |
| party | [CONTRACT.md](https://github.com/nuxt-layers/party/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/party/capability-record.md) |
| assessment | [CONTRACT.md](https://github.com/nuxt-layers/assessment/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/assessment/capability-record.md) |
| training | [CONTRACT.md](https://github.com/nuxt-layers/training/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/training/capability-record.md) |
| course | [CONTRACT.md](https://github.com/nuxt-layers/course/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/course/capability-record.md) |
| enrolment | [CONTRACT.md](https://github.com/nuxt-layers/enrolment/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/enrolment/capability-record.md) |
| integrations | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/integrations/services-record.md) |
| storage | [CONTRACT.md](https://github.com/nuxt-layers/storage/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/storage/services-record.md) |
| content-security | [CONTRACT.md](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/content-security/services-record.md) |
| notifications | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/notifications/services-record.md) |
| theme-manager | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/theme-manager/presentation-record.md) |
| ui | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/ui/presentation-record.md) |
| observability | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/observability/services-record.md) |
| credentials | [CONTRACT.md](https://github.com/nuxt-layers/credentials/blob/master/CONTRACT.md) | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/credentials/capability-record.md) |

## Informative material

The applicable legal, regulatory, interchange, privacy and accessibility references are identified in the Qualification conceptual design and its governing reviewed resources. No independent regulatory, framework or provider review is asserted here; qualification for the actual jurisdiction and source remains an implementation acceptance requirement.
