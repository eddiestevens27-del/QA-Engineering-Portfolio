# Technical Investigations

This document records technical investigations performed during the development and testing of Ascension.

The purpose is to demonstrate evidence-based troubleshooting, hypothesis-driven testing, variable isolation, and defect analysis.

---

## TI-001 — Manuscript UI Scaling and Readability Investigation

### Investigation Environment

- Application: Ascension
- Engine: Unity 6
- Platform: Windows
- Environment: Unity Editor
- Scene: Ascension_TerrainPrototype
- Components: Canvas Scaler, Rect Transform, TextMeshPro
- Testing Method: Manual and Exploratory Testing

### Investigation 1 — Missing Close Indicator

#### Observed Behavior

The [ESC] Close indicator appeared to be missing while the manuscript was open at Full HD resolution.

#### Initial Hypothesis

The close indicator might have been incorrectly positioned or rendered outside the visible UI area.

#### Investigation

- Inspected the CloseIndicator configuration.
- Verified its bottom-right anchor and positioning.
- Maintained the same screen resolution.
- Reduced the Game View zoom from 1.3x to 0.48x.

#### Actual Result

The close indicator became visible after the entire rendered frame was displayed.

#### Conclusion

The evidence supports Game View cropping as the explanation for the apparent missing indicator.

An application rendering defect was not established.

---

### Investigation 2 — Inconsistent UI Scaling

#### Observed Behavior

The manuscript occupied a progressively smaller proportion of the screen as the display resolution increased.

Text readability decreased noticeably at QHD and 4K within the fitted Editor preview.

#### Configuration Analysis

The Canvas Scaler was configured to use Constant Pixel Size.

The manuscript maintained dimensions of 650 x 400 pixels regardless of the tested resolution.

| Resolution | Manuscript Width Coverage |
|---|---:|
| 1366 x 768 | 47.6% |
| 1920 x 1080 | 33.9% |
| 2560 x 1440 | 25.4% |
| 3840 x 2160 | 16.9% |

These percentages were calculated using the manuscript width relative to the screen width.

#### Corrective Configuration

| Property | Updated Value |
|---|---|
| UI Scale Mode | Scale With Screen Size |
| Reference Resolution | 1280 x 720 |
| Screen Match Mode | Match Width Or Height |
| Match | 0.5 |
| Reference Pixels Per Unit | 100 |

#### Confirmation Testing

| Resolution | Expected Scale Factor | Observed Scale Factor | Status |
|---|---:|---:|---|
| 1366 x 768 | Approx. 1.067 | 1.06692 | PASS |
| 1920 x 1080 | 1.5 | 1.5 | PASS |
| 2560 x 1440 | 2.0 | 2.0 | PASS |
| 3840 x 2160 | 3.0 | 3.0 | PASS |

#### Conclusion

The updated Canvas Scaler configuration provided consistent proportional scaling across the four tested resolutions.

The manuscript occupied approximately 50.8% of the screen width at the tested 16:9 resolutions.

No C# modifications were required.

---

### Investigation 3 — Blurry Text During Aspect Ratio Testing

#### Observed Behavior

The manuscript text appeared blurry when using the dynamic 16:10 Game View aspect ratio.

#### Hypothesis

Low rendering resolution and Game View preview scaling might be contributing to reduced text clarity.

#### Investigation

1. Inspected the Game View display configuration.
2. Disabled Low Resolution Aspect Ratios.
3. Observed an improvement in text clarity.
4. Created a fixed resolution of 1920 x 1200.
5. Maintained the 16:10 aspect ratio.
6. Adjusted the Game View zoom to display the entire frame.
7. Reassessed text clarity.

#### Observed Results

| Variable | Before | After |
|---|---|---|
| Aspect Ratio | 16:10 | 16:10 |
| Render Resolution | Approx. 823 x 514 | 1920 x 1200 |
| Game View Zoom | 1.0x | 0.43x |
| Text Clarity | Blurry | Clearer |
| Application Configuration | Unchanged | Unchanged |
| C# Scripts | Unchanged | Unchanged |

#### Root Cause Assessment

The evidence suggests that the test environment contributed to the observed blurriness.

However, rendering resolution and Game View zoom both changed during the investigation.

Therefore, the exact root cause was not conclusively established.

The improvement at the same aspect ratio weakens the hypothesis that the aspect ratio itself caused the blurriness.

#### Recommended Follow-Up

Independently vary Game View zoom while maintaining a fixed rendering resolution and consistent application configuration.

Repeat the test and return to the original baseline to evaluate reproducibility and reversibility.

This follow-up investigation has not yet been executed.

---

### Investigation 4 — Close Indicator Readability

#### Observed Behavior

The close indicator remained relatively small after implementing adaptive UI scaling.

#### Improvement

Increased the TextMeshPro font size from 13 to 18 while retaining the existing UI positioning and Canvas Scaler configuration.

#### Variable Identification

- Independent Variable: Font size
- Dependent Variable: Close indicator readability
- Controlled Variables: Display resolution, Canvas Scaler, font color, anchors, pivot, and Rect Transform dimensions

#### Actual Result

The close indicator appeared more readable and maintained its intended bottom-right positioning.

No visible clipping, wrapping, or overlapping was observed across the seven tested display configurations.

#### Visual Evidence

![Ultrawide UI Verification](screenshots/15-compatibility-ultrawide.png)

![4K UI Verification](screenshots/09-compatibility-4k.png)

---

### Final Regression Testing

Functional regression testing was performed at UXGA (1600 x 1200) to verify that UI configuration changes did not negatively impact existing gameplay functionality.

The reading UI state is a dependency of player movement, jumping, and camera rotation.

| Testing Category | Executed | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Visual Compatibility | 7 | 7 | 0 | 0 |
| Functional Regression | 9 | 9 | 0 | 0 |
| Total | 16 | 16 | 0 | 0 |

Detailed test cases and execution results are available in [Test Cases](test-cases.md).

### QA Techniques Applied

- Hypothesis-Driven Troubleshooting
- Variable Isolation
- Baseline Testing
- Confirmation Testing
- Regression Testing
- Compatibility Testing
- Test Environment Analysis
- Component Dependency Analysis
- Evidence-Based Defect Assessment

### Testing Limitations

- Visual compatibility was evaluated within the Unity Editor.
- Functional regression was executed at UXGA only.
- Native-display readability and standalone build compatibility remain unverified.
- Text contrast across different environmental backgrounds requires additional testing.
- The exact cause of the blurry preview remains unconfirmed.
- Previously blocked airborne reading tests remain unresolved.
- A Unity domain reload hang occurred during testing. Restarting the Editor allowed testing to resume, but its root cause was not established.

### Lessons Learned

Unexpected behavior does not automatically establish an application defect.

Test environment configurations must be investigated before assigning a root cause.

Changing multiple variables simultaneously can introduce confounding factors that reduce confidence in causal conclusions.

UI configuration changes can also require functional regression testing because application components may depend on UI state.

Accurate QA documentation must distinguish verified results, observations, hypotheses, and unresolved issues.

---
