# TEM agent run: Task 2: SAED pattern of the Au specimen for phase, d-spacing and orientation

**Overall: FAILED** · duration 546 s · LM calls 59 · CLI-reported cost $1.24

## Verified step results

| # | Step | Result | Actions | Verifier evidence |
|---|------|--------|---------|-------------------|
| 1 | Bring up the operator UI | PASS | 3 | "Control panel (F7)" lists "FILAMENT [H] - + 1.10", "HT [V] - + 200 kV", "INTENSITY [I] - + 21.2 /m". "Control PC and camera (F8)" shows "Instrument controls" expanded with "TEMTWIN Control · 03-au-hrtem", "Magnification |
| 2 | Record the starting state and view the specimen | FAIL | 8 | "Instrument controls" header is collapsed; "Acquiring · 1.00 s · auto contrast"; left panel shows the camera image with a faceted edge and the right panel the FFT. The operator claim only states "left-clicked (548,114) x |
| 3 | Shorten exposure and spread the beam before diffraction | PASS | 14 | "EXPOSURE [E] - + 0.086 s"; "Acquisition 0.09 s · 66%"; "Intensity (C2) 20.75 /m"; "Dose rate 3.41 e/Å²/s"; status "Ready"; progress bar "Acquiring · 0.09 s · auto contrast". No "Camera saturated" or "CCD BURN" text is v |
| 4 | Insert the selected-area aperture | PASS | 7 | Live image shows a circular bright disc (about 600-765 px x) with a sharp edge on a black background, with "100 nm" scale bar. The SA AP button at the bottom of the console shows a green LED above the "SA AP" label. Cont |
| 5 | Switch to diffraction mode | FAIL | 12 | "Acquiring · 0.11 s · auto contrast"; "MAG / CAM L [M] - + 250 mm"; "FOCUS [F] diff +0 mm". The live image shows one bright central spot on a noisy dark background with a faint diffuse streak. The DIFF button has a green |
| 6 | Record and describe the SAED pattern | SKIP | 0 | skipped after a critical failure |
| 7 | Return to image mode | SKIP | 0 | skipped after a critical failure |
| 8 | Check the session report | SKIP | 0 | skipped after a critical failure |

## Agent's report

# Run Report: Task 2 – SAED of Au specimen (200 kV TEMTWIN)

## Summary
- **Result: FAIL.** The run stopped at step 5 of 8 (diffraction mode switch). Steps 6–8 were skipped after a critical failure.
- **No SAED pattern was recorded.** No ring or spot radii were measured, and no camera length was recorded for indexing beyond the 250 mm reading below.
- **Final known settings:** HT 200 kV, FILAMENT 1.10, SPOT 100 /m, INTENSITY (C2) about 20.75 /m, EXPOSURE 0.086 s (last set via the Control panel), DIFF ON, camera length 250 mm, SA AP inserted (100 nm). The instrument was **left in diffraction mode**, because the return-to-imaging step never ran.
- **Closing Session report (CCD burn 0, Vacuum OK) was not checked.**

