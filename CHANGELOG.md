# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
The rules for this file:
  * entries are sorted newest-first.
  * summarize sets of changes - don't reproduce every git log comment here.
  * don't ever delete anything.
  * keep the format consistent:
    * do not use tabs but use spaces for formatting
    * 79 char width
    * YYYY-MM-DD date format (following ISO 8601)
  * accompany each entry with github issue/PR number (Issue #xyz)
-->

## [Unreleased]

### Authors
<!-- GitHub usernames of contributors to this release -->
- lilyminium
- IAlibay
- fiona-naughton
- ianmkenney
- RMeli
- orbeckst
- ljwoods2
- ojeda-e

### Added
<!-- New added features -->
- Add example of API import with unit tests using pytest parametrize (PR #161)
- Extend license options to MIT (default), GPLv3+, BSD 3-clause and Apache 2 (PR #156)
- Add black configurartion to `pyproject.toml` (Issue #73, PR #75)
- Cookiecutter version dependency (Issue #33, PR #46)
- Configuration files for external hooks (PR #9)
- Overhaul cookiecutter CI (PR #10, #26)
- Overhaul cookie CI (PR #7, #28)
- New packaging standard (PR #6)
- Analysis template (PR #19)
- Added Python 3.11 to cookiecutter build matrix (Issue #68)


### Fixed
<!-- Bug fixes -->
- Build docs by fixing `repo_name` cookiecutter cli (Issue #157, PR #158)
- Updated mambaforge version in `readthedocs.yaml` (Issue #132, PR #133)
- Switched deprecated pkg_resources to use importlib (PR #122, Issue #121)
- Fixed pypi_check with lowercase (PR #118, Issue #112)
- Fixed ModuleNotFound after installation (Issue #113, PR #115) 
- Fix cookie pypi_check test (PR #45)
- Bump minimum Python version to 3.9 in line with CI build matrix (#70)
- Propagate `**kwargs` to `AnalysisBase` (PR #66)
- Exclude `if TYPE_CHECKING:` branches from code coverage report (PR #67)
- Remove redundant code of conduct document (Issue #42)
- Generated template shipped with broken CI options (PR #41)
- Added MDA install for CI pylint check (Issue #47, PR #48)
- Cookiecutter docs configuration sys.path change must come before import (Issue #60)
- Avoid codecov upload limit failures in generated repositories by not
  running codecov in CRON CI (Issue #54, PR#58)
- Removed Python 3.8 from cookiecutter build matrix (Issue #59)

### Changed
<!-- Changes in existing functionality -->
- Update hook scripts to use main branch (PR #5)
- Update code of conduct (PR #4)
- Update cookie contents with basic structure (#8)
- Update cookiecutter options (#2)
- Documentation (PR #25, #30)
- Removed LGTM badge from README (PR #52)
- Transferred URLs out of README (PR #80)
- Switched to micromamba for CI (Issue #140, PR#165)


### Deprecated
<!-- Soon-to-be removed features -->

### Removed
<!-- Removed features -->
- Unused `_version.py` references (PR #160)
- Unused files from MolSSI
- `canvas` entrypoint (Issue #40, PR #45)
