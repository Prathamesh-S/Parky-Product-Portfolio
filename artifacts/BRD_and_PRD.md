# Parky — BRD and PRD

## Business requirements

### Objective

Help Android drivers reliably reconstruct a parked vehicle's location and context without requiring an account, network connection, or cloud location history.

### Business value

- Reduce the anxiety and search effort associated with unfamiliar parking areas.
- Differentiate through privacy, focus, and offline operation.
- Avoid recurring backend and map-API costs.
- Provide a small, testable product before considering automation or monetisation.

### Stakeholders

- Driver / end user
- Product owner and builder
- Android platform and permission system
- Play Store review and policy stakeholders
- Future testers and accessibility reviewers

## Product requirements

### In scope

- Contextual foreground-location permission.
- Fresh GPS sampling and best-fix selection.
- Accuracy display and weak-signal warning.
- Optional structured and free-text clues.
- Private photograph stored locally.
- Offline distance, direction, and compass guidance.
- Local history capped at 50 records.
- Quick Settings, widget, and launcher entry points.
- Optional external map hand-off.

### Out of scope for MVP

- User accounts and cloud synchronisation.
- Background location tracking.
- Automatic parking detection.
- Embedded map SDK.
- Social sharing or public parking history.
- Advertising or paid subscription.

### Non-functional requirements

- Saved records and photographs remain on-device.
- The product must communicate GPS uncertainty honestly.
- Core save and guidance journeys must work without data connectivity.
- Permission denial, location failure, and missing-sensor conditions require understandable recovery states.
- No secret, coordinate, or photograph may be included in logs or public documentation.

## Release criteria

- Save, edit, view, guide, mark-found, and history journeys pass on a physical Android device.
- Weak GPS, permission denial, and location failure paths are handled.
- Stored photographs remain inside private application storage.
- Production signing, privacy disclosures, accessibility checks, and Play internal testing are completed before public release.
