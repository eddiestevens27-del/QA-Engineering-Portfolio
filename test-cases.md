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
