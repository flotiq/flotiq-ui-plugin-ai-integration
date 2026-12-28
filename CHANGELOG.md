# CHANGELOG

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0]

### Changed

- Dependabot updates: i18next 27.2.10, prettier 3.10.1, postcss 8.5.34, globals 17.14.0, eslint 10.16.0 #26360

## [0.3.2]

### Fixed

- Auto-generate no longer polls the job status in the background - the progress is tracked only when the media editor is opened #28482

## [0.3.1]

### Changed

- Dependencies update #28291

## [0.3.0]

### Added

- Generate alt and title button in the media editor
- Auto-generate: title and alt are generated in the background for images uploaded in the Flotiq panel
- Title and alt are generated in the language of the user's account
- Generation history panel in the sidebar of the media editor
- Log details modal 

## [0.2.1]

### Fixed

- Plugin picks the worker URL from the Flotiq API domain, so it connects to the staging worker when running on staging

## [0.2.0]

### Added

- Model field offers the provider models as a list when the worker returns them, and stays a text input otherwise 

## [0.1.0]

### Added

- AI Integration plugin config modal
