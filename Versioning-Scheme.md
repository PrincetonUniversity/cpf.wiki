Starting from Feb 10, 2021, CPF, NOELLE, and SCAF are switching to a new version numbering scheme.

## Numbering Scheme

The numbering is in the form of [vMajor.Minor.Revision]

- Major: Each major version matches a specific LLVM version (e.g., version 9 matches LLVM 9, version 11 matches LLVM 11)
- Minor: Starts from 0, each minor version represents either one or more API replacements/removals that might impact the users OR a forced update every six months (minimum minor update frequency)
- Revision: Starts from 0, each revision version may include bug fixes or incremental improvements

## Update Frequency

- Major: Matches the LLVM releases on a best-effort basis
- Minor: At least once per six months, at most once per month (1/month ~ 2/year)
- Revision: At least once per month, at most twice per week (2/week ~ 1/month)

## Changes of Development Procedure

- The main/master branch is now free for development, i.e., does not need to be stable.
- The version number (tag) will be used in the Makefile to match a stable version of dependencies when building.
- CPF/NOELLE/SCAF need not conform to the same version number; each of them can update their version based on development speed. The version matching process should be hidden from the user (in the Makefiles).

## Releasing and Testing Procedure

### Releasing

Before releasing a version, the group should test the version thoroughly against the test suites and the previous release.
A release note should come with each release (including revisions). It should include concise descriptions of new features and bug fixes. If new APIs are introduced, an issue should be created to describe each API in detail.
The point of contact who is in charge of the release should check the changes and author the release.

### Responsibilities

Northwestern Group is in charge of releasing and testing NOELLE.
Princeton Liberty Groupis in charge of releasing and testing CPF and SCAF.

### Current Testing Infrastructure

- NOELLE: automatic unit tests, automatic integration tests, automatic performance tests
- CPF: automatic building test, manual integration tests, automatic performance test
- SCAF: no test is available at the moment, the functionality is checked by NOELLE’s test suite.