## Step-by-step results
1. **t2_setup_ui – passed** (3 actions). F7 and F8 windows were opened and Instrument controls expanded. Verified: FILAMENT 1.10, HT 200 kV, INTENSITY 21.2 /m, Mag 500000 x, Defocus 0 nm, beam current 1.89 nA, dose rate 185.02 e/Å²/s. Minor: the operator misquoted the live Acquisition progress percentage (54% vs 72%), which has no effect on the criteria.
2. **t2_survey – failed** (8 actions, budget exhausted). The live image and FFT were visible, but the operator recorded no readouts and gave no specimen description. Seven repeated clicks on the Instrument controls header left it collapsed. The verifier noted the particle corner sits at the left edge, so the particle is not centred. Screen values seen at the time: Spot 100 /m, HT 200 kV, 1.00 s acquisition, emission 48 µA (wear 1.3x), specimen au-np. The run continued despite this failure.
3. **t2_protect_ccd – passed** (14 actions). EXPOSURE was reduced to 0.086 s (Acquisition 0.09 s). INTENSITY was lowered from 21.2 to about 20.75 /m. Dose rate fell from 185.02 to 3.41 e/Å²/s. The first verification was rejected because the EXPOSURE row was not visible and there was no baseline. After 3 more INTENSITY presses and a scroll to the EXPOSURE row it was verified. No saturation or CCD BURN alert was shown. The verifier noted Peak dose was very high (about 61,000 e/Å²), so the beam may not be well spread. The intensity change was small (about 0.45 /m in total).
4. **t2_insert_sa_aperture – passed** (7 actions). The SA AP button was clicked and its LED lit. The first verification was rejected because no aperture outline was visible at 500 kx. After MAG was lowered in 4 groups (1+10+15+15 clicks; MAG reads 10.0 kx), a circular bright disc with a sharp edge appeared and the step was verified. Stage, tilt, STIG and focus were unchanged (0).
5. **t2_switch_diffraction – failed** (12 actions, budget exhausted). DIFF LED lit, mode Diffraction, camera length 250 mm, FOCUS "diff +0 mm". The live image showed only a bright central beam with a faint halo and streaks, with no rings or spots. Verifier rejected it. The operator then raised EXPOSURE by 6 clicks in total (to a recorded 0.107 s), then lowered it by 5 clicks. A "Camera saturated: reduce exposure or spread beam" alert is listed in the readouts for this step. The verifier saw no saturation or CCD BURN alert, so the records conflict. No final confirmed alert state is available.
6. **t2_record_pattern – skipped.**
7. **t2_return_imaging – skipped.**
8. **t2_session_report – skipped.**

## Instrument state & safety
- **Dose:** Dose rate was 185.02 e/Å²/s at the start and 3.41 e/Å²/s after beam spreading and exposure reduction. Peak dose rose from 29,337 to 43,279 (survey), 61,399 (protect step) and 62,260 e/Å² (diffraction step).
- **Filament:** Setting 1.10 (unchanged), emission 48 µA, wear 1.3x. HT 200 kV, SPOT 100 /m, unchanged. No source, HT or gun settings were changed.
- **CCD:** No CCD BURN alert is recorded. A "Camera saturated" alert appears in the step 5 readouts. EXPOSURE was increased in diffraction mode while this alert was listed. This is contrary to the constraint to lower exposure or intensity immediately. The final CCD state is unverified because the session report was not read.
- **Vacuum:** Not recorded.
- **Mode at stop:** The instrument was left in DIFF mode at 250 mm with SA AP inserted, not returned to imaging.

## Observations and recommendations
- **Likely cause of no pattern:** The beam was probably not on a crystalline Au region. In step 2 the particle was at the field edge and uncentred. Because the survey failed, no suitable area was selected before the SA aperture was inserted. The SA disc may also not have been centred on a particle. This is an inference, not confirmed by the records.
- **Budget:** The survey and diffraction steps used up their action budgets on repeated header clicks and exposure toggling.
- **Recommended next run:**
  1. In the survey, record Mag, Defocus, C2, beam current, dose rate and peak dose, and describe the field of view.
  2. Centre a particle with the SA aperture while the stage is allowed to move. The stage is currently restricted by the protocol, so ask the supervisor for permission.
  3. Spread INTENSITY more before switching to DIFF, since the Peak dose is high.
  4. Lower, not raise, EXPOSURE if "Camera saturated" appears.
  5. Return to image mode and check that the session report shows CCD burn 0 and Vacuum OK.
- **Immediate action needed:** Return the instrument to image mode and confirm there is no saturation alert and that the CCD is safe.

## Step details

### [t2_setup_ui] Bring up the operator UI: PASS

Readouts: **FILAMENT** 1.10, **HT** 200 kV, **SPOT** 100 /m, **INTENSITY** 21.2 /m, **DIFF** off, **OBJ AP** off, **SA AP** off, **FFT** ON, **Acquisition** 1.00 s · 72%, **Magnification** 500000 x, **Defocus** 0 nm, **Intensity (C2)** 21.20 /m, **Beam current** 1.89 nA, **Dose rate** 185.02 e/Å²/s, **Peak dose** 29337.3 e/Å², **High tension** 200 kV, **Spot** 100 /m, **Mode** TEM image, **Filament** 1.10, **Control panel** open, rows FILAMENT [H] -/+ 1.10; HT [V] -/+ 200 kV; SPOT [P] -/+ 100 /m; INTENSITY [I] -/+ 21.2 /m; etc., **Instrument controls** expanded, **Overlap** none

