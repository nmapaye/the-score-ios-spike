# The Score iOS Spike

This repository is an engineering spike for a walking companion that adapts one coherent, composer-authored score to movement. “The Score” is a working codename. The spike tests procedural arrangement, motion interpretation, background audio integration, and recovery behavior. Its scope is that engineering question: arranging one authored score around movement.

The repository can be edited in any text editor. `ScoreCore`, `ScoreAudioEngine`, and the `ScoreLab` command-line target are organized as a Swift package. The thin SwiftUI and Core Motion integration lives under `iOS/` and is added to an iOS app target after Xcode is installed.

## Repository map

- `Sources/ScoreCore` contains portable contracts, frame-grid math, adaptation rules, and session state.
- `Sources/ScoreAudioEngine` contains the `AVAudioEngine` transport and pack loading support.
- `Sources/ScoreLab` validates packs and replays deterministic motion traces.
- `Tests` contains package tests for the portable logic and audio transport.
- `iOS` contains source and configuration templates for the later iPhone target.
- `Sources/ScoreAudioEngine/Resources/EngineeringScore` contains the engineering score fixture and manifest.
- `Docs` contains architecture, Xcode integration, toolchain status, and verification guidance.

The included audio is disposable engineering material. It exists to expose scheduling, phase, transition, and loading faults. Judge the finished musical experience by the launch score, which comes later.

## Current verification boundary

All 17 production Swift files compile in Swift 6 mode against the installed macOS 15.4 SDK when that SDK and a writable module cache are selected explicitly. The compiled `ScoreLab` self-test passes 35 checks. The engineering pack verifies six audio assets and their asset-set integrity hash. Five deterministic motion traces pass 31 explicit state snapshots and return an error on any mismatch.

The 52 authored Swift Testing cases are written and run once a full Xcode install supplies a matching Swift Testing module. Five portable iOS shell files pass a macOS-compatible type check against the built package modules; checks against an iPhoneOS SDK come with Xcode. Offline audio execution and runtime transport checks are pending a host with the Core Audio scheduled-sound-player component. Simulator work, signing, and iPhone runs are also pending. See [the handoff report](Docs/HANDOFF_REPORT.md) and [toolchain status](Docs/TOOLCHAIN_STATUS.md) for the exact boundaries.

Locked-screen reliability of Core Motion updates gets claimed once it passes the physical-device matrix in [Device testing](Docs/DEVICE_TEST_MATRIX.md).

## Working in a text editor

Edit the package and shell in any text editor. Parser checks and the explicit macOS 15.4 SDK workaround are documented in [Verification](Docs/VERIFICATION.md). iPhone runtime proof comes from running on an iPhone; parser success and a macOS package build cover the earlier tiers.

After installing a matching full Xcode release, select its developer directory, compile and test the package, then create the iOS 17 app target using [Xcode integration](Docs/XCODE_INTEGRATION.md).

## Product boundaries

The spike has one intentional-walk session. Motion can select Easy, Steady, Brisk, or a short Surge arrangement. Manual Easy, Steady, and Brisk controls are the fallback when Motion permission is denied or observations become stale.

This milestone deliberately excludes accounts, backends, GPS, routes, HealthKit, Apple Watch, StoreKit, subscriptions, third-party dependencies, production scores, runtime AI audio, user-song integration, and fitness claims.

## Documentation

- [Architecture and scope](Docs/ARCHITECTURE.md)
- [Xcode integration](Docs/XCODE_INTEGRATION.md)
- [Toolchain status](Docs/TOOLCHAIN_STATUS.md)
- [Verification tiers](Docs/VERIFICATION.md)
- [Physical-device test matrix](Docs/DEVICE_TEST_MATRIX.md)
- [Current handoff report](Docs/HANDOFF_REPORT.md)
