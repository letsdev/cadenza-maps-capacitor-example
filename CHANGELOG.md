# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
## [0.10.0] - 2026-12-04
### Changed
- updated cadenza-maps to 3.12.4; no code changes needed, the used API surface is unchanged. Since 3.12.4 the
  release JAR is built as the release version (no longer a SNAPSHOT build) and `CadenzaMaps.VERSION` reports the
  real library version (was stale at `3.10.5` before, actual bundled version was 3.10.0)

## [0.9.0] - 2026-11-24
### Added
- ProGuard/R8 keep rules for the Cadenza Maps Cordova plugins (`capacitor-example/proguard-cadenza-maps-plugins.pro`) and a README section on Android release builds with `minifyEnabled true`; verified with an R8 release build (Google Play DEX code optimization threshold)

## [0.8.1] - 2026-11-03
### Changed
- switched to cordova-spatialite-storage 1.6.0: the iOS third-party libraries are xcframeworks with device and simulator slices, so iOS simulator builds on Apple Silicon work without excluding arm64 [LETSDEV-721](https://jira.disy.net/browse/LETSDEV-721)
- switched to net.disy.cm.zip 1.1.0 [LETSDEV-721](https://jira.disy.net/browse/LETSDEV-721)
- removed the manual "-fno-objc-arc" Xcode step from the setup: net.disy.cm.zip 1.1.0 compiles with ARC, so Capacitor no longer applies the flag to the whole CordovaPlugins pod [LETSDEV-721](https://jira.disy.net/browse/LETSDEV-721)

## [0.8.0] - 2026-02-10
### Added
- aligned to 16 kb page size [LETSDEV-662](https://jira.disy.net/browse/LETSDEV-662)

### Fixed
- Fixed feature edit example [LETSDEV-672](https://jira.disy.net/browse/LETSDEV-672)

### Changed
- migrated to cadenza-maps v3.10.x

## [0.7.1] - 2025-11-25
### CHANGED
- example for creating and updating geometries within cluster layer

## [0.7.0] - 2025-11-24
### Added
- Added example for creating and updating geometries within cluster layer

## [0.6.0] - 2025-11-17
### Added
- Added example for creating and updating geometries

## [0.5.0] - 2025-05-14
### Added
- Added example for creating a WMTS layer by using a capabilities url

## [0.4.0] - 2025-04-30
### Added
- Added example to create a point geometry based on WGS84 coords
- Added example for handling map clicks, including the built in ClickLocationLayer
- Added example for downloading and using a reference background layer
- Added example for downloading and using a map directly from file system
- Added examples based on Herzog scenario (with and without clustering)
- Added example for accessing feature data by click

## [0.3.0] - 2025-01-09
### Added
- applied extensions from dev/hrzg branch
- possibility to draw geometries / add features
- sld service show case
- enabled cluster feature
- zoom and layer switcher controls

## [0.2.0] - 2024-10-24
### Added
- wmts online layer integration
- cancel map download example

## [0.1.0] - 2024-09-09
### Added 
- initial capacitor example app integrating cadenza-maps
