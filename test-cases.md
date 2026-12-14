TEST #1 Ascension — Interaction System Test Cases

**Environment:** Unity 6, Windows, Ascension Terrain Prototype

| Test ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| TC-001 | Press E while facing Ancient Stone in successful test configuration | Interaction executes | PASS |
| TC-002 | Raycast intersects Stone_Platform01 | Console identifies collider | PASS |
| TC-003 | InteractableObject component receives interaction | Console displays inspection message | PASS |
| TC-004 | Press E outside interaction range | No interaction occurs | NOT RUN |
| TC-005 | Press E while facing away from stone | No interaction occurs | NOT RUN |
| TC-006 | Place another collider between Samuel and the stone | Interaction does not pass through obstruction | NOT RUN |
| TC-007 | Restore interaction range to 3 units and retest | Interaction succeeds within intended range | NOT RUN |

## Test Execution Summary

**Executed:** 3

**Passed:** 3

**Failed:** 0

**Not Run:** 4

## Notes
The successful interaction path was verified using Unity Console messages. Negative testing, obstruction testing, and final interaction-range verification remain outstanding.

TEST #2 Ancient Manuscript Interaction

### Test Environment
- Application: Ascension
- Engine: Unity 6
- Platform: Windows
- Test Type: Manual Functional Testing
- Environment: Unity Editor — Play Mode

### Test Cases

| Test ID | Scenario | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| AM-001 | Initial UI state | Enter Play Mode | Manuscript remains hidden | Manuscript hidden | PASS |
| AM-002 | Interaction detection | Approach and face Ancient Stone | Interaction prompt appears | Prompt displayed | PASS |
| AM-003 | Open manuscript | Press E while targeting the stone | Scripture and devotional appear | Manuscript displayed | PASS |
| AM-004 | Prompt visibility | Observe UI while reading | Interaction prompt remains hidden | Prompt hidden | PASS |
| AM-005 | Repeated input | Press E while manuscript is open | No additional interaction occurs | No repeated interaction | PASS |
| AM-006 | Close manuscript | Press ESC | Manuscript closes | Manuscript closed | PASS |
| AM-007 | Reopen manuscript | Press E while targeting the stone again | Manuscript reopens | Manuscript reopened | PASS |
| AM-008 | Out-of-range interaction | Close manuscript, move out of range and press E | Manuscript remains closed | Manuscript remained closed | PASS |
| AM-009 | Console verification | Review Console after test execution | No new errors or warnings | Zero errors and warnings | PASS |

### Test Execution Summary
- Total executed: 9
- Passed: 9
- Failed: 0
- Pass rate: 100%

### Test Evidence
![Successful manuscript interaction](screenshots/04-manuscript-interaction-verified.png)

### Known Limitations
- Movement and camera controls remain enabled while reading.
- Interactable objects currently share the same manuscript content.
- Broader gameplay regression testing is pending.
---

TEST #3 Reading Controls — Functional and Regression Testing

### Test Objective

Verify that player movement, jumping, and camera rotation are
restricted while reading a manuscript and restored after closing
it, without introducing regressions to existing functionality.

### Test Environment

- Engine: Unity 6
- Platform: Windows
- Scene: Ascension_TerrainPrototype
- Test Method: Manual Testing
- Test Level: Integration and System Testing

### Testing Techniques

- Functional Testing
- Regression Testing
- Positive and Negative Testing
- State Transition Testing
- Integration Testing

### Preconditions

- Project compiles without errors or warnings.
- Player movement and camera components are enabled.
- Required component references are assigned.
- Ancient Stone is accessible to the player.

### Test Cases and Execution Results

