# Changelog

## v5.5.2-preview.6 - 2026-12-31

### Internal

DevOps changes only.
## v5.5.2-preview.5 - 2026-12-20

### Internal

- sync the shared files with vm2.Templates

## v5.5.2-preview.4 - 2026-12-07

### Internal

- add warning that 'global.json' must not contain comments or trailing commas.

## v5.5.2-preview.3 - 2026-12-05

### Fixed

- change AutoMerge.yaml 'on:' from 'pull_request_target' to 'pull_request'

## v5.5.2-preview.2 - 2026-12-01

### Internal

- add comment to D.P.p.

## v5.5.2-preview.1 - 2026-12-01

### Internal

- update .gitignore

## v5.5.1 - 2026-12-01

See prereleases below.

## v5.5.1-preview.5 - 2026-12-01

### Internal

- diff-share
- refresh NuGet lock files
- diff-share
- refresh NuGet lock files
- diff-share
- refresh NuGet lock files
- diff-share

## v5.5.1-preview.4 - 2026-12-01

### Internal

- diff-shared
- update CLOUDE.md
- diff-shared
- refresh NuGet lock files

## v5.5.1-preview.3 - 2026-10-25

### Fixed

- remove remove_traps

## v5.5.1-preview.2 - 2026-10-22

### Fixed