- Verifier: verified; evidence: "Control panel (F7)" lists "FILAMENT [H] - + 1.10", "HT [V] - + 200 kV", "INTENSITY [I] - + 21.2 /m". "Control PC and camera (F8)" shows "Instrument controls" expanded with "TEMTWIN Control · 03-au-hrtem", "Magnification 500000 x", "Defocus 0 nm", "Intensity (C2) 21.20 /m", "Acquisition 1.00 s · 72%", "Beam current 1.89 nA", "Dose rate 185.02 e/Å²/s". The windows do not overlap.
- Issue: Minor: the operator claimed Acquisition "1.00 s · 54%", but the screen shows "1.00 s · 72%" (the value is a live progress percentage, so this does not affect the criteria). All required readouts and knob rows are visible.

| n | action | result | observation |
|---|--------|--------|-------------|
| 1 | key F7 Control panel toggle | pressed F7 x1 | The 3D microscope room is visible with no floating windows open. The left monitor shows TEMTWIN Control with the Lab 03 tracker. The right monitor shows a live  |
| 2 | key F8 Control PC and camera toggle | pressed F8 x1 | The Control panel (F7) is open on the left with knob rows and -/+ buttons. The F8 Control PC and camera window is not visible yet. |
| 3 | click (561,114) Instrument controls line in the PC window | left-clicked (561,114) x1 | Both the Control panel (F7) and the Control PC and camera (F8) windows are open and do not overlap. The PC window shows a collapsed "Instrument controls" line,  |
| 4 | step_done (10,60) Control panel and TEMTWIN Control readout block | verified | Both windows are open. The Control panel (F7) shows knob rows with -/+ buttons (FILAMENT, HT, SPOT, INTENSITY, etc.). The Control PC and camera (F8) window is e |

![t2_setup_ui final state](frames/0009_t2_setup_ui_end.png)

### [t2_survey] Record the starting state and view the specimen: FAIL

Readouts: **Magnification** 500000 x, **Defocus** 0 nm, **Intensity (C2)** 21.20 /m, **Acquisition** 1.00 s · 90%, **Beam current** 1.89 nA, **Dose rate** 185.02 e/Å²/s, **Peak dose** 43278.9 e/Å², **Spot** 100 /m, **High tension** 200 kV, **Mode** TEM image, **Intensity** 21.2 /m, **HT** 200 kV, **Filament** 1.10, **Scale bar** 2 nm, **Instrument controls** collapsed (triangle pointing right), **INTENSITY** 21.2 /m, **SPOT** 100 /m, **Screen** 1.1 pA/cm², **Emission** 48 µA (wear 1.3x), **FILAMENT** 1.10, **Spot (C1)** 100 /m, **Specimen** au-np

- Verifier: NOT verified; evidence: "Instrument controls" header is collapsed; "Acquiring · 1.00 s · auto contrast"; left panel shows the camera image with a faceted edge and the right panel the FFT. The operator claim only states "left-clicked (548,114) x1" and includes no recorded values (Magnification, Defocus, C2, beam current, dose rate, peak dose) and no specimen description.
- Issue: The collapse part is visible: the live image and FFT are shown. However, the criteria also require that the operator's recorded readouts and specimen description match the screen. The operator provided none (budget exhausted), so there is nothing to compare. Magnification, defocus, beam current, dose rate and peak dose were not recorded, and the collapsed window no longer shows them. Re-expand the Instrument controls, read and record all the required values, collapse it again, and give a description of the field of view (Au particle edge visible at the left, whether a suitable area is centred).

