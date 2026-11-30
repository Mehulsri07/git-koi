# Changelog

Notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `git-koi render --size WIDTHxHEIGHT` draws the koi in a pond of any size, each
  side at least 256 native pixels and the area at most 2048 by 256, and
  `--scale N` exports it at 1 through 4 pixels per native pixel instead of 2. In
  a pond that is not square the koi swims a new track each day, an oval or a
  figure-eight swum either way round, with loop-the-loops and S-wiggles; a
  longer track makes a longer loop at the same pace. Without the options, every
  file is drawn exactly as before. The Action takes them as the `size` and
  `scale` inputs, and the library as `pond::PondSize`, `render::SwimLoop`,
  `output::ExportScale`, and the `_scaled` encoders.
- The Action runs on Windows runners, downloading and checking the release's
  `.zip` (#36).

### Changed

- `git-koi render` prints nothing when it succeeds. The line it printed named
  the behavior, date, and body, which `preview.html` already shows (#43).

### Fixed

- When GitHub's contribution calendar leaves out a day or reports one twice,
  `git-koi collect` says so and asks to try again, instead of naming a repair
  only the author of a snapshot file can make (#56).

### Security

- The Action runs the downloaded binary only after GitHub's attestation shows
  this repository's release workflow built it from the version's tag, and it
  always downloads from this repository, whatever `Cargo.toml` names. Releases
  are published immutable, and the crate is published only from a protected
  environment (#57, #58, #59).

## [1.0.2] - 2026-10-31

### Fixed

- `git-koi collect` requests again any contribution days GitHub leaves out of an
  answer, instead of failing with "missing contribution date". GitHub left out
  days for some accounts whose history crosses a February 29 (#52).

## [1.0.1] - 2026-10-28

### Changed

- The Action is listed as `git-profile-koi`, since a GitHub user already holds
  the name `git-koi`, and its description fits the Marketplace limit.

## [1.0.0] - 2026-10-28

### Added

- `git-koi collect`, which gathers an account's public snapshot through the
  GitHub CLI, and `--help` and `--version` on the command.
- `git-koi render`, which draws the day's koi as a looping GIF, a still PNG, and
  a preview page, in six bodies.
- A GitHub Action that downloads the release binary and runs both inside a
  profile repository's workflow.
- The `git-koi` library: account history, koi development, behavior, motion,
  markings, rendering, and encoding.

[Unreleased]: https://github.com/yalongwastaken/git-koi/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/yalongwastaken/git-koi/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/yalongwastaken/git-koi/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/yalongwastaken/git-koi/releases/tag/v1.0.0
