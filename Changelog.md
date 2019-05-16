# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).


## [master-UNRELEASED]

## [1.6.x-UNRELEASED]
### Added
- Add optional scmTag extra field

## [1.5.0]
### Added
- When import of a build is triggered again, import the build with higer revision number.

## [1.4.2]

### Fixed
- [NCL-4401] Fix the guessing of version for all cases.

## [1.4.1]

### Fixed
- [NCL-4236] Allow any authenticated user to do some stuff
- [NCL-4384][NCL-4382] Fixed issue with reporting some errors

## [1.4.0]
### Added
- When build version is not provided, it's guessed from the artifacts being pushed
- Added monitoring

### Changed
- Builds without artifacts are now skipped
- Moved to EAP 7.1.2

### Fixed
- Milestone import now works with temporary builds

## [1.3.0]
### Added
- Add new endpoint for single build push
- Add new endpoint for untaging builds
- Add release script for easier releases

### Changed
- Improved error handling and reporting
- Censor security token in toString
- Blacklisted artifacts in milestone are not pushed to Koji

### Deprecated
- Milestone import process (maybe to be replaced by single build aproach, maybe to return)

### Fixed
- Fix push of builds with several same-filename files
- Improved stability/error reporting

# Template
## [<version>] - <yyyy>-<mm>-<dd>
### Added
- Section

### Changed
- Section

### Deprecated
- Section

### Removed
- Section

### Fixed
- Section

### Security
- Section

