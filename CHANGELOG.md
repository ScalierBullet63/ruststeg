# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.6](https://github.com/ScalierBullet63/ruststeg/compare/v0.1.5...v0.1.6) - 2026-12-31

### Other

- *(deps)* bump rpassword from 7.5.5 to 8.0.0 ([#55](https://github.com/ScalierBullet63/ruststeg/pull/55))
- *(deps)* bump rand from 0.10.4 to 0.10.5 ([#54](https://github.com/ScalierBullet63/ruststeg/pull/54))
- *(deps)* bump clap from 4.6.9 to 4.6.10 ([#53](https://github.com/ScalierBullet63/ruststeg/pull/53))
- *(deps)* bump clap from 4.6.7 to 4.6.9 ([#52](https://github.com/ScalierBullet63/ruststeg/pull/52))
- *(deps)* bump zeroize from 1.9.1 to 1.9.2 ([#51](https://github.com/ScalierBullet63/ruststeg/pull/51))
- *(deps)* bump rpassword from 7.5.4 to 7.5.5 ([#50](https://github.com/ScalierBullet63/ruststeg/pull/50))
- *(deps)* bump rand from 0.10.3 to 0.10.4 ([#49](https://github.com/ScalierBullet63/ruststeg/pull/49))
- *(deps)* bump Swatinem/rust-cache from 2.9.2 to 2.9.3 ([#48](https://github.com/ScalierBullet63/ruststeg/pull/48))
- *(deps)* bump zeroize from 1.9.0 to 1.9.1 ([#47](https://github.com/ScalierBullet63/ruststeg/pull/47))
- auto-label and assign release & dependency PRs ([#46](https://github.com/ScalierBullet63/ruststeg/pull/46))
- *(fix)* fix dependabot issues ([#45](https://github.com/ScalierBullet63/ruststeg/pull/45))
- add GitHub Actions update ([#42](https://github.com/ScalierBullet63/ruststeg/pull/42))
- update README and improve documentation consistency ([#40](https://github.com/ScalierBullet63/ruststeg/pull/40))

## [0.1.5](https://github.com/ScalierBullet63/ruststeg/compare/v0.1.4...v0.1.5) - 2026-10-01

### Added

- add custom output option ([#37](https://github.com/ScalierBullet63/ruststeg/pull/37))
- add carrier format check ([#36](https://github.com/ScalierBullet63/ruststeg/pull/36))
- hide password input ([#34](https://github.com/ScalierBullet63/ruststeg/pull/34))

### Other

- *(deps)* bump clap from 4.6.6 to 4.6.7 ([#39](https://github.com/ScalierBullet63/ruststeg/pull/39))
- *(deps)* bump rand from 0.10.2 to 0.10.3 ([#38](https://github.com/ScalierBullet63/ruststeg/pull/38))

## [0.1.4](https://github.com/ScalierBullet63/ruststeg/compare/v0.1.3...v0.1.4) - 2026-09-18

### Other

- add Windows ARM64 compiling ([#33](https://github.com/ScalierBullet63/ruststeg/pull/33))
- *(deps)* bump bitflags from 2.13.1 to 2.13.2 ([#30](https://github.com/ScalierBullet63/ruststeg/pull/30))

## [0.1.3](https://github.com/ScalierBullet63/ruststeg/compare/v0.1.2...v0.1.3) - 2026-09-16

### Other

- add GitHub App token creation to release workflow ([#28](https://github.com/ScalierBullet63/ruststeg/pull/28))

## [0.1.2](https://github.com/ScalierBullet63/ruststeg/compare/v0.1.1...v0.1.2) - 2026-09-16

### Other

- change GITHUB_TOKEN to RELEASE_TOKEN in workflow ([#26](https://github.com/ScalierBullet63/ruststeg/pull/26))

## [0.1.1](https://github.com/ScalierBullet63/ruststeg/compare/v0.1.0...v0.1.1) - 2026-09-16

### Other

- setup cargo-dist workflows for cross-platform distribution ([#25](https://github.com/ScalierBullet63/ruststeg/pull/25))
- update readme ([#24](https://github.com/ScalierBullet63/ruststeg/pull/24))
- release v0.1.0 ([#21](https://github.com/ScalierBullet63/ruststeg/pull/21))

## [0.1.0](https://github.com/ScalierBullet63/ruststeg/releases/tag/v0.1.0) - 2026-09-16

### Added

- add decryption ([#12](https://github.com/ScalierBullet63/ruststeg/pull/12))
- add decode functionality ([#9](https://github.com/ScalierBullet63/ruststeg/pull/9))

### Other

- update license and description in Cargo.toml ([#22](https://github.com/ScalierBullet63/ruststeg/pull/22))
- create release-plz workflow for automated releases ([#20](https://github.com/ScalierBullet63/ruststeg/pull/20))
- update GitHub Actions workflow with permissions ([#19](https://github.com/ScalierBullet63/ruststeg/pull/19))
- add security policy ([#18](https://github.com/ScalierBullet63/ruststeg/pull/18))
- add pull-request_template.md ([#17](https://github.com/ScalierBullet63/ruststeg/pull/17))
- add CONTRIBUTING.md ([#16](https://github.com/ScalierBullet63/ruststeg/pull/16))
- add feature request template ([#15](https://github.com/ScalierBullet63/ruststeg/pull/15))
- add bug report template ([#14](https://github.com/ScalierBullet63/ruststeg/pull/14))
- remove obsolete debug functions ([#13](https://github.com/ScalierBullet63/ruststeg/pull/13))
- separate responsibilities ([#11](https://github.com/ScalierBullet63/ruststeg/pull/11))
- improve GitHub Actions
- remove unnecessary log
- bump deps
- *(deps)* bump argon2 from 0.5.3 to 0.6.0
- improve error handling and add subcommands
- add missing `auth_tag` to `bytes`, serialize payload bits MSB-first
- add payload encryption with `ChaCha20Poly1305`, derive keys with
- implement image steganography properly and improve error handling
- add image saving functionality
- add `NotEnoughBits` error type and check if the image is big
- improve code quality
- improve payload binary convertion and embed payload bits into
- simplify imports and improve type usage
- improve error handling
- add `Image` struct, improve debugging and code quality
- add `Payload` struct
- improve debugging and make `msg` and `target-file` arguments
- bump deps
- split image and payload logic into modules
- add payload binary conversion
- Bump clap from 4.6.1 to 4.6.5
- Bump clap from 4.6.0 to 4.6.1
- Bump rand from 0.9.2 to 0.9.4
- Bump clap from 4.5.60 to 4.6.0
- Bump image from 0.25.9 to 0.25.10
- Add dependabot.yml
- improve image matrix printing
- update dependencies
- add `bacon.toml` for faster development
- Refactor type annotations for clarity in main and image_reader functions
- Add ImageMatrixType and improve matrix printing
- Improve image reading
- Add debug folder and implement image reading
- Include Clap dependencies and argument parsing
- Update rust.yml
- Create rust.yml
- Add Cargo blank project
- Initial commit