| Test ID | Scenario | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| RC-001 | Movement baseline | Press WASD before reading. | Player moves normally. | Movement operates normally. | PASS |
| RC-002 | Jump baseline | Press Space before reading. | Player jumps normally. | Jump operates normally. | PASS |
| RC-003 | Camera baseline | Hold right mouse button and move mouse. | Camera rotates normally. | Camera rotates normally. | PASS |
| RC-004 | Open manuscript | Approach Ancient Stone and press E. | Manuscript opens. | Manuscript displayed successfully. | PASS |
| RC-005 | Movement restriction | Press WASD while reading. | Player-controlled movement is restricted. | Movement restricted. | PASS |
| RC-006 | Jump restriction | Press Space while reading. | Player cannot initiate a jump. | Jump restricted. | PASS |
| RC-007 | Camera restriction | Hold right mouse button and move mouse while reading. | Camera viewing angle remains unchanged. | Camera rotation restricted. | PASS |
| RC-008 | Close manuscript | Press ESC while reading. | Manuscript closes. | Manuscript closes successfully. | PASS |
| RC-009 | Movement restoration | Press WASD after closing manuscript. | Movement controls are restored. | Movement restored. | PASS |
| RC-010 | Jump restoration | Press Space after closing manuscript. | Jump controls are restored. | Jump restored. | PASS |
| RC-011 | Camera restoration | Hold right mouse button and move mouse after closing manuscript. | Camera rotation is restored. | Camera rotation restored. | PASS |
| RC-012 | Repeated state transitions | Open and close manuscript repeatedly. | Controls consistently restrict and restore. | State transitions operate consistently. | PASS |
| RC-013 | Gravity preservation | Attempt to open manuscript while airborne. | Player continues falling and lands normally while reading. | Unable to establish airborne reading state. | BLOCKED |
| RC-014 | Camera follow preservation | Observe camera following player during airborne reading. | Camera continues following player while reading. | Airborne reading state could not be established. Normal camera following verified after closing manuscript only. | BLOCKED |
| RC-015 | Respawn regression | Close manuscript and fall off island. | Player respawns normally. | Player respawned successfully. | PASS |
| RC-016 | Console verification | Inspect Unity Console after testing. | No new errors or warnings. | Zero errors and warnings observed. | PASS |

### Test Execution Summary

| Metric | Result |
|---|---|
| Total Test Cases | 16 |
| Passed | 14 |
| Failed | 0 |
| Blocked | 2 |
| Pending | 0 |
| Executed Test Pass Rate | 100% |
| Test Execution Coverage | 87.5% |

### Testing Limitations

RC-013 and RC-014 remain blocked because the manuscript
could not be opened while the player was airborne.

A potential cause is that the interaction raycast moves
above the target collider during jumping. This hypothesis
has not been confirmed through further investigation.

These test cases require additional verification when
the necessary test conditions can be established.

### Supporting Evidence

#### Reading Controls Verification

![Reading Controls Verification](screenshots/05-reading-controls-verification.png)

#### Respawn and Interaction Regression

![Respawn Regression](screenshots/06-respawn-interaction-regression.png)

#### Video Evidence

- [Reading State Transitions](screenshots/07-reading-state-transitions.mp4)
- [Reading Controls Regression](screenshots/08-reading-controls-regression.mp4)

### Test Conclusion

All 14 executed test cases passed. No defects were
identified within the executed test scope.

Movement, jumping, camera rotation, manuscript state
transitions, control restoration, and respawn functionality
were successfully verified through manual testing.

Gravity and camera follow preservation during airborne
reading remain unverified.

The feature is partially validated, with additional
testing required to resolve the two blocked test cases.

---

TEST #4 — Manuscript UI: Compatibility and Functional Regression Testing

### Test Objective

Verify that the manuscript UI and close indicator display correctly across multiple screen resolutions and aspect ratios.

Ensure that UI configuration changes do not negatively impact existing manuscript interaction, player movement, jumping, or camera functionality.

### Test Environment

- Application: Ascension
- Engine: Unity 6
- Platform: Windows
- Environment: Unity Editor — Play Mode
- Scene: Ascension_TerrainPrototype
- Testing Method: Manual Testing
- Canvas Render Mode: Screen Space - Overlay
- UI Scale Mode: Scale With Screen Size
- Reference Resolution: 1280 x 720
- Screen Match Mode: Match Width Or Height
- Match Value: 0.5
- Close Indicator Font Size: 18
- Input Devices: Keyboard and Mouse

### Testing Types

- Visual Testing
- Compatibility Testing
- Functional Testing
- Regression Testing

### Preconditions

1. Ascension is loaded in the Unity Editor.
2. Play Mode is active.
3. Samuel is within interaction range of the Ancient Stone.
4. The manuscript can be opened using the E key.
5. The close indicator is configured with a bottom-right anchor.

