# CARINA

**Lightweight smart city digital twin for small municipalities.**

🟡 **Preview** · Scale & Twins cluster · Part of [Vela Tools](https://github.com/vela-tools)

---

CARINA is a digital twin scaled for the realistic municipality: a 2D-first map-based view of city assets, sensors, services, and events, powered by your NGSI-LD broker, deployable in days. No 3D modeling required, no million-euro contract, no vendor lock-in.

For cities of 10,000–500,000 residents that want a unified, navigable view of city data without enterprise budgets.

---

## The problem it solves

"Digital twin" usually means a million-euro project, a 3D city model, and a vendor lock-in contract. For small and mid-sized municipalities, that's out of reach — even though the underlying need (a unified, navigable view of city data) is exactly the same.

CARINA is the digital twin scaled for the realistic municipality: a 2D-first map-based view of city assets, sensors, services, and events, powered by your NGSI-LD broker, deployable in days. No 3D modeling required, no million-euro contract, no vendor lock-in.

---

## Status

🚧 **CARINA is in active development.**

A working version exists internally and is being piloted with a Slovenian municipality. It is not yet production-ready for general release. We're iterating on the map UI, the entity layer system, and the citizen-facing public view with early municipal partners.

This repository serves as the **official home for the FOSS edition** — README, license, contribution guidelines, and issue tracking are live. Source code release follows production readiness.

---

## What's planned

- **Map-first UI** — 2D city map with layered entity visualization (assets, sensors, services, events)
- **Live data layer** — real-time updates from your NGSI-LD broker, no polling required
- **Entity drilldown** — click any pin to see live status, history, related entities
- **Citizen-facing public view** — read-only public map for transparency and engagement
- **Internal admin view** — operations console for municipal teams
- **OpenStreetMap base** — no licensing fees, no vendor lock-in, no proprietary tile servers required
- **Smart Data Model native** — works out of the box with standard city models (Building, Street, ParkingSpot, AirQualityObserved, etc.)

---

## Try the preview

The interactive preview is available on the product page:

→ **[velacontext.com/vela-tools/carina](https://velacontext.com/vela-tools)** *(coming soon)*

The preview demonstrates the planned map UI, entity layers, and the citizen-facing view. We update it as the design evolves with municipal partners.

---

## Request early access

CARINA is open to **municipal partners** — cities and municipalities willing to share feedback, run preview deployments, and shape the roadmap.

If your municipality has an NGSI-LD broker (or is planning one) and you want a workable digital twin without the enterprise contract, we'd love to hear from you.

→ **Request early access:** [velacontext.com/vela-tools](https://velacontext.com/vela-tools)
→ **Email:** info@velacontext.com — subject "CARINA Early Access"

In your request, please share:

- Your municipality and role
- Approximate population
- What city data you currently collect (utility, mobility, environment, etc.)
- What you'd want a digital twin to show your operations team or your citizens

---

## Scope

CARINA is a focused, lightweight digital twin. It integrates with the rest of the Vela suite for everything else:

| For this | Use this |
|---|---|
| Map-based, 2D digital twin for small/mid municipalities | **CARINA** |
| Real-time context API | a Context Broker (protected by [LIBRA](https://github.com/vela-tools/libra-api-gateway)) |
| Data ingestion and transformation | [CASSIOPEIA](https://github.com/vela-tools/cassiopeia-ngsi-ld-mapper) |
| Time-series storage and history queries | [HOROLOGIUM](https://github.com/vela-tools/horologium-temporal-storage) |
| Multi-tenant orchestration (multiple cities, one platform) | [HYDRA](https://github.com/vela-tools/hydra-multi-tenant-orchestration) |
| Bidirectional sync with high-end 3D twin platforms (BIM, IFC) | [COLUMBA](https://github.com/vela-tools/columba-twin-synchronization) |

---

## Editions (planned)

CARINA will follow the same open-core model as other Vela Tools:

| Edition | What it is | Where |
|---|---|---|
| **FOSS** | Free, self-hosted, [EUPL v1.2](LICENSE) | This repository (post-release) |
| **Pro** | Commercial license — advanced features, priority support, SLA | [velacontext.com](https://velacontext.com) |
| **Hub** | Fully managed as part of [Vela Context Data Hub](https://velacontext.com) | [velacontext.com](https://velacontext.com) |

Final feature splits between FOSS and Pro will be announced ahead of GA release.

---

## Why 2D, not 3D

We made an explicit choice: **2D first, 3D never (for this product)**.

3D city models look impressive in vendor demos but consume enormous resources to build, maintain, and run. They require BIM data most municipalities don't have, GPU rendering most browsers struggle with, and procurement processes most municipalities can't navigate.

2D maps are universally understood, run on any device, integrate with OpenStreetMap, and answer 90% of the operational questions a city actually asks. CARINA optimizes for the 90% — and pairs with [COLUMBA](https://github.com/vela-tools/columba-twin-synchronization) for the cases where you do need to integrate with a 3D twin platform.

---

## Contributing

Even before source release, contributions are welcome:

- **Use case feedback** — tell us what your city would want from a digital twin
- **Feature ideas** — open a [feature request](../../issues/new?template=feature_request.md)
- **Municipal partner program** — see [Request early access](#request-early-access)

When the source code is released, see [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution process. All contributions require a Developer Certificate of Origin (DCO) sign-off (`git commit -s`).

---

## Community

- **Issues:** [GitHub Issues](../../issues)
- **Discussions:** [GitHub Discussions](../../discussions)
- **Newsletter:** [velacontext.com/newsletter](https://velacontext.com/newsletter) — get notified when source releases
- **General contact:** info@velacontext.com
- **Security:** security@velacontext.com (see [SECURITY.md](SECURITY.md))

---

## License

CARINA FOSS edition will be licensed under the **[European Union Public Licence v1.2 (EUPL-1.2)](LICENSE)** — an OSI-approved, EU-developed open-source license available in 23 EU languages.

---

## About

CARINA is part of [Vela Tools](https://github.com/vela-tools) — open-core infrastructure for the NGSI-LD ecosystem, built by [SenLab d.o.o.](https://github.com/senlab) in Ljubljana, Slovenia 🇸🇮.

Learn more at [velacontext.com](https://velacontext.com).