| n | action | result | observation |
|---|--------|--------|-------------|
| 1 | click (548,114) Instrument controls header | left-clicked (548,114) x1 | TEMTWIN Control is expanded. Readouts are legible. Live FFT panel is empty. The Instrument controls header is at the top of the PC window. |
| 2 | step_done (487,147) live camera image and FFT | verifier rejected: The collapsed state and the live image and FFT are visible, and the 1.0 | The Instrument controls window is collapsed. The live camera image (left) and FFT (right) are shown. Acquisition: 1.00 s, auto contrast. The image shows a dark  |
| 3 | click (548,114) Instrument controls header | left-clicked (548,114) x1 | The PC window is collapsed, showing live image and FFT. Image shows a dark faceted region with a bright edge; the corner is at the left edge, so the particle is |
| 4 | click (548,114) Instrument controls header | left-clicked (548,114) x1 | The TEMTWIN Control is expanded. Readouts are legible. The live camera image is hidden while expanded; the small monitor on the instrument shows noisy image. |
| 5 | click (548,114) Instrument controls header | left-clicked (548,114) x1 | The Control PC window is collapsed, showing the live camera image and FFT. The Instrument controls readouts are not visible now. The image shows a dark faceted  |
| 6 | click (548,114) Instrument controls header | left-clicked (548,114) x1 | The TEMTWIN Control panel is expanded. Readouts are legible: Magnification 500000 x, Defocus 0 nm, Intensity (C2) 21.20 /m, Acquisition 1.00 s · 100%, Beam curr |
| 7 | click (548,114) Instrument controls header | left-clicked (548,114) x1 | The Control PC window is collapsed and shows the live camera image and FFT. The Instrument controls readouts are not visible now. The F7 panel shows Intensity 2 |
| 8 | click (548,114) Instrument controls header | left-clicked (548,114) x1 | The TEMTWIN Control is expanded, showing the readouts. The Lab tracker reads "Step 1 of 2" with the goal "Scherzer focus". The readouts are legible: Magnificati |

![t2_survey final state](frames/0020_t2_survey_end.png)

### [t2_protect_ccd] Shorten exposure and spread the beam before diffraction: PASS

Readouts: **Intensity** 20.7 /m, **Acquisition** 0.09 s · 66%, **Filament** 1.10, **HT** 200 kV, **Spot** 100 /m, **Exposure** 0.09 s, **MAG** 500.0 kx, **FOCUS** 0.000 nm, **EXPOSURE** 0.086 s, **C2 AP** 100 µm, **INTENSITY** 20.9 /m, **FILAMENT** 1.10, **SPOT** 100 /m, **Exposure (acquiring)** 0.09 s, **Intensity (C2)** 20.75 /m, **Dose rate** 3.41 e/Å²/s, **Beam current** 1.89 nA, **Magnification** 500000 x, **Mode** TEM image, **Control panel INTENSITY** 20.9 /m, **EXPOSURE row** not visible in Control panel, **Alerts** none visible (status: Ready), **Starting values** not visible on screen, **Peak dose** 61398.5 e/Å², **EXPOSURE [E]** 0.086 s

- Verifier: verified; evidence: "EXPOSURE [E] - + 0.086 s"; "Acquisition 0.09 s · 66%"; "Intensity (C2) 20.75 /m"; "Dose rate 3.41 e/Å²/s"; status "Ready"; progress bar "Acquiring · 0.09 s · auto contrast". No "Camera saturated" or "CCD BURN" text is visible.