### Visual Compatibility Test Cases

For each display configuration:

1. Select the specified resolution in the Unity Game View.
2. Open the manuscript by pressing E.
3. Verify manuscript positioning and text readability.
4. Verify that the close indicator remains visible in the bottom-right corner.
5. Inspect the UI for visible clipping or overlapping.

| Test ID | Resolution | Aspect Ratio | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| VC-001 | 3840 x 2160 | 16:9 | UI displays correctly | UI displayed correctly | PASS |
| VC-002 | 2560 x 1440 | 16:9 | UI displays correctly | UI displayed correctly | PASS |
| VC-003 | 1366 x 768 | Approx. 16:9 | UI displays correctly | UI displayed correctly | PASS |
| VC-004 | 1920 x 1080 | 16:9 | UI displays correctly | UI displayed correctly | PASS |
| VC-005 | 1920 x 1200 | 16:10 | UI displays correctly | UI displayed correctly | PASS |
| VC-006 | 1600 x 1200 | 4:3 | UI displays correctly | UI displayed correctly | PASS |
| VC-007 | 2520 x 1080 | 21:9 | UI displays correctly | UI displayed correctly | PASS |

### Functional Regression Test Cases

Execution Resolution: UXGA (1600 x 1200)

| Test ID | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| FR-001 | Press WASD while reading | Player movement is restricted | Movement was restricted | PASS |
| FR-002 | Press Space while reading | Player cannot jump | Player did not jump | PASS |
| FR-003 | Hold right mouse button and move mouse while reading | Camera rotation is restricted | Camera rotation was restricted | PASS |
| FR-004 | Press ESC while reading | Manuscript and close indicator disappear | Both UI elements disappeared | PASS |
| FR-005 | Press WASD after closing manuscript | Player movement is restored | Movement was restored | PASS |
| FR-006 | Press Space after closing manuscript | Jumping is restored | Jumping was restored | PASS |
| FR-007 | Hold right mouse button and move mouse after closing manuscript | Camera rotation is restored | Camera rotation was restored | PASS |
| FR-008 | Face Ancient Stone within range and press E | Manuscript and close indicator reappear | Both UI elements reappeared | PASS |
| FR-009 | Inspect Unity Console | No new errors or warnings | No new errors or warnings observed | PASS |

### Test Execution Summary

| Metric | Result |
|---|---|
| Total Test Cases | 16 |
| Executed | 16 |
| Passed | 16 |
| Failed | 0 |
| Blocked | 0 |
| Execution Coverage | 100% |
| Pass Rate | 100% |

### Visual Evidence

#### 4K UHD — 3840 x 2160

![4K Compatibility](screenshots/09-compatibility-4k.png)

#### QHD — 2560 x 1440

![QHD Compatibility](screenshots/10-compatibility-qhd.png)

#### WXGA — 1366 x 768

![WXGA Compatibility](screenshots/11-compatibility-wxga.png)

#### Full HD — 1920 x 1080

![Full HD Compatibility](screenshots/12-compatibility-fhd.png)

#### WUXGA — 1920 x 1200

![WUXGA Compatibility](screenshots/13-compatibility-wuxga.png)

#### UXGA — 1600 x 1200

![UXGA Compatibility](screenshots/14-compatibility-uxga.png)

#### Ultrawide — 2520 x 1080

![Ultrawide Compatibility](screenshots/15-compatibility-ultrawide.png)

### Test Conclusion

All 16 test cases passed during the final documented execution.

The manuscript UI and close indicator maintained their intended positioning across seven tested display resolutions.

Functional regression testing confirmed that manuscript interaction, movement restrictions, jumping restrictions, camera restrictions, and control restoration continued to function correctly at UXGA following UI configuration changes.

### Testing Limitations

- Visual compatibility testing was performed within the Unity Editor rather than on separate physical displays.
- Functional regression testing was executed at UXGA only.
- Screenshot evidence demonstrates visual results but does not independently verify keyboard or mouse functionality.
- Standalone build compatibility remains unverified.
- Bright-background contrast requires additional testing.
- Previously blocked airborne reading tests RC-013 and RC-014 remain unresolved.

---

# TEST #5 — Dynamic Manuscript Data and Content Validation

## Test Objective

