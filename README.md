# Parky — Product Management & Business Analysis Portfolio

Parky is a private, offline-first Android product that helps drivers remember where they parked without creating an account, loading an embedded map, or sending parking history to a backend.

I took Parky from problem framing and JTBD through MVP definition, requirements, prioritisation, implementation, physical-device validation, and release preparation. This public repository presents the product-management and business-analysis evidence behind that work; the application source remains private.

> **Validation status:** Working Android product installed and validated on a physical device. No production users, retention, revenue, or formal customer-research results are claimed.

## Product preview

<p>
  <img src="media/01-onboarding.png" alt="Parky onboarding" width="210">
  <img src="media/02-home-and-help.png" alt="Parky home and help" width="210">
  <img src="media/03-add-clue.png" alt="Add parking clue" width="210">
  <img src="media/05-update-confirmation.png" alt="Parking update confirmation" width="210">
</p>

## Problem

Drivers may remember the general parking area but lose the final distance or contextual detail—floor, zone, pillar, row—that GPS cannot capture reliably. Parky treats parking recall as both a navigation problem and a memory-reconstruction problem.

> When I leave my vehicle somewhere difficult to remember, help me capture enough location and context in a few seconds so I can confidently return later.

## My role

**Independent Product Builder**, covering:

- problem framing, JTBD, target-user hypotheses, and MVP scope;
- competitive and alternative analysis;
- BRD/PRD, business rules, user stories, and acceptance criteria;
- process models, traceability, risks, and validation planning;
- product trade-offs across automation, privacy, cost, and trust;
- React Native/TypeScript implementation and Android integrations;
- physical-device validation and release-readiness assessment.

## Solution delivered

- Fresh high-accuracy GPS sampling for up to six seconds, retaining the best reported fix.
- Visible accuracy and weak-signal guidance instead of false precision.
- Optional floor, zone, bay, note, and private photograph.
- Offline straight-line distance, direction, and compass guidance.
- Optional hand-off to an installed maps application.
- Up to 50 locally stored records with no account or backend.
- Quick Settings tile, Home Screen widget, and launcher shortcuts.

## Key product decisions

| Decision | Rationale | Deliberate trade-off |
| --- | --- | --- |
| Explicit save over automatic detection | Predictable behaviour without background tracking or vehicle pairing | User must remember to save |
| Display GPS uncertainty | Sets honest expectations and prompts contextual clues | Adds information users must interpret |
| Compass-first guidance | Works offline without a map SDK, API key, or recurring cost | Cannot model roads, walls, or floors |
| Local-only storage | No account friction, cloud history, or backend expense | No cross-device restoration |

## Portfolio artefacts

| Artefact | Capability demonstrated |
| --- | --- |
| [Product case study](case-study/Parky_Product_Case_Study.md) | Problem framing, delivery, decisions, and learning |
| [BRD and PRD](artifacts/BRD_and_PRD.md) | Business objective, scope, requirements, and release criteria |
| [User stories and acceptance criteria](artifacts/User_Stories_and_Acceptance_Criteria.md) | Testable delivery requirements and exception handling |
| [Process, traceability, and risks](artifacts/Process_Requirements_and_Risks.md) | BA structure, controls, ownership, and validation |
| [Strategy, roadmap, and metrics](artifacts/Strategy_Roadmap_and_Metrics.md) | Prioritisation, outcomes, and evidence-gated planning |

## Repository boundary

This repository contains no application source code, APK, signing material, precise saved locations, private photographs, secrets, credentials, or user data.
