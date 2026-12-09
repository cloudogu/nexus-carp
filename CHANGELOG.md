# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v1.7.1] - 2026-12-09
### Changed
- [#31] Bump Go to v1.27.4
- [#31] Bump Go dependencies

## [v1.7.0] - 2026-09-30
### Changed
- [#29] Update front-channel logout for compatibility with nexus 3.96

## [v1.6.2] - 2026-09-30
### Fixed
- [#27] Update Apache commons-lang from 2 to 3

## [v1.6.1] - 2026-02-16
### Security
- [#24] Update to go version 1.26.0 to fix CVE-2025-68121

### Changed
- [#24] Update makefiles

## [v1.6.0] - 2025-08-19
### Changed
- [#22] Update user replication script for compatibility with nexus 3.82

## [v1.5.0] - 2024-09-18
### Changed
- Relicense to AGPL-3.0-only

## [v1.4.1] - 2024-09-16
### Fixed
- [#17] Random password generator did not use `java.security.SecureRandom`.

## [v1.4.0] - 2024-09-04
### Changed
- [#16] update carp version to v1.2.0
  - This adds the ability to bypass CAS-authentication for certain non-browser-requests. Which prevents request-throttling in CAS for requests that only have dogu-internal authentication

## [v1.3.1] - 2022-03-09
### Added
- log level mapping for enhanced logging #14  

## [v1.3.0]
### Fixed
- Forwarding no longer worked successfully with CAS 6 in combination with OIDC. This is now fixed
  - When a user logs in via OIDC, a separate, unique user ID is transmitted by the OIDC provider. 
    This user ID is now used as username (and at the same time as a unique ID); #12 

## [v1.2.0]
### Changed
- Use port 8081 for nexus health check as the Nexus healthcheck endpoint throws a server error on any failed health check; #10

## [v1.1.0] - 2020-09-04
### Changed
- Upgrade to carp v1.1.0; #8

## [v1.0.0] - 2020-07-01
### Changed
- Changed logger to go-logging instead of glog
- Changed log output format
- Make log-level configurable
- Changed from dep to go modules
### Added
- Added modular Makefiles