Verify that each interactable Ancient Stone displays its corresponding manuscript content, prevents stale data, and safely handles missing UI references and invalid scripture reference values.

## Test Environment

- Application: Ascension
- Engine: Unity 6
- Platform: Windows
- Environment: Unity Editor Play Mode
- Development Tool: Visual Studio Code
- Language: C#
- Test Type: Manual Testing

## Testing Techniques

- Functional Testing
- Negative Testing
- Equivalence Partitioning
- Exploratory Testing
- Runtime Fault Injection
- Confirmation Testing
- Regression Testing

## Acceptance Criteria

- Each Ancient Stone displays its corresponding manuscript data.
- Previously displayed content must not persist when inspecting another stone.
- Missing UI references must be handled safely.
- Scripture references are mandatory.
- Null, empty, and whitespace-only scripture references must prevent manuscript activation.
- Invalid scripture references must generate a developer warning.
- Player controls must remain functional following rejected interactions.
- Valid manuscript content must remain accessible.

## 1. Baseline Regression Testing

| Test ID | Test Condition | Expected Result | Status |
|---|---|---|---|
| BR-001 | Approach and face Ancient Stone | Interaction prompt appears | PASS |
| BR-002 | Press E | Manuscript opens | PASS |
| BR-003 | Attempt player controls while reading | Movement, jumping and camera rotation restricted | PASS |
| BR-004 | Press ESC | Manuscript closes | PASS |
| BR-005 | Attempt player controls after closing | Controls restored | PASS |
| BR-006 | Reopen manuscript | Manuscript opens normally | PASS |
| BR-007 | Inspect Console | No unexpected warnings or errors | PASS |

## 2. Dynamic Content Testing

| Test ID | Test Condition | Expected Result | Status |
|---|---|---|---|
| DC-001 | Modify scripture reference source data | Updated reference displayed | PASS |
| DC-002 | Inspect scripture text | Correct source text displayed | PASS |
| DC-003 | Inspect scripture reference | Correct source reference displayed | PASS |
| DC-004 | Inspect devotional text | Correct source devotional displayed | PASS |

### Evidence

![Dynamic manuscript data](screenshots/16-dynamic-manuscript-data-verification.png)

![Unique manuscript data](screenshots/17-unique-manuscript-data-verification.png)

## 3. Stale Data Testing

Two interactable stones were configured with distinct test values to verify that the shared manuscript UI retrieves the correct source data.

| Test ID | Test Condition | Expected Result | Status |
|---|---|---|---|
| ST-001 | Inspect Stone 002 | Correct 002 content displayed | PASS |
| ST-002 | Close and inspect Stone 001 | Correct 001 content displayed | PASS |
| ST-003 | Return to Stone 002 | Correct 002 content displayed | PASS |
| ST-004 | Return to Stone 001 | Correct 001 content displayed | PASS |
| ST-005 | Review interaction logs | Logs correspond to inspected objects | PASS |
| ST-006 | Inspect Console | No unexpected warnings or errors | PASS |

No stale manuscript data was observed during the tested transitions.

## 4. Negative and Recovery Testing

| Test ID | Test Condition | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| NT-001 | Remove required UI reference | Manuscript remains closed and warning generated | Expected behavior observed | PASS |
| RT-001 | Restore required UI reference | Manuscript opens normally | Expected behavior observed | PASS |
| NT-002 | Remove scripture reference before requirement clarification | Observe existing behavior | Manuscript opens with blank reference | PASS - Characterization only |

### Missing UI Reference Evidence

[View negative testing recording](screenshots/18-missing-ui-reference-negative-testing.mp4)

### Requirements Clarification

During exploratory testing, the manuscript opened despite having an empty scripture reference.

The scripture reference was subsequently established as a mandatory content requirement because players should be able to locate the corresponding passage in their own Bibles.

The observed behavior was then classified as a defect against the clarified requirement.

- Defect ID: BUG-MAN-001
- Severity: Medium
- Priority: High

### Original Behavior

![Missing scripture reference before fix](screenshots/19-empty-manuscript-content-testing.png)

## 5. Equivalence Partitioning

