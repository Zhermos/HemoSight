<div align="center">

# HemoSight

**Smartphone-based Peripheral Artery Disease (PAD) screening prototype combining 60 FPS dual-site contact PPG (`vDSP` zero-phase filtering) with bilateral dorsal foot CIE `L*a*b*` pallor analysis.**

[![Swift 6.0](https://img.shields.io/badge/Swift-6.0_StrictConcurrency-F05138?style=flat-square&logo=swift&logoColor=white)](https://www.swift.org/)
[![iOS 17+](https://img.shields.io/badge/iOS-17%2B-000000?style=flat-square&logo=apple&logoColor=white)](https://developer.apple.com/ios/)
[![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-0A84FF?style=flat-square&logo=swift&logoColor=white)](https://developer.apple.com/xcode/swiftui/)
[![Accelerate](https://img.shields.io/badge/DSP-Accelerate_vDSP-111827?style=flat-square)](https://developer.apple.com/documentation/accelerate/vdsp)
[![CoreML & Vision](https://img.shields.io/badge/CV-CoreML_%26_Vision-2DD4BF?style=flat-square)](https://developer.apple.com/documentation/vision)
[![Tests](https://img.shields.io/badge/Swift_Testing-30_%40Test_cases-16A34A?style=flat-square)](#testing)
[![Bilingual](https://img.shields.io/badge/UI-EN_%7C_TH-6366F1?style=flat-square)](#overview)

<p>
  <a href="#overview">Overview</a> &middot;
  <a href="#architecture--pipeline">Architecture</a> &middot;
  <a href="#quick-start">Quick Start</a> &middot;
  <a href="#deployment">Deployment</a> &middot;
  <a href="#testing">Testing</a> &middot;
  <a href="#limitations">Limitations</a> &middot;
  <a href="#references">References</a>
</p>

</div>

> [!IMPORTANT]
> **Medical & Educational Prototype Disclaimer — Not a Diagnostic Device.**
> HemoSight is an educational screening prototype built for research and portfolio demonstration. It is **not** FDA- or TFDA-cleared and must not replace clinical diagnosis. High-risk findings advise formal referral for an **Ankle-Brachial Index (ABI)** test and **Arterial Duplex Ultrasound**.

---

## Overview

**HemoSight** is a native iOS 17+ Swift 6.0 application designed to assist non-invasive **Peripheral Artery Disease (PAD)** screening using only a smartphone's rear camera, LED flash, and motion sensors. It guides the user through a 3-step acquisition workflow comparing **60 FPS fingertip cardiac baseline PPG** against **distal big toe PPG**, optionally enriched with **bilateral dorsal foot computer vision pallor asymmetry analysis** in CIE `L*a*b*` color space, and exports a localized clinical PDF summary.

### Key Features

- **Dual-Site 60 FPS Contact PPG (`CameraPPGService`):** Captures synchronized red/photoplethysmographic waveforms at the fingertip (cardiac baseline) and distal big toe (lower extremity) with rear LED illumination.
- **Zero-Phase Accelerated DSP (`SignalProcessingEngine`):** Applies `Accelerate` (`vDSP_meanv`, `vDSP_vsadd`) DC removal followed by forward-backward 2nd-order Butterworth IIR bandpass filtering (`0.5–5.0 Hz` at `Fs = 60 Hz`) to extract pulse morphometry (Systolic Rise Time, mean pulse amplitude, and dicrotic notch prevalence) without phase distortion.
- **Motion Artifact Rejection (`MotionArtifactFilterService`):** Monitors device stability via `CoreMotion` and classifies states into `stable`, `moderateMotion`, or `excessiveMotion` to protect signal integrity during recording.
- **Bilateral Dorsal Foot Visual Ischemia Analysis (`BilateralFootScannerService`, `YOLOFootDetectorService`):** Combines Apple Vision saliency/contour analysis with optional CoreML YOLO detection (`YOLOFootDetector.mlmodelc` / `.mlpackage`), evaluates CIE `L*a*b*` Delta E and lightness disparity between left and right feet, and validates human cutaneous chromaticity to reject non-skin backgrounds.
- **Multi-Parametric Risk Stratification (`VascularRiskClassifier`):** Computes a composite `0–100` risk score combining toe Systolic Rise Time, toe-to-finger amplitude ratio, dicrotic notch loss, age adjustment, and visual asymmetry into `low`, `moderate`, or `high` `PADRiskLevel` tiers.
- **Bilingual Guided Workflow & PDF Export (`AppLanguage`, `ReportGenerationService`):** Instant English/Thai switching across interactive tutorials, stepper UI, and US Letter (`612×792 pt`) PDF reports generated via `UIGraphicsPDFRenderer` and shared via `PDFShareSheet`.

---

## Table of Contents

- [Overview](#overview)
  - [Key Features](#key-features)
- [Architecture & Pipeline](#architecture--pipeline)
  - [Core Services](#core-services)
  - [Risk Stratification Thresholds](#risk-stratification-thresholds)
  - [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Deployment](#deployment)
- [Testing](#testing)
- [Security & Privacy Notes](#security--privacy-notes)
- [Limitations](#limitations)
- [References](#references)
- [Author](#author)

---

## Architecture & Pipeline

```mermaid
flowchart LR
    A["Rear Camera (60 FPS + Torch)"] --> B["CameraPPGService"]
    M["CoreMotion Sensors"] --> N["MotionArtifactFilterService"]
    P["Bilateral Foot Photo"] --> Y["YOLOFootDetectorService (Optional CoreML)"]
    Y --> V["BilateralFootScannerService (Vision + CIE L*a*b*)"]
    B --> D["SignalProcessingEngine (vDSP + Zero-Phase IIR)"]
    N --> D
    D --> C["VascularRiskClassifier (0-100 Score)"]
    V --> C
    C --> U["ClinicalDashboardView (EN / TH)"]
    C --> R["ReportGenerationService (612x792 pt PDF)"]
```

### Core Services

| Service / Component | Framework(s) | Responsibility |
| :--- | :--- | :--- |
| `CameraPPGService` | `AVFoundation` | Locks rear wide-angle camera to 60 FPS with LED illumination for finger and toe PPG capture |
| `MotionArtifactFilterService` | `CoreMotion`, `Combine` | Streams real-time stability classification (`stable`, `moderateMotion`, `excessiveMotion`) |
| `SignalProcessingEngine` | `Accelerate` (`vDSP`) | DC mean subtraction, forward-backward 2nd-order Butterworth bandpass (`0.5–5.0 Hz`), morphometry |
| `YOLOFootDetectorService` | `CoreML`, `Vision` | Loads optional `YOLOFootDetector.mlmodelc` / `.mlpackage` for left/right dorsal foot bounding boxes |
| `BilateralFootScannerService` | `Vision`, `CoreImage` | Saliency/contour segmentation, skin chromaticity check, CIE `L*a*b*` Delta E & lightness disparity |
| `VascularRiskClassifier` | `Foundation`, `CoreML` | Multi-parametric hemodynamic + visual ischemia scoring into `ComprehensivePADReport` |
| `ReportGenerationService` | `UIKit` (`UIGraphicsPDFRenderer`) | Renders localized English/Thai US Letter clinical screening PDF with foot image and waveforms |

### Risk Stratification Thresholds

| Signal / Metric | Reference Condition | Clinical Indicator |
| :--- | :--- | :--- |
| Toe Systolic Rise Time (SRT) | `> 180 ms` (moderate) / `> 220 ms` (severe) | Delayed systolic upstroke / proximal arterial damping |
| Toe-to-Finger Amplitude Ratio | `< 0.20` | Severe distal pulse attenuation |
| Dicrotic Notch Prevalence | Toe `< 0.15` while Finger `> 0.40` | Loss of distal arterial elasticity / dicrotic notch |
| Visual Pallor Disparity | CIE `L*a*b*` Delta E & `L*` difference | Unilateral blanching or cutaneous asymmetry |
| Screening Workflow | `step1FingerPPG → step2ToePPG → step3Dashboard` | 240-sample rolling waveform buffer |

### Project Structure

```text
.
├── Package.swift                                  # Swift 6.0 package (StrictConcurrency, iOS 17+)
├── Hemosight/
│   ├── App/
│   │   └── HemosightApp.swift                     # @main SwiftUI entry point
│   ├── Localization/
│   │   └── HemosightStrings.swift                 # Localized EN / TH clinical copy
│   ├── Models/
│   │   ├── AppLanguage.swift                      # EN / TH language enum
│   │   └── ScreeningModels.swift                  # PPGSite, PADRiskLevel, VisualIschemiaResult, reports
│   ├── Resources/
│   │   ├── Assets.xcassets/                       # Tutorial step image sets
│   │   └── Images/                                # Reference & tutorial imagery
│   ├── Services/
│   │   ├── BilateralFootScannerService.swift      # Vision + CIE L*a*b* pallor analysis
│   │   ├── CameraPPGService.swift                 # 60 FPS AVFoundation + torch PPG capture
│   │   ├── MotionArtifactFilterService.swift      # CoreMotion artifact rejection
│   │   ├── ReportGenerationService.swift          # Localized US Letter PDF generator
│   │   ├── SignalProcessingEngine.swift           # Accelerate vDSP zero-phase Butterworth DSP
│   │   ├── VascularRiskClassifier.swift           # Composite PAD risk stratification engine
│   │   └── YOLOFootDetectorService.swift          # Optional CoreML YOLO dorsal foot detector
│   ├── ViewModels/
│   │   └── ScreeningWorkflowViewModel.swift       # 3-step state machine & rolling buffer
│   └── Views/
│       ├── HemosightRootView.swift                # Root navigation container
│       ├── Components/                            # Camera, stepper, tutorial, metric & PDF share views
│       ├── Modifiers/AppFontModifier.swift
│       └── Steps/                                 # PPGScanView, VisualPhotoScanView, ClinicalDashboardView
└── Tests/
    └── HemosightTests/                            # 30 Swift Testing (@Test) cases across 6 suites
```

---

## Quick Start

### Prerequisites

- macOS with **Xcode 16+** and **Swift 6.0** toolchain
- Physical **iOS 17+** iPhone recommended for live 60 FPS PPG (rear camera + LED torch required)

### Open & Run

```bash
git clone https://github.com/Zhermos/HemoSight.git
cd HemoSight
open Package.swift
```

1. In Xcode, embed the `Hemosight` package/app target with required privacy keys in `Info.plist`:
   - `NSCameraUsageDescription` — required for PPG pulse capture and bilateral foot photography
   - `NSMotionUsageDescription` — required for motion artifact stability monitoring
2. *(Optional)* Add a trained `YOLOFootDetector.mlmodelc` or `YOLOFootDetector.mlpackage` to the app bundle; otherwise `BilateralFootScannerService` falls back to Apple Vision saliency and contour segmentation.
3. Select a physical iPhone (iOS 17+) and press `Cmd+R` to run.

---

## Deployment

- **TestFlight / App Store Distribution:** Archive the iOS target in Xcode with Release configuration, verify strict concurrency checks compile cleanly, and upload via Xcode Organizer to App Store Connect.
- **Asset Bundling:** Ensure `Assets.xcassets`, localization strings, and (if used) `YOLOFootDetector.mlmodelc` are included in the target's *Copy Bundle Resources* phase.
- **Note:** `HemoSight` is a native iOS package and is not deployed as a web demo.

---

## Testing

The repository includes **30 Swift Testing (`@Test`) cases** across 6 test files covering DSP math, model invariants, workflow state transitions, risk stratification, bilateral scanning errors, and PDF rendering.

Run from Xcode (`Cmd+U` targeting an iOS Simulator) or via SwiftPM on macOS:

```bash
swift test
```

| Test Suite | `@Test` Count | Coverage |
| :--- | :---: | :--- |
| `Tests/HemosightTests/BilateralFootScannerServiceTests.swift` | `3` | Invalid `CGImage` handling, localized error descriptions, spying stub verification |
| `Tests/HemosightTests/ReportGenerationServiceTests.swift` | `3` | Valid non-empty PDF output, nil image / empty waveform safety, all `PADRiskLevel` tiers |
| `Tests/HemosightTests/ScreeningModelsTests.swift` | `6` | Symmetry logic, parameterized Delta E / lightness thresholds, hemodynamic abnormality triggers |
| `Tests/HemosightTests/ScreeningWorkflowViewModelTests.swift` | `7` | Step progression, photo success/failure, 240-sample rolling buffer, camera failure handling |
| `Tests/HemosightTests/SignalProcessingEngineTests.swift` | `6` | Short-signal safety, zero-phase DC removal, pulsatile cycle detection, edge bounds |
| `Tests/HemosightTests/VascularRiskClassifierTests.swift` | `5` | Low/Moderate/High risk classification, age-adjustment weights, unilateral pallor impact |
| **Total** | **`30`** | **Core DSP, CV contracts, risk engine, ViewModel & PDF export** |

---

## Security & Privacy Notes

- **On-Device Processing:** All PPG waveforms, motion telemetry, bilateral foot images, and PDF reports are processed locally on the device using Apple native frameworks (`AVFoundation`, `Accelerate`, `Vision`, `CoreML`, `UIKit`) without uploading health data to external servers.
- **Explicit User Sharing:** PDF summaries leave the device only when explicitly exported through `PDFShareSheet`.

---

## Limitations

1. **Clinical Validation:** Risk scoring thresholds and composite weights are prototype heuristics inspired by vascular physiology literature; they are not calibrated on a prospective clinical ABI cohort.
2. **Hardware & Acquisition Sensitivity:** Live PPG depends heavily on consistent finger/toe placement, ambient light sealing, skin perfusion (e.g., cold extremities or vasoconstriction), and camera torch thermal behavior.
3. **Optional YOLO Model:** The pre-trained `YOLOFootDetector` CoreML weight file is not bundled in this repository; without it, segmentation relies on Vision saliency/contour heuristics.
4. **Lighting & Skin-Tone Variance:** CIE `L*a*b*` pallor comparisons require uniform ambient lighting; harsh shadows or directional glare can skew Delta E estimates.

---

## References

1. Allen, J. (2007). *Photoplethysmography and its application in clinical physiological measurement.* Physiological Measurement, 28(3), R1–R39.
2. Gerhard-Herman, M. D., et al. (2017). *2016 AHA/ACC Guideline on the Management of Patients With Lower Extremity Peripheral Artery Disease.* Circulation, 135(12), e726–e779.
3. ISO/CIE 11664-4 / CIEDE2000. *Colorimetry — Part 4: CIE 1976 `L*a*b*` colour space and color-difference formulas.*
4. Apple Developer Documentation — [Accelerate (`vDSP`)](https://developer.apple.com/documentation/accelerate/vdsp), [Vision](https://developer.apple.com/documentation/vision), [CoreML](https://developer.apple.com/documentation/coreml), and [Swift Testing](https://developer.apple.com/documentation/testing).

---

## Author

**Zhermos** — [github.com/Zhermos](https://github.com/Zhermos)