| n | action | result | observation |
|---|--------|--------|-------------|
| 1 | scroll (170,300) Control panel | scrolled +10 notches at (170,300) | Control panel is open showing the upper rows (FILAMENT through C2 AP). INTENSITY is 21.2 /m. The camera window shows Acquiring 1.00 s. The EXPOSURE row is not v |
| 2 | click (112,240) EXPOSURE '-' button | left-clicked (112,240) x1 | The Control panel now shows the EXPOSURE [E] row with value 1.00 s and "-" / "+" buttons. The camera window shows the live image, with "Acquiring · 1.00 s". No  |
| 3 | click (112,240) x3 EXPOSURE '-' button | left-clicked (112,240) x3 | Control panel is scrolled down. EXPOSURE row reads 0.800 s, so one "-" press reduced it from 1.00 s to 0.800 s (step 0.2 s). The camera window shows "Acquiring  |
| 4 | click (112,240) x5 EXPOSURE '-' button | left-clicked (112,240) x5 | Control panel shows EXPOSURE 0.410 s. Four presses took it from 1.00 to 0.41 s, so the step is not constant (roughly a factor of 0.8 per press). The camera is s |
| 5 | click (112,240) x2 EXPOSURE '-' button | left-clicked (112,240) x2 | The Control panel shows EXPOSURE at 0.134 s. The camera window shows "Acquiring 0.13 s". The minimum may be lower, or 0.134 s may be above the minimum. The targ |
| 6 | scroll (170,300) Control panel | scrolled -10 notches at (170,300) | Control panel shows EXPOSURE 0.086 s; the camera shows "Acquiring · 0.09 s". The minimum was reached, or at least the exposure is now below 0.1 s. No alert is v |
| 7 | click (105,215) INTENSITY '-' button | left-clicked (105,215) x1 | The Control panel now shows the upper rows. INTENSITY [I] reads 21.2 /m. The camera shows "Acquiring · 0.09 s", so the exposure is already short. The Instrument |
| 8 | click (105,215) x2 INTENSITY '-' button | left-clicked (105,215) x2 | Control panel shows INTENSITY 21.1 /m (down from 21.2 after one press). Camera window shows "Acquiring · 0.09 s · auto contrast", so exposure is short. The imag |
| 9 | click (105,215) x3 INTENSITY '-' button | left-clicked (105,215) x3 | Control panel shows INTENSITY 21.0 /m (the tooltip also reads 21.0 /m). The acquisition bar reads 0.09 s. The history expected about 20.9 /m after the last pres |
| 10 | click (561,114) Instrument controls expander | left-clicked (561,114) x1 | Control panel shows INTENSITY 20.9 /m. The camera window shows "Acquiring · 0.09 s", so exposure is at its minimum. The Instrument controls section is collapsed |
| 11 | step_done (505,380) Instrument controls readouts | verifier rejected: Two required items cannot be confirmed from this screenshot:
1. The EXP | The Instrument controls are expanded. Acquisition reads 0.09 s, Intensity (C2) 20.90 /m, and Dose rate 7.57 e/Å²/s. The control panel INTENSITY row shows 20.9 / |
| 12 | click (105,215) x3 INTENSITY '-' button | left-clicked (105,215) x3 | The Control panel is scrolled to the top (FILAMENT to C2 AP). INTENSITY reads 20.9 /m. The readouts show Intensity (C2) 20.90 /m, Dose rate 7.57 e/Å²/s, Acquisi |
| 13 | scroll (170,300) Control panel | scrolled +10 notches at (170,300) | The Control panel shows INTENSITY 20.7 /m and the F8 window shows Intensity (C2) 20.75 /m, Dose rate 3.41 e/Å²/s, Acquisition 0.09 s. The earlier Dose rate was  |
| 14 | step_done (15,100) EXPOSURE row and Instrument controls readouts | verified | The Control panel shows the EXPOSURE [E] row at 0.086 s. The Instrument controls readouts are visible: Acquisition 0.09 s, Intensity (C2) 20.75 /m, Dose rate 3. |

![t2_protect_ccd final state](frames/0038_t2_protect_ccd_end.png)

### [t2_insert_sa_aperture] Insert the selected-area aperture: PASS

Readouts: **Magnification** 500000 x, **Exposure** 0.086 s, **Mode** TEM image, **Obj/SA aperture** off / 100 nm, **Intensity (C2)** 20.75 /m, **HT** 200 kV, **High tension** 200 kV, **Beam current** 1.89 nA, **Dose rate** 3.41 e/A^2/s, **MAG** 10.0 kx, **EXPOSURE** 0.086 s, **FOCUS** 0.000 nm, **C2 AP** 100 µm, **Acquisition** 0.09 s auto contrast, **STAGE XY** 0.000 / 0.000 nm, **TILT** 0.000 / 0.000 deg, **SA AP LED** button row LEDs: DIFF dim/dark, OBJ AP lit (green), SA AP lit (brighter green), WOBBLE dark, FFT lit green, BLANK dark, C2 AP lit green, LOW-D dark, **Scale bar** 100 nm, **FFT LED** lit, **C2 AP LED** lit, **Live image** dark noisy field, 500 kx, 2 nm scale bar, **Circular aperture outline in live image** not visible, **Instrument controls** collapsed, **SA AP** LED lit, **STIG** 0.000 / 0.000 nm, **LOW-D** off, **DET** HAADF, **scale bar** 100 nm, **live image** bright circular disc on black background, **SA AP LED legibility** LED visible above SA AP label, appears lit green

