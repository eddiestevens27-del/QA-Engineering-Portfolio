# BUG-001: Interaction Raycast Fails to Detect Ancient Stone

**Project:** Ascension (Unity 6)

**Feature:** Player Interaction System

**Testing Type:** Functional Testing / Debugging / Fix Verification

**Status:** Fixed — Verification Passed

**Severity:** Medium (provisional)

## Description
Samuel was unable to interact with the Ancient Stone despite being positioned nearby and facing the object.

When the player pressed E, the Unity Console displayed:

`Samuel found nothing to interact with.`

## Steps to Reproduce
1. Launch the Ascension test scene in Unity.
2. Enter Play Mode.
3. Move Samuel close to Stone_Platform01.
4. Face the stone.
5. Press E.
6. Observe the Unity Console.

## Expected Result
The interaction raycast detects Stone_Platform01 and executes its interaction method.

The Console displays:

`Samuel inspected: Ancient Stone`

## Actual Result
The interaction did not execute.

The Console displayed:

`Samuel found nothing to interact with.`

## Investigation
- Verified that the E key triggered the interaction attempt.
- Confirmed that Stone_Platform01 had a Box Collider and InteractableObject component.
- Used Debug.DrawRay and Unity Scene Gizmos to inspect the raycast direction.
- Investigated the raycast's height and distance.
- Lowered Ray Height from 0.5 to 0.
- Increased Interaction Range from 3 to 5 during troubleshooting.

## Root Cause
The investigation indicated that the raycast's original height caused it to miss the stone's collider. The final successful configuration also used a longer interaction range.

## Fix Verification
After adjusting the raycast configuration, the Unity Console displayed:

`Raycast hit: Stone_Platform01`

`Samuel inspected: Ancient Stone`

**Result: PASS**

## Follow-up Testing
- Verify the intended 3-unit interaction range.
- Test interaction outside the maximum range.
- Test interaction while facing away.
- Test interaction with an obstructing object.

## Evidence
- Before-fix screenshot: unsuccessful interaction message.
- After-fix screenshot: successful collider detection and interaction.

## QA Skills Demonstrated
Functional testing, debugging, controlled variable testing, defect documentation, root-cause investigation, and fix verification.

---

# BUG-MAN-001 — Manuscript Opens with Missing Mandatory Scripture Reference

## Defect Information

| Property | Details |
|---|---|
| Application | Ascension |
| Component | Manuscript Interaction System |
| Defect Type | Functional - Data Validation |
| Severity | Medium |
| Priority | High |
| Requirement | REQ-MAN-001 |
| Status | Closed |

## Environment

- Operating System: Windows
- Engine: Unity 6
- Environment: Unity Editor Play Mode
- Language: C#
- Affected Object: Stone_Platform02

## Description

The manuscript opened successfully when its scripture reference field was empty.

Following requirements clarification, the scripture reference was established as mandatory to allow players to locate the corresponding Bible passage.

## Preconditions

- Application is running in Play Mode.
- Ancient Stone is configured with manuscript content.
- Required UI references are assigned.

## Steps to Reproduce

1. Enter Play Mode.
2. Select Stone_Platform02 in the Hierarchy.
3. Clear the Scripture Reference field.
4. Approach and face the Ancient Stone.
5. Press E.
6. Observe the manuscript UI.

## Expected Result

- Manuscript remains closed.
- Developer warning is generated.
- Player controls remain functional.
- No unhandled exceptions occur.

## Actual Result Before Fix

The manuscript opens and displays scripture and devotional content despite the missing mandatory scripture reference.

## Severity and Priority Justification

Severity: Medium

The manuscript's content integrity is compromised, but general gameplay remains functional.

Priority: High

Accurate scripture attribution is central to the application's purpose of encouraging players to explore God's Word independently.

## Original Defect Evidence

![Original defect](screenshots/19-empty-manuscript-content-testing.png)

## Root Cause

The manuscript interaction method validated required UI object references but did not validate scripture reference content before activating the manuscript panel.

## Resolution

Implemented a defensive guard clause using `string.IsNullOrWhiteSpace()` to reject null, empty, and whitespace-only scripture references before manuscript activation.

The application generates a developer warning and exits the method early when invalid content is detected.

## Confirmation Testing

| Test ID | Test Condition | Result |
|---|---|---|
| CT-001 | Empty scripture reference | PASS |
| CT-002 | Whitespace-only scripture reference | PASS |
| CT-003 | Null scripture reference | PASS |
| CT-004 | Valid reference recovery | PASS |

### Empty Reference Confirmation

![Empty reference](screenshots/20-empty-reference-confirmation-testing.png)

### Whitespace Reference Confirmation

![Whitespace reference](screenshots/21-whitespace-reference-confirmation-testing.png)

### Null Reference Confirmation

![Null reference](screenshots/22-null-reference-confirmation-testing.png)

### Valid Reference Recovery

![Recovery testing](screenshots/23-valid-reference-recovery-testing.png)

## Runtime Fault Injection

Temporary C# test instrumentation was used to inject a genuine null string at runtime.

Console evidence verified the injected null value.

The application rejected the invalid content without reporting a NullReferenceException.

Temporary test instrumentation was removed following execution.

## Regression Testing

| Test Category | Executed | Passed | Failed |
|---|---:|---:|---:|
| Confirmation Testing | 4 | 4 | 0 |
| Final Regression Testing | 8 | 8 | 0 |
| Total | 12 | 12 | 0 |

Regression testing verified player control restrictions, manuscript closure, control restoration, dynamic content retrieval, and Console behavior.

## Defect Closure

Status: CLOSED

Confirmation testing verified that the identified defect was resolved.

Regression testing identified no adverse effects within the tested functionality.

## Testing Limitations

- Testing was performed in Unity Editor Play Mode.
- Standalone executable behavior was not verified.
- Scripture reference formatting and biblical accuracy were outside the scope of this fix.

---
