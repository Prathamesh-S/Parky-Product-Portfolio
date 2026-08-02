# Parky Product Case Study

## Executive summary

Parky is a focused Android parking-memory product built around one explicit save, transparent GPS accuracy, optional contextual clues, and offline return guidance. It avoids accounts, cloud storage, analytics, advertising, embedded maps, and recurring backend infrastructure.

**Role:** Independent Product Builder  
**Status:** Working Android product validated on a physical device  
**Technology:** React Native, Expo, TypeScript, SQLite, Android integrations

## Product hypothesis

Parking recall is not only a navigation problem. It combines geographic position with visual and textual memory. The working hypotheses were:

1. Explicit saving can be more predictable than automatic parking detection.
2. Accuracy transparency can improve trust.
3. Notes and photographs can complement GPS in garages and repetitive lots.
4. Offline-first operation and no account reduce setup and privacy friction.
5. Android entry points can reduce the effort required to remember to save.

These are informed hypotheses, not findings from completed formal research.

## Journey

1. The user opens Parky or invokes an Android shortcut.
2. Parky requests foreground location permission in context.
3. It gathers fresh fixes for up to six seconds and retains the best result.
4. The accuracy estimate is stored and communicated.
5. The user can add a floor, zone, bay, note, or private photograph.
6. Later, Parky provides distance and directional guidance.
7. The user marks the vehicle found; the record remains in local history.

## Trade-offs

### Explicit saving versus automatic detection

Automatic detection may save the wrong place, require background access, depend on Bluetooth, or increase battery and privacy cost. Explicit saving provides control, while a Quick Settings tile, widget, and launcher shortcuts reduce friction.

### Honest uncertainty versus false precision

A pin can appear exact even when uncertainty covers several parking rows. Parky exposes the operating system's reported accuracy and recommends adding a clue for weak fixes.

### Offline compass versus embedded maps

Bearing and straight-line distance avoid network, SDK, API-key, and recurring-cost dependencies. The limitation is that they cannot understand roads, walls, restricted paths, or multi-floor layouts.

### Local-only versus cloud convenience

SQLite and private app storage support privacy and eliminate account setup. Records cannot be restored across devices and may be lost after uninstall.

## Delivery evidence

- Standalone release APK built.
- APK installed and package presence verified on a Samsung physical device.
- TypeScript validation passed.
- Expo Doctor passed 19 of 20 checks; patch-level dependency drift is documented.
- Quick Settings tile, Home Screen widget, and launcher shortcuts implemented.

## Measurement plan

Appropriate MVP measures include save completion, time to confirmation, weak-accuracy saves supplemented by clues, find-flow completion, perceived confidence, permission denial, and location-acquisition failure.

Because Parky deliberately has no production analytics, future evaluation should use consented local event logging or moderated observation without uploading precise coordinates.

## Next validation step

Conduct problem interviews and task-based usability sessions, test low-signal and permission-denial scenarios, measure save/find funnels, close dependency drift, add geospatial/storage tests, complete accessibility and privacy review, and prepare Play internal testing.
