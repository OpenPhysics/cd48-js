# Changelog

> **Archived:** jscd48 is superseded by [`@openphysics/cd48`](https://www.npmjs.com/package/@openphysics/cd48) (source: [cd48-ts](https://github.com/OpenPhysics/cd48-ts)). See the [README](README.md) for details.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

No version has been tagged or released on GitHub. The `1.0.0` version in
`package.json` has not been published as a release.

## [Unreleased]

### Added

- Comprehensive testing infrastructure with Vitest
- ESLint for code linting and quality checks
- Prettier for consistent code formatting
- TypeScript definitions (cd48.d.ts) for better IDE support
- JSDoc documentation generation
- CI workflow for automated testing and linting
- Release automation workflow
- Multiple example applications:
  - Error handling example
  - Data export example (CSV/JSON)
  - Continuous monitoring example
  - Demo mode example
- GitHub issue templates
- Pull request template
- Content Security Policy headers in web interface
- `.gitignore` file for better repository management

### Changed

- Updated package.json with npm publishing configuration
- Improved README.md with better documentation
- Enhanced web interface with security improvements

### Fixed

- Various code quality improvements based on linting rules

## [0.1.0] (initial development version)

### Added

- Initial release
- CD48 JavaScript library (cd48.js)
- Web-based control interface (index.html)
- Web Serial API integration
- Full device control:
  - Read counts from all 8 channels
  - Configure trigger levels
  - Set input impedance (50Ω / High-Z)
  - Configure DAC output
  - Channel configuration
  - LED testing
- High-level measurement functions:
  - Rate measurements
  - Coincidence measurements with accidental correction
- Example applications:
  - Simple monitor
  - Coincidence measurement
- GitHub Pages deployment
- MIT License
- README.md with comprehensive documentation