| Input Partition | Example | Expected Behavior |
|---|---|---|
| Empty string | "" | Reject |
| Whitespace-only string | Three spaces | Reject |
| Null string | null | Reject |
| Non-whitespace content | QA TEST - REFERENCE 002 | Accept |

The validation requirement checks for missing content. It does not validate scripture reference formatting or biblical accuracy.

## 6. Defect Resolution

A defensive guard clause was implemented using the C# method `string.IsNullOrWhiteSpace()`.

The validation executes before manuscript activation and prevents missing scripture references from being displayed.

## 7. Confirmation Testing

| Test ID | Test Condition | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| CT-001 | Empty scripture reference | Reject input, generate warning and preserve player controls | Expected behavior observed | PASS |
| CT-002 | Whitespace-only scripture reference | Reject input and generate warning | Expected behavior observed | PASS |
| CT-003 | Null scripture reference | Reject input safely, generate warning and preserve player controls | Expected behavior observed | PASS |
| CT-004 | Restore non-whitespace reference | Manuscript opens with correct content | Expected behavior observed | PASS |

### Runtime Fault Injection

A temporary Unity ContextMenu method was implemented to assign a genuine null value to the scripture reference during runtime.

The injected value was verified through a Boolean Console log before interaction testing.

The application rejected the missing reference without reporting a NullReferenceException.

Temporary test instrumentation was removed after execution, and normal manuscript functionality was subsequently verified.

### Confirmation Testing Evidence

#### CT-001 - Empty Reference

![Empty reference confirmation](screenshots/20-empty-reference-confirmation-testing.png)

#### CT-002 - Whitespace Reference

![Whitespace reference confirmation](screenshots/21-whitespace-reference-confirmation-testing.png)

#### CT-003 - Null Reference

![Null reference confirmation](screenshots/22-null-reference-confirmation-testing.png)

#### CT-004 - Valid Reference Recovery

![Valid reference recovery](screenshots/23-valid-reference-recovery-testing.png)

## 8. Final Regression Testing

| Test ID | Test Condition | Expected Result | Status |
|---|---|---|---|
| RG-001 | Attempt movement while reading | Movement restricted | PASS |
| RG-002 | Attempt jumping while reading | Jumping restricted | PASS |
| RG-003 | Attempt camera rotation while reading | Camera rotation restricted | PASS |
| RG-004 | Press ESC | Manuscript closes | PASS |
| RG-005 | Attempt player controls after closing | Controls restored | PASS |
| RG-006 | Inspect Stone 001 | Correct 001 content displayed | PASS |
| RG-007 | Inspect Stone 002 | Correct 002 content displayed | PASS |
| RG-008 | Inspect Console | No unexpected warnings or errors | PASS |

## 9. Test Execution Summary

| Test Category | Executed | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Baseline Regression | 7 | 7 | 0 | 0 |
| Dynamic Content | 4 | 4 | 0 | 0 |
| Stale Data | 6 | 6 | 0 | 0 |
| Negative and Recovery | 3 | 3 | 0 | 0 |
| Confirmation | 4 | 4 | 0 | 0 |
| Final Regression | 8 | 8 | 0 | 0 |
| **Total** | **32** | **32** | **0** | **0** |

- Recorded test pass rate: 100%
- Confirmation testing: 4/4 PASS
- Final regression testing: 8/8 PASS
- BUG-MAN-001: Closed

NT-002 is included as a successful characterization test, not as evidence that the original behavior satisfied the subsequently clarified requirement.

## 10. Testing Limitations

- Testing was conducted within Unity Editor Play Mode.
- Standalone executable behavior was not verified.
- Scripture reference formatting and biblical accuracy were outside the scope of this validation.
- Whitespace input was verified through manual execution steps because whitespace cannot be distinguished visually from an empty string.
- Player control results were established through manual execution, not static screenshots alone.
- Previously blocked airborne reading scenarios were not resolved by this test suite.

## Conclusion

Dynamic manuscript data retrieval, missing reference handling, and mandatory scripture reference validation were successfully verified within the tested scope.

Confirmation testing demonstrated that the identified defect was resolved. Regression testing demonstrated that the tested existing functionality remained operational following the fix.

This test suite demonstrates practical experience in requirements clarification, test design, defect investigation, defensive programming, runtime fault injection, test teardown, and defect lifecycle management.

---


