# Parky — Strategy, Roadmap, and Metrics

## Positioning

For Android drivers who want a fast and private way to remember a vehicle, Parky is an offline parking-memory tool that combines an explicit GPS save with human context and return guidance—without accounts, cloud history, or mandatory embedded maps.

## MVP priorities

Prioritised:

- trustworthy save and confirmation;
- visible uncertainty;
- contextual clues;
- offline return guidance;
- local history and low-friction Android entry points.

Deferred pending evidence:

- automatic detection;
- cross-device sync;
- embedded maps;
- social or shared parking;
- monetisation.

## Outcome framework

**Primary outcome hypothesis:** users can confidently recover a saved vehicle with less searching.

Supporting measures:

- save completion rate;
- median time from entry to confirmation;
- location-acquisition failure rate;
- percentage of weak saves supplemented with a clue;
- find-flow completion;
- self-reported confidence and successful recovery;
- permission denial and retry behaviour.

These are proposed measures, not achieved results.

## Evidence-gated roadmap

### Now — release confidence

- Resolve dependency drift and add geospatial/storage tests.
- Test weak signal, permission denial, process death, and sensor limitations.
- Complete accessibility, privacy, production-signing, and Play internal-test work.

### Next — validate the problem and journey

- Five problem interviews and five moderated usability sessions.
- Consent-based measurement of save/find funnels without uploading coordinates.
- Improve language and recovery based on observed failure points.

### Later — evaluate expansion

- Privacy-preserving automatic-detection experiment.
- Optional export/backup only if demanded.
- Monetisation only after repeated use and willingness-to-pay evidence.

No roadmap item is treated as a commitment without supporting evidence.
