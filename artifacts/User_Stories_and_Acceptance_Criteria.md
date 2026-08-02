# Parky — User Stories and Acceptance Criteria

## Save a vehicle

**Story:** As a driver, I want to save a fresh location quickly so that I can return to my vehicle later.

**Acceptance criteria**

- Given foreground location permission, when the user saves, then Parky samples fresh fixes for a bounded period and stores the best reported result.
- Given an excellent fix arrives early, when the quality threshold is met, then sampling may finish before the maximum wait.
- Given acquisition fails, when no usable fix exists, then the user sees a recovery message and no false save confirmation.

## Understand accuracy

**Story:** As a driver, I want to know how reliable the saved point is so that I can add context when necessary.

**Acceptance criteria**

- Given a saved fix, then its reported accuracy is visible.
- Given weak accuracy, then Parky recommends adding a floor, zone, bay, note, or photograph.
- Accuracy must not be represented as guaranteed physical precision.

## Add a contextual clue

**Story:** As a driver in a garage or repetitive lot, I want to record details GPS cannot know.

**Acceptance criteria**

- The user can add or update floor, zone, bay, note, and photograph independently.
- Empty optional fields do not block saving.
- Photographs are stored in private application storage and are not uploaded.

## Find the vehicle

**Story:** As a returning driver, I want offline direction and distance so that I can move toward the saved point.

**Acceptance criteria**

- Given a saved record and current location, then Parky displays straight-line distance and bearing.
- Given heading data exists, then the guidance arrow responds to device orientation.
- The interface explains that compass guidance does not account for paths, walls, roads, or floors.
- The user may hand off the saved point to an installed maps application.

## Permission and failure handling

- Permission requests occur in context and explain their purpose.
- Denial does not crash the product and provides a path to retry or settings.
- Missing records, unavailable sensors, and invalid stored data produce controlled states.