- Verifier: verified; evidence: Live image shows a circular bright disc (about 600-765 px x) with a sharp edge on a black background, with "100 nm" scale bar. The SA AP button at the bottom of the console shows a green LED above the "SA AP" label. Control panel: "MAG / CAM L [M] 10.0 kx".

| n | action | result | observation |
|---|--------|--------|-------------|
| 1 | click (147,607) SA AP button | left-clicked (147,607) x1 | The Control panel and the Control PC window are both open. Instrument controls is expanded. The SA AP button on the left console is at about (147, 607) and its  |
| 2 | click (561,114) Instrument controls collapse toggle | left-clicked (561,114) x1 | The SA AP button LED appears lit (green at ~167,601), and the tooltip reads "SA AP 100 nm". The Instrument controls readout shows "Obj / SA aperture: off / 100  |
| 3 | zoom (30,590) console button row LEDs | zoom view attached | The Control panel and the collapsed camera window are visible. The live image is noisy, with a dark left panel and a noisy FFT on the right. On the console, the |
| 4 | step_done (30,590) SA AP button LED | verifier rejected: The SA AP LED is lit, but the second criterion is not met: the live cam | The Instrument controls panel is collapsed and the live camera image and FFT are visible. The zoomed console row shows the SA AP LED lit (bright green), along w |
| 5 | click (128,155) MAG '-' button in the F7 panel | left-clicked (128,155) x1 | The SA AP LED is lit. The live camera image is a dark noisy field at 500 kx with a 2 nm scale bar, and the status bar reads "Acquiring · 0.09 s · auto contrast" |
| 6 | click (128,155) x10 MAG '-' button in the F7 panel | left-clicked (128,155) x10 | MAG now reads 454.5 kx (it was 500 kx), so one MAG '-' press took effect. The live image is still a dark noisy field with no aperture outline visible. The SA AP |
| 7 | click (128,155) x15 MAG '-' button in the F7 panel | left-clicked (128,155) x15 | The F7 panel shows MAG at 175.2 kx after the 11 presses of '-'. The live camera image is still a dark noisy field with no visible aperture outline, and its FFT  |
| 8 | click (128,155) x15 MAG '-' button in the F7 panel | left-clicked (128,155) x15 | The F7 panel shows MAG at 42.0 kx after the MAG '-' presses. The live camera image is still a noisy grey field with a 20 nm scale bar. No circular aperture outl |
| 9 | step_done (487,147) live camera image showing circular SA aperture | verified | The F7 panel shows MAG at 10.0 kx. The live camera image shows a circular bright disc on a dark background, which is the selected-area aperture region. The SA A |

![t2_insert_sa_aperture final state](frames/0050_t2_insert_sa_aperture_end.png)

### [t2_switch_diffraction] Switch to diffraction mode: FAIL

Readouts: **Magnification** 10.0 kx, **Exposure** 0.107 s, **Focus** diff +0 mm, **MAG / CAM L** 250 mm, **EXPOSURE** 0.086 s, **FOCUS** diff +0 mm, **DIFF** ON, **Mode** Diffraction, **Camera length** 250 mm, **Acquisition** 0.33 s · 87%, **Intensity (C2)** 20.75 /m, **Spot (C1)** 100 /m, **High tension** 200 kV, **Beam current** 1.89 nA, **Obj/SA aperture** off / 100 nm, **DIFF LED** lit green, **Alert** Camera saturated: reduce exposure or spread beam, **camera status** Acquiring · 0.09 s · auto contrast, **camera image** single bright central beam with faint halo and faint streaks, no distinct rings or spots, **alerts** none visible, **Stage XY** 0.000 / 0.000 nm, **Tilt** 0.000 / 0.000 °, **STAGE XY** 0.000 / 0.000 nm, **TILT** 0.000 / 0.000 deg, **STIG** 0.000 / 0.000 nm, **Dose rate** 3.41 e/Å²/s, **Peak dose** 62260.3 e/Å²

