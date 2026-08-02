# Parky — Process, Traceability, and Risks

## AS-IS problem process

Park vehicle → rely on memory or take an unstructured photo → return later → search general area → reconstruct floor/row/landmarks → find vehicle or continue searching.

Key failures include no deliberate record, stale photographs, inaccurate pins, weak connectivity, and missing garage context.

## TO-BE process

Park vehicle → invoke Parky → capture fresh location → inspect accuracy → add clue if needed → receive confirmation → later open saved record → follow offline guidance and clues → mark found.

## Example traceability

| Requirement | User need | Validation |
| --- | --- | --- |
| Fresh best-fix sampling | Avoid stale or unnecessarily weak coordinates | Physical-device save test under varied signal |
| Accuracy visibility | Understand uncertainty | UI inspection and weak-fix scenario |
| Optional clue fields | Capture garage context | Create/edit/persistence tests |
| Offline guidance | Work with weak connectivity | Airplane-mode return-flow test |
| Local-only storage | Protect parking history | Storage and network-behaviour inspection |

## Key risks and controls

| Risk | Impact | Control / response |
| --- | --- | --- |
| Weak or indoor GPS | Guidance points to a broad area | Expose accuracy and prompt contextual clues |
| User forgets to save | No usable record | Quick Settings tile, widget, shortcuts; test reminder concepts later |
| Compass interference | Misleading direction | Pair bearing with distance and caveat sensor limitations |
| Device loss or uninstall | Record unavailable | State local-only limitation; evaluate optional export later |
| Background-location pressure | Privacy, battery, policy risk | Keep MVP explicit and foreground-only |
| False confidence | User trusts an imprecise point | Avoid exact-looking claims; communicate uncertainty |

## Responsibility model

The independent builder owns product decisions, requirements, delivery, and validation. Testers provide observed behaviour and feedback. Android and Play policies constrain permissions, signing, disclosures, and release practices.