- instead of examples/*.lock.json -> examples/packages.lock.json

## v5.5.1-preview.1 - 2026-10-19

### Internal

- promote to stable v5.5.0
- update changelog for v5.5.0

## v5.5.0 - 2026-10-15

See prereleases below.

## v5.5.0-preview.3 - 2026-10-15

### Fixed

- accept the general "G" format in Ulid formatting

## v5.5.0-preview.2 - 2026-10-15

### Internal

- fix wrong names, paths and links, a non-compiling sample, and inaccurate claims
- rewrite "The UlidFactory in a Distributed System"
- update the performance table
- corrected text about monotonic visibility

## v5.5.0-preview.1 - 2026-10-15

### Added

- implement ISpanFormattable, IUtf8SpanFormattable, ISpanParsable and IUtf8SpanParsable

### Internal

- add string interpolation benchmark for Ulid

## v5.4.3-preview.8 - 2026-10-15

### Fixed

- detailed format dropped a random digit; upper-case formats printed nothing

## v5.4.3-preview.7 - 2026-10-15

### Fixed

- keep ULIDs monotonic when threads race or the clock steps back
- hash all four 32-bit words of the ULID to prevent seed-independent collisions
- reject UTF-16 characters whose low byte is a valid Crockford digit
- un-delete CrockfordDigitValues
- undo the undo...

### Internal

- add UlidOperations benchmarks for equality, ordering, hashing and conversions
- shuffle before deriving the equal-value copies in UlidOperations
- move the new constants into Ulid.Constants and remove the not used CrockfordDigitValues
- update packages
- upgrade .NET SDK to 10.0.402
- update packages

### Performance

- hold the ULID as two ulong halves instead of a heap-allocated byte array

## v5.4.3-preview.6 - 2026-10-12

### Internal

- diff-shared CONVENTIONS.md

## v5.4.3-preview.5 - 2026-10-07

### Internal

- update NuGet package versions in Directory.Packages.props

## v5.4.3-preview.4 - 2026-10-07

### Internal

- update NuGet package versions in Directory.Packages.props

## v5.4.3-preview.3 - 2026-10-05

### Internal

- diff-shared

## v5.4.3-preview.2 - 2026-10-05

### Internal

- update conventions and workflow scripts for clarity and consistency

## v5.4.3-preview.1 - 2026-10-04

### Internal

- promote to stable v5.4.2
- update changelog for v5.4.2
- diff-shared

## v5.4.2 - 2026-10-03

See prereleases below.

## v5.4.2-preview.2 - 2026-10-03

### Fixed

- update CI workflows for improved condition checks and logging; bump vm2.TestUtilities version to 2.1.6
- update vm2.TestUtilities to version 2.1.6 and adjust dependencies in packages.lock.json

### Internal

- diff-share, and sync with DevOps changes
- diff-shared

## v5.4.2-preview.1 - 2026-09-22

### Fixed

- enhance manual trigger logging in workflows for better visibility by writing to GITHUB_STEP_SUMMARY

### Internal

- promote to stable v5.4.1
- update changelog for v5.4.1
- sync with diff-shared

## v5.4.1 - 2026-09-21

See prereleases below.

## v5.4.1-preview.2 - 2026-09-21

### Fixed

- update Prerelease and Release workflows to improve environment variable handling and security
- diff-shared

### Internal

- diff-shared CONVENTIONS.md

## v5.4.1-preview.1 - 2026-09-21

### Fixed

- update Prerelease and Release workflows to improve environment variable handling and security
- security fixes

### Internal

- promote to stable v5.4.0
- update changelog for v5.4.0

## v5.4.0 - 2026-09-20

See prereleases below.

## v5.4.0-preview.1 - 2026-09-20

### Added

- add skip-build workflow_dispatch input

### Fixed

- align workflows with vm2.DevOps big-bang cleanup (dotnet-version, Configuration, ArtifactsPath)
- pass ref: big-bang explicitly to setup-env/gather-inputs calls
- remove ref: big-bang, setup-env now self-detects it
- add Directory.Solution.props to fix solution-build Configuration
- update dump_vars command in workflows
- use --markdown when dump_vars goes to_summary
- validate_json_array is a by-reference validator, not a stdout function
- flatten downloaded package artifacts before publishing
- obtain the NuGet.org trusted-publishing key here, pass it to _prerelease.yaml
- Add file header template for licensing
- file header in .editorconfig

### Internal

- update dependencies, temp. work with big-bang branch of DevOps, added SPDX, diff-shared updates
- temporarily list every project individually in BUILD_PROJECTS
- temporarily allow manual Prerelease dispatch from big-bang
- update changelog for v5.3.0-preview.1
- update changelog for v5.3.0-preview.2
- update changelog for v5.3.0-preview.3
- update changelog for v5.3.0-preview.4
- update changelog for v5.3.0-preview.5
- drop ARTIFACTS_PATH from Prerelease.yaml's own download/publish job
- update changelog for v5.3.0-preview.6
- Prerelease.yaml shrinks to gather-params + one call to _prerelease.yaml
- update changelog for v5.3.0-preview.7
- update changelog for v5.3.0-preview.8
- update changelog for v5.3.0-preview.9
- update changelog for v5.3.0
- ref the main branch instead of the temp. test branch when using actions and callable scripts
- remove target-framework input from RefreshLockFiles workflow
- diff-shared
- remove duplicate file header template from .editorconfig
- synced with diff-shared
- update CI and workflow documentation for quoting GitHub Actions expressions and using arguments arrays

## v5.3.0 - 2026-09-19

See prereleases below.

## v5.3.0-preview.9 - 2026-09-19

### Internal

DevOps changes only.
## v5.3.0-preview.8 - 2026-09-19

### Fixed

- obtain the NuGet.org trusted-publishing key here, pass it to _prerelease.yaml

### Internal

- trigger prerelease test

## v5.3.0-preview.7 - 2026-09-19

### Internal

- Prerelease.yaml shrinks to gather-params + one call to _prerelease.yaml
- trigger prerelease test

## v5.3.0-preview.6 - 2026-09-18

### Internal

- drop ARTIFACTS_PATH from Prerelease.yaml's own download/publish job
- trigger prerelease test

## v5.3.0-preview.5 - 2026-09-18

### Fixed

- flatten downloaded package artifacts before publishing

### Internal

- trigger prerelease test

## v5.3.0-preview.4 - 2026-09-18

### Internal

- trigger prerelease test

## v5.3.0-preview.3 - 2026-09-18

### Internal

- trigger prerelease test

## v5.3.0-preview.2 - 2026-09-18

### Internal

- trigger prerelease test

## v5.3.0-preview.1 - 2026-09-18

### Added

- add skip-build workflow_dispatch input

### Fixed

- change the MinVerDefaultPreReleaseIdentifiers to preview.0; separate artifacts output layout settings with a comment
- align workflows with vm2.DevOps big-bang cleanup (dotnet-version, Configuration, ArtifactsPath)
- pass ref: big-bang explicitly to setup-env/gather-inputs calls
- remove ref: big-bang, setup-env now self-detects it
- add Directory.Solution.props to fix solution-build Configuration
- update dump_vars command in workflows
- use --markdown when dump_vars goes to_summary
- validate_json_array is a by-reference validator, not a stdout function

### Internal

- update dependencies
- drop UTF-8 BOM from *.cs files; standardize on charset = utf-8
- update dependencies, temp. work with big-bang branch of DevOps, added SPDX, diff-shared updates
- temporarily list every project individually in BUILD_PROJECTS
- temporarily allow manual Prerelease dispatch from big-bang

## v5.2.2-preview.11 - 2026-08-03

### Internal

- promote to stable 5.2.2-preview.11
- promote to stable 5.2.2-preview.011
- promote to stable 5.2.2-preview.011

## v5.2.2-preview.10 - 2026-08-03

### Internal

- promote to stable 5.2.2-preview.10

## v5.2.2-preview.9 - 2026-08-03

### Internal

- enhance Prerelease workflow to include NuGet package publishing steps
- add read permissions for actions in Prerelease workflow

## v5.2.2-preview.8 - 2026-08-02

### Internal

- promote to stable 'v5.2.2-preview.8'

## v5.2.2-preview.7 - 2026-08-02

### Internal

- enhance variable dumping in workflows to support markdown formatting

## v5.2.2-preview.6 - 2026-08-02

### Internal

- add variable dumping in get-params job for better debugging

## v5.2.2-preview.5 - 2026-08-02

### Internal

- update CI and workflow files for consistency in environment variables

## v5.2.2-preview.4 - 2026-08-02

### Internal

- update NuGet username in workflows for consistency

## v5.2.2-preview.3 - 2026-08-02

### Internal

- remove unused package-projects-len output from workflows

## v5.2.2-preview.2 - 2026-07-31

### Internal

- clean up comments and formatting in workflow files

## v5.2.2-preview.1 - 2026-07-31

### Fixed

- clarify implicit usings in conventions for consistency

### Internal

- change `.github/copilot-instructions.md` to refer to both `CONVENTIONS.md` AND to `../CLAUDE.md`
- update changelog for v5.2.1
- update Copilot instructions header to reflect correct package name
- enhance conventions for instance and extension methods
- update conventions to include interface honesty and AI co-authorship guidelines
- enhance conventions for AI coding assistants and testing requirements
- Update SDK and package versions across the project
- update package versions for System.CommandLine, CodeCoverage, and NSubstitute
- update NuGet server configuration and username in workflows; bump vm2.TestUtilities version to 2.1.4
- update dependencies

## v5.2.1 - 2026-06-29

See prereleases below.

## v5.2.1-preview.6 - 2026-06-26

### Fixed

- update conventions for async handling and error management
- remove unnecessary nullability annotations for string parameters
- update timestamp provider description for clarity and consistency

### Internal

- Bump the minor-and-patch group with 1 update
- diff-shared
- diff-shared

## v5.2.1-preview.5 - 2026-06-20

### Internal

- update packages

## v5.2.1-preview.4 - 2026-06-19

### Internal

- sync CONVENTIONS.md

## v5.2.1-preview.3 - 2026-06-18

### Fixed

- drop TOC from AI docs - they don't need it. Replace perf.data ref with ref to the README.md

## v5.2.1-preview.2 - 2026-06-17

### Internal

- sync, no code changes
- Bump the minor-and-patch group with 2 updates
- update dependencies; copilot-instructions
- rename
- update AI documentation and improve comments for clarity
- update project files and documentation for clarity and accuracy
- update performance benchmarks and add roadmap section to AI docs

## v5.2.1-preview.1 - 2026-06-11

### Internal

- promote to stable v5.2.0
- update changelog for v5.2.0
- update cache-pattern description for clarity

## v5.2.0 - 2026-06-11

See prereleases below.

## v5.2.0-preview.2 - 2026-06-11

### Internal

- changed comments and UI for clarity

## v5.2.0-preview.1 - 2026-06-11

### Added

- add workflow to rebuild benchmark history
- update RebuildBenchmarkHistory.yaml with improved comments and remove unused matrix strategy

### Fixed

- adjust comments for clarity in RebuildBenchmarkHistory.yaml

## v5.1.1-preview.1 - 2026-06-10

### Fixed

- correct variable names and improve benchmark operations per invoke
- re-add OperationsPerInvoke
- rename optimization discards in benchmark methods

### Internal

- promote to stable v5.1.0
- update changelog for v5.1.0
- update dependencies
- update Microsoft packages to version 10.0.9 in packages.lock.json
- update vm2.TestUtilities to version 2.1.1

### Performance

- add OperationsPerInvoke=1000 to benchmark tests for improved performance measurement

## v5.1.0 - 2026-06-09

See prereleases below.

## v5.1.0-preview.1 - 2026-06-09

### Added

- add max generation collection thresholds to CI environment variables

### Internal

- promote to stable v5.0.1
- update changelog for v5.0.1
- Bump the minor-and-patch group with 1 update
- enhance parameter validation in UlidConverter and Ulid constructors
- update vm2.TestUtilities to version 2.1.0
- update package locks
- simplify parameter validation in Ulid constructor and converter

## v5.0.1 - 2026-06-05

See prereleases below.

## v5.0.1-preview.2 - 2026-06-05

### Fixed

- update commit prefix for git-cliff to include 'tests' and adjust documentation
- remove trailing newline from file header template

## v5.0.1-preview.1 - 2026-06-04

### Fixed

- update .gitattributes to clarify line ending normalization for .cs files
- streamline the dev. environment for multi-OS/multi-IDE and for consistent configuration of AI

### Internal

- promote to stable v5.0.0
- update changelog for v5.0.0

## v5.0.0 - 2026-05-29

See prereleases below.

## v5.0.0-preview.1 - 2026-05-29

### Fixed

- disable AoT, refactor Directory.Build.props
- correct variable name for JsonSerializerSettings in UlidNsConverterTests
- update project paths in CI configuration and Directory.Build.props for consistency
- add OutputType property to project files for consistency
- remove AssemblyName property for consistency in project file
- remove AssemblyName property for consistency in benchmark and test project files
- rename benchmark project file and update references for consistency
- update PackageProjectUrl for accuracy in project file
- update UlidConverter comments for consistency in type references
- update .gitattributes for consistent line endings and add AOT guidelines to conventions
- update test utilities package version to 2.0.2 and improve regex conditions in build props
- update vm2.TestUtilities package version to 2.0.2
- update benchmark tests instructions for clarity and add missing command line options

### Internal

- update vm2.TestUtilities package version to 1.5.2 and clarify package reference comments
- use per test JsonSerializerSettings
- renamed folders and projects from UlidType to Ulid
- **BREAKING:** established and followed the names of namespace, projects, assemblies, folders. BREAKING CHANGE
- **BREAKING:** follow the new conventions
- diff-shared.sh
- cosmetic change for consistency
- change "test/" to "tests/"

## v4.0.1 - 2026-05-21

See prereleases below.

## v4.0.0 - 2026-05-20

See prereleases below.

## v4.0.0-preview.2 - 2026-05-20

### Internal

- update performance benchmarks in README.md
- refine performance section in README.md by removing outdated benchmark details

## v4.0.0-preview.1 - 2026-05-20

### Internal

- **BREAKING:** replace IClock and SystemClock with TimeProvider
- update package dependencies to version 10.0.8
- add Microsoft.Extensions.TimeProvider.Testing package and use FakeTimeProvider

## v3.2.0-preview.2 - 2026-05-20

### Internal

- Bump the minor-and-patch group with 1 update
- Update package dependencies and add Copilot instructions
- Update Copilot instructions header to reflect package name change
- rebuild *.lock.json

## v3.2.0-preview.1 - 2026-05-18

### Added

- add telemetry opt-out and first-time experience skip for .NET CLI
- add NSubstitute package references for testing

### Internal

- promote to stable v3.1.1
- update changelog for v3.1.1
- sync with diff-shared
- update dependencies
- update package versions to 10.0.8 and improve auto-merge workflow documentation
- update permissions for refresh lockfiles workflow
- Bump the minor-and-patch group with 15 updates
- refresh NuGet lock files
- update dependencies .net sdk 10.0.8

## v3.1.1 - 2026-04-30

See prereleases below.

## v3.1.1-preview.6 - 2026-04-30

### Fixed

- correct typos and improve clarity in CONVENTIONS.md

### Internal

- move the needle
- Bump the minor-and-patch group with 1 update

## v3.1.1-preview.5 - 2026-04-30

### Internal

- Bump the minor-and-patch group with 1 update

## v3.1.1-preview.4 - 2026-04-24

### Fixed

- adjust trim setting in changelog files for consistent formatting

### Internal

- clean-up changelog formatting

## v3.1.1-preview.3 - 2026-04-22

### Fixed

- correct invalid prerelease version headers in CHANGELOG

## v3.1.1-preview.1 - 2026-04-22

### Internal

- add shared conventions document for vm2 packages and claude
- diff-shared
- update changelog for v3.1.1-preview.1

## v3.1.1-preview.1 - 2026-04-22

### Internal

- add shared conventions document for vm2 packages and claude
- diff-shared

## v3.1.1-preview.2 - 2026-04-22

### Internal

- fix formatting in changelog body for consistency
- update dependencies and rebuild the packages.lock.json files
- update dependencies and rebuild the packages.lock.json files

### deps

- Bump the minor-and-patch group with 2 updates

## v3.1.0 - 2026-04-14

See prereleases below.

## v3.1.0-preview.3 - 2026-04-14

### Internal

- sync round-3 changelog templates and bump TestUtilities to 1.4.4

## v3.1.0-preview.2 - 2026-04-14

### Fixed

- tighten tag_pattern in cliff.prerelease.toml to strict SemVer prerelease format

### Internal

- update vm2.TestUtilities version to 1.4.3 and adjust tag_pattern for semantic versioning
- update vm2.TestUtilities version to 1.4.3 in package locks

## v3.1.0-preview.1 - 2026-04-14

### Fixed

- update tag_pattern regex to enforce semantic versioning format
- tighten tag_pattern in cliff.prerelease.toml to strict SemVer with prerelease suffix

### Internal

- cosmetic
- bump vm2.TestUtilities to 1.4.2 and align changelog parser
- update documentation regex for commit messages and add pull request template
- update changelog release-header template
- update gitmessage template

### deps

- Bump the minor-and-patch group with 1 update

## v3.0.3-preview.2 - 2026-04-11

### Fixed

- remove duplicate v3.0.1-preview.2 section in CHANGELOG
- remove duplicate v3.0.1 section in CHANGELOG

### Internal

- update CHANGELOG to stick to common formatting for breaking changes
- update CHANGELOG to reflect removal of inconsistent static methods from Ulid struct
- UlidTests inherit from TestBase, update CHANGELOG for breaking changes in Ulid struct and improve formatting
- update CHANGELOG formatting and improve clarity in Codecov configuration
- clean up CHANGELOG formatting and add new overloads for Ulid parsing

## v3.0.3-preview.1 - 2026-04-11

### Internal

- update CHANGELOG to stick to common formatting for breaking changes
- update CHANGELOG to reflect removal of inconsistent static methods from Ulid struct
- update vm2.TestUtilities to version 1.4.0 and inherit test classes from TestBase
- UlidTests inherit from TestBase, update CHANGELOG for breaking changes in Ulid struct and improve formatting

## v3.0.2 - 2026-04-10

See prereleases below.

## v3.0.2-preview.1 - 2026-04-10

### Internal

- clean up CHANGELOG formatting and update cliff.prerelease.toml template

## v3.0.1 - 2026-04-10

### Internal

- curate changelog for v2.0.1-preview.1 through v3.0.0
- update changelog for v3.0.1

## v3.0.1-preview.1 - 2026-04-10

### Fixed

- curate CHANGELOG and fix git-cliff template for v2.x

## v3.0.0 - 2026-04-10

See prereleases below.

## v3.0.0-preview.1 - 2026-04-10

### Changed

- **BREAKING:** Renamed namespace `vm2.Serialization` to `vm2.UlidSerialization`
- **BREAKING:** Changed implicit `string` conversion to explicit for `Ulid`

### Removed

- **BREAKING:** Removed `IEqualityComparer<Ulid>` implementation from `Ulid`

### Internal

- Update copyright year to 2025-2026
- Add JSON and Markdown exporters and `MemoryDiagnoser` to benchmark classes
- Update CI workflows, package dependencies, and vm2.TestUtilities to 1.3.1

## v2.1.1-preview.1 - 2026-03-25

### Internal

- Clean up formatting in CHANGELOG.md

## v2.1.0 - 2026-03-24

See prereleases below.

## v2.1.0-preview.2 - 2026-03-24

### Internal

- Update workflow files to remove default values for environment variables

## v2.1.0-preview.1 - 2026-03-24

### Internal

- Update CI, Prerelease, and Release workflows for consistency
- Update vm2.TestUtilities to 1.3.0 and package dependencies to 10.0.5
- Add auto-merge workflow and Dependabot improvements

## v2.0.1 - 2026-03-08

See prereleases below.

## v2.0.1-preview.1 - 2026-03-08

### Internal

- Add security category to changelog configuration
- Streamline CHANGELOG.md updates

## v2.0.0 - 2026-03-08

See prereleases v2.0.0-preview.1 and v2.0.0-preview.2 below for full details.

### Summary

- **BREAKING:** Removed `GetTimestampFromUlid`, `PutTimestampToUlid`, and optional parameter from `NewUlid`.

  This is a breaking change because any code that called these methods or used the optional parameter will no longer compile.
  Users will need to update their code to use the new API for working with timestamps and generating ULIDs.

- **BREAKING:** Removed `TryWrite(Span<byte>, bool)` in favor of `TryWriteUtf8(Span<byte>)`.

  This is a breaking change because any code that called the old `TryWrite` method with the `asUtf8` parameter will no longer
  compile. Users will need to update their code to call the new `TryWriteUtf8` method instead.

- Added UTF-8 parse/write overloads, performance improvements.

## v2.0.0-preview.2 - 2026-03-08

### Internal

DevOps changes only.

## v2.0.0-preview.1 - 2026-02-24

### Removed

- **BREAKING:** Removed the static methods `GetTimestampFromUlid(in ReadOnlySpan<byte> ulidBytes)` and
  `PutTimestampToUlid(in DateTime timestamp, Span<byte> ulidBytes)` from the `Ulid` struct, as they were not consistent with
  the rest of the API and had confusing semantics.

  This is a breaking change because any code that called these methods will no longer compile. If users need to get or put
  timestamps in ULIDs, they can use the `UlidFactory` class with the appropriate providers instead.

- **BREAKING:** Removed the parameter of the static method `Ulid.NewUlid(/*IUlidRandomProvider?
  ulidRandomProvider = null*/)`, as it had confusing side effects and was incomplete: it accepted a random provider but no
  timestamp provider. Now, the method simply generates a new ULID using the default random and timestamp providers.

  This is a breaking change because any code that called `Ulid.NewUlid()` with a custom random provider will no longer compile.
  If users need to use a custom random provider, they can create an instance of `UlidFactory` with the desired providers and
  call `factory.NewUlid()` instead.

- **BREAKING:** Removed the method `public readonly bool TryWrite(Span<byte> destination, bool asUtf8)`. Use
  `public readonly bool TryWriteUtf8(in Span<byte> destination)` instead, to clarify the semantics of writing ULIDs as UTF-8
  encoded byte spans.

### Added

Added new overloads `Ulid.Parse(ReadOnlySpan<byte> utf8Bytes)` and
`Ulid.TryParse(ReadOnlySpan<byte> utf8Bytes, out Ulid result)` to parse ULIDs from UTF-8 encoded byte spans. The existing
`Parse` and `TryParse` methods that take `ReadOnlySpan<char>` are still available and unchanged.

### Performance

Some performance improvements in **`parse`** and **`write`** families of methods.

## v1.0.9 - 2026-02-16

### Internal

DevOps build pipeline changes.

## v1.0.8 - 2026-02-14

### Added

UlidTool project to provide a command-line interface for generating and parsing ULIDs. The tool is built on top of the
`vm2.Ulid` library and can be used for quick ULID generation or parsing without writing code.

### Internal

Build pipeline changes to include the new UlidTool project in the CI process and package it for release.

## v1.0.7 - 2026-02-13

### Changed

Dependencies to .NET SDK 10.0.3 and latest build pipeline templates from vm2.DevOps.

## v1.0.6 - 2026-02-09

### Internal

DevOps build pipeline changes

## v1.0.5 - 2026-02-09

### Internal

DevOps build pipeline changes

## v1.0.4 - 2026-01-02

### Added

- IClock interface and SystemClock implementation to get the current time used by UlidFactory (testability!).
- JSON serializers for both `System.Text.Json` and `Newtonsoft.Json`
- Method `public readonly bool TryWriteUtf8(in Span<byte> destination)` (see also [Changed](#changed) below)
- Implicit conversion to/from `string` and `Guid`
- Unit tests for the new features above and the fixed bug below.

### Changed

Small API changes that clarify the semantic of some input parameters:

- Change the constructor `public Ulid(in ReadOnlySpan<byte> bytes)` to `public Ulid(in ReadOnlySpan<byte> bytes, bool isUtf8)`.
  The constructor used to guess whether the input is raw bytes or UTF-8 sequence of characters by the length of the parameter
  `bytes`. Now, let the caller state their intention explicitly.
- Similar change for `public readonly bool TryWrite(Span<byte> destination, bool asUtf8)` - added the explicit parameter
  `asUtf8`.
- Keeping the semantics of the `Parse` and `TryParse` methods: always parsing either UTF-16 characters (`ReadOnlySpan<char>`)
  or UTF-8 characters (`ReadOnlySpan<byte>`).
- Minor stylistic code changes.

### Fixed

- Fixed bug where the UlidFactory could produce non-monotonic ULIDs when called within the same millisecond and the last byte
  of the previous ULID was `0xFF`.

### Performance

- Small optimization of `UlidToString()`: Using the new `string.Create` (thank you Stephen Toub!).

### Internal

DevOps build pipeline changes

## v1.0.3 - Skipped

## v1.0.2 - 2025-09-19

### Changed

- Suppress creation of packages for the example project(s).

## v1.0.1 - 2025-09-19

### Changed

- Changed the package name from `vm2.Ulid` to `Vm.Ulid`.
- Changed also in the README.md and other documentation files.

## v1.0.0 - 2025-09-19

- The initial version.

## Usage Notes

> [!TIP] Be disciplined with your commit messages and let git-cliff do the work of updating this file.
>
> **Added:**
>
> - add new features here
> - commit prefix for git-cliff: `feat:`
>
> **Changed:**
>
> - add behavior changes here
> - commit prefix for git-cliff: `refactor:`
>
> **Fixed:**
>
> - add bug fixes here
> - commit prefix for git-cliff: `fix:`
>
> **Performance**
>
> - add performance improvements here
> - commit prefix for git-cliff: `perf:`
>
> **Removed**
>
> - add removed/obsolete items
> - commit prefix for git-cliff: `revert:` or `remove:`
>
> **Security**
>
> - add security-related changes
> - commit prefix for git-cliff: `security:`
>
> **Internal**
>
> - add internal changes here
> - commit prefix for git-cliff: `refactor:`, `docs:`, `style:`, `test:`, `chore:`, `ci:`, `build:`
>

## References

This format follows:

- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
- [Semantic Versioning](https://semver.org/)
- Version numbers are produced by [MinVer](./ReleaseProcess.md) from Git tags.