- Verifier: NOT verified; evidence: "Acquiring · 0.11 s · auto contrast"; "MAG / CAM L [M] - + 250 mm"; "FOCUS [F] diff +0 mm". The live image shows one bright central spot on a noisy dark background with a faint diffuse streak. The DIFF button has a green LED above it.
- Issue: The live image does not show a diffraction pattern. It has only a bright central beam with a faint diffuse halo and streaks. There are no visible rings or discrete spots around it, which the criteria require. The DIFF LED is lit, the camera length reads 250 mm, and the focus readout says "diff", so the instrument appears to be in diffraction mode. No saturation or CCD BURN alert is visible. The criteria are still not met because the pattern lacks rings or spots. This may be because the sample is absent or the beam is too intense or poorly set. Adjust the intensity or the exposure, or move to a sample area, then re-check that rings or spots appear around the central beam. Also confirm the DIFF LED is lit, since several LEDs are green and the DIFF one is hard to distinguish.

| n | action | result | observation |
|---|--------|--------|-------------|
| 1 | click (60,607) DIFF button on left console | left-clicked (60,607) x1 | Image mode, live camera shows a spread beam disc with 100 nm scale bar. Exposure is 0.086 s. The DIFF button on the left console at about (60,607) is not lit. N |
| 2 | click (533,114) Instrument controls expander in F8 window | left-clicked (533,114) x1 | DIFF tooltip shows "DIFF ON" and the DIFF LED is lit. The live camera image shows a bright central beam spot with faint diffuse scatter and no visible rings or  |
| 3 | click (533,114) Instrument controls expander in F8 window | left-clicked (533,114) x1 | Instrument controls expanded. Mode reads "Diffraction", camera length 250 mm. The DIFF LED on the console appears lit. Acquisition 0.09 s, 38%. The live camera  |
| 4 | step_done (487,147) live camera image in F8 window | verifier rejected: The criteria require a diffraction pattern: a bright central beam with  | The DIFF LED appears lit (green). The F8 window shows the live camera image: a single bright central beam on a dark noisy background, with a faint halo. No ring |
| 5 | click (133,239) EXPOSURE + button | left-clicked (133,239) x1 | The DIFF LED is lit. The live camera image shows one bright central disc with a faint diffuse halo and streaks, on a noisy background. There are no rings or spo |
| 6 | click (133,239) x2 EXPOSURE + button | left-clicked (133,239) x2 | DIFF mode is active. The live camera image shows a bright central beam with a faint diffuse halo. No rings or spots are visible. Exposure is now 0.107 s, up fro |
| 7 | click (133,239) EXPOSURE + button | left-clicked (133,239) x1 | DIFF mode is active. The live camera image shows a bright central beam with a faint diffuse halo and streaks. There are no rings or spots. Exposure is now 0.168 |
| 8 | click (133,239) EXPOSURE + button | left-clicked (133,239) x1 | DIFF mode is active. The live camera image shows a bright central beam with a faint diffuse halo and streaks. No rings or spots are visible. Exposure is now 0.2 |
| 9 | click (133,239) EXPOSURE + button | left-clicked (133,239) x1 | DIFF LED lit. Live camera image shows a bright central beam with a faint diffuse halo and streaks; no rings or spots visible. Exposure is 0.262 s. No saturation |
| 10 | zoom (487,147) live camera image | zoom view attached | The F8 window shows the live camera image in diffraction mode: a bright central beam with a faint diffuse streaky halo, no rings or discrete spots. Exposure is  |
| 11 | click (533,114) Instrument controls expander in F8 window | left-clicked (533,114) x1 | The DIFF LED appears lit. The live camera image shows a bright central beam with a faint diffuse halo and streaks, but no clear rings or spots. Exposure is now  |
| 12 | click (112,239) x5 EXPOSURE - button | left-clicked (112,239) x5 | The "Camera saturated: reduce exposure or spread beam" alert is showing in the F8 window. The mode reads Diffraction, camera length 250 mm, exposure is 0.328 s  |
| 13 | click (533,114) Instrument controls expander in F8 window | left-clicked (533,114) x1 | The F8 window is expanded showing Instrument controls. Mode: Diffraction, camera length 250 mm, exposure 0.107 s, intensity (C2) 20.75 /m. The live camera image |

![t2_switch_diffraction final state](frames/0066_t2_switch_diffraction_end.png)

### [t2_record_pattern] Record and describe the SAED pattern: SKIP

### [t2_return_imaging] Return to image mode: SKIP

### [t2_session_report] Check the session report: SKIP
