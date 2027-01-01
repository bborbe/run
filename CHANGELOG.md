# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/getsentry/sentry-go to v0.50.1

## v1.13.3

- chore: update go module dependencies

## v1.13.2

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/onsi/ginkgo/v2 to v2.35.0

## v1.13.1

- chore: update github.com/bborbe/errors to v1.7.1

## v1.13.0

- feat: add `WithMaxRunningDuration` and `WithCurrentDateTime` options to `NewParallelSkipper` so a stale lock held by a hung action is force-released, and log skips at default level (fixes silent permanent skipping)

## v1.12.3

- chore: remove stale vulnerability ignore IDs that no longer apply (govulncheck, trivy)

## v1.12.2

- chore: drop the CVE alias CVE-2026-33817 of the withdrawn go.etcd.io/bbolt advisory from `.trivyignore`

## v1.12.1

- chore: remove the withdrawn advisories GO-2026-4923 and GHSA-6jwv-w5xf-7j27 (go.etcd.io/bbolt) from `VULNCHECK_IGNORE` and `.osv-scanner.toml`

## v1.12.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v1.11.13

- chore: update github.com/bborbe/errors to v1.6.7

## v1.11.12

- chore: update Go to 1.27.4

## v1.11.11

- chore: update go module dependencies

## v1.11.10

- chore: update github.com/bborbe/errors to v1.6.6

## v1.11.9

- chore: update go module dependencies

## v1.11.8

- chore: update go module dependencies

## v1.11.7

- chore: update go module dependencies

## v1.11.6

- chore: update go module dependencies

## v1.11.5

- chore: update github.com/bborbe/errors to v1.6.5, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0

## v1.11.4

- chore: update github.com/bborbe/errors to v1.6.4

## v1.11.3

- chore: update Go to 1.27.3

## v1.11.2

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.3, github.com/getsentry/sentry-go to v0.50.0, github.com/prometheus/client_golang to v1.25.0

## v1.11.1

- fix: sync `tools.env` to the canonical `bborbe/go-skeleton` pins (`golangci-lint` v2.13.1 -> v2.14.0, `osv-scanner` v2.3.1 -> v2.6.0), bump `golang.org/x/net` to v0.60.0, and ignore the Go 1.27.2 stdlib advisories in `VULNCHECK_IGNORE`, so `make precommit` passes under Go 1.27.2.

## v1.11.0

- feat: add .reviewignore for the PR size gate

## v1.10.3

- chore: update Go to 1.27.1 and github.com/bborbe/errors to v1.6.1

## v1.10.2

- chore: update go module dependencies

## v1.10.1

- chore: update Go to 1.27.0 and github.com/bborbe/errors to v1.6.0, github.com/getsentry/sentry-go to v0.49.0

## v1.10.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v1.9.37

- fix: Run gofmt last in the `format` target so golines' wrapping is normalized before the gofmt lint check
- fix: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0 (Go 1.27 toolchain compatibility)

## v1.9.36

- bump github.com/bborbe/errors to v1.5.18
- bump github.com/onsi/ginkgo/v2 to v2.32.1

## v1.9.35

- update Go to 1.26.6 and update dependencies (fixes GO-2026-5972, GO-2026-6090, CVE-2026-56864, CVE-2026-56865)

## v1.9.34

- fix: justify the #nosec G118 directive in ContextWithSig
- fix: CatchPanic returns bborbe/errors instead of fmt.Errorf

## v1.9.33

- update Go to 1.26.5 and update dependencies

## v1.9.32

- fix: Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v1.9.31

- Bump Go toolchain version to 1.26.5

## v1.9.30

- Bump github.com/bborbe/errors to v1.5.15

## v1.9.29

- Bump sentry-go from v0.46.2 to v0.47.0
- Bump ginkgo/v2 from v2.29.0 to v2.32.0, gomega from v1.41.0 to v1.42.1
- Bump golang.org/x/ indirect deps (net, sync, sys, text, tools, mod)
- Drop indirect go-difflib dependency

## v1.9.28

- bump go 1.26.3 → 1.26.4
- bump golang.org/x/net v0.53.0 → v0.55.0 (vuln fix)
- bump golang.org/x/sys v0.43.0 → v0.45.0, x/text v0.36.0 → v0.37.0
- drop standalone errcheck/gosec; move config into golangci.yml
- update vulncheck with ignore-list support

## v1.9.27

- revert: remove `syscall.SIGUSR1` and `syscall.SIGUSR2` from `ContextWithSig`'s `signal.Notify` list (added unintentionally in v1.9.26); the function again responds only to `os.Interrupt`, `SIGINT`, and `SIGTERM` as documented
- revert: remove the v1.9.26 "Signal delivery" Ginkgo tests; they were named after SIGTERM/SIGINT but actually sent SIGUSR1/SIGUSR2 to work around Ginkgo's signal interception, which produced misleading coverage
- note: the panic fix from v1.9.26 (`signal.Stop` instead of `close`) is preserved

## v1.9.26

- fix: Use signal.Stop instead of close to unregister signal.Notify in ContextWithSig, preventing panic on repeated signal delivery
- test: Add signal delivery coverage for ContextWithSig (SIGINT and SIGTERM paths)

## v1.9.25

- bump github.com/bborbe/errors v1.5.12 → v1.5.13
- bump github.com/onsi/ginkgo/v2 v2.28.3 → v2.29.0
- bump github.com/onsi/gomega v1.40.0 → v1.41.0
- update osv-scanner and trivy ignore lists

## v1.9.24

- bump go 1.26.2 → 1.26.3
- bump github.com/bborbe/errors v1.5.11 → v1.5.12
- bump github.com/getsentry/sentry-go v0.46.1 → v0.46.2

## v1.9.23

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 449 to 39 lines.
- chore: bump bborbe/errors to v1.5.11 (tools.env-migrated version, breaks tool-dep cascade)

## v1.9.22

- bump getsentry/sentry-go to v0.46.1
- bump onsi/ginkgo/v2 to v2.28.2
- bump securego/gosec/v2 to v2.26.1
- bump golang.org/x/vuln to v1.3.0
- bump anthropic-sdk-go, openai-go, otel, genai and other indirect deps

## v1.9.21

- Update bborbe/errors to v1.5.10
- Update getsentry/sentry-go to v0.46.0
- Update golang.org/x/vuln to v1.2.0
- Update go-git/go-git to v5.18.0
- Update golang.org/x stdlib deps (crypto, mod, net, tools, text, term)

## v1.9.20

- chore: update github.com/bborbe/errors to v1.5.10
- chore: update github.com/getsentry/sentry-go to v0.45.1
- chore: update golang.org/x/vuln to v1.2.0
- chore: update golang.org/x/crypto, net, mod, tools and other stdlib deps

## v1.9.19

- chore: update github.com/bborbe/errors to v1.5.10
- chore: update github.com/getsentry/sentry-go to v0.45.1
- chore: update golang.org/x/vuln to v1.2.0
- chore: update golang.org/x/tools, crypto, net, text, mod to latest

## v1.9.18

- fix variable shadowing of `panic` builtin in CatchPanic
- fix ignored return values from runner.Close() in tests
- refactor: remove unnecessary else branches after return statements
- rename test variable `max` to `maxCount` to avoid shadowing

## v1.9.17

- bump go 1.26.2, sentry-go v0.45.0, counterfeiter v6.12.2, golang.org/x/sys v0.43.0
- add vuln ignores for bbolt, bleve, pgx, aws-sdk CVEs
- improve vulncheck to filter known ignores via jq

## v1.9.16

- bump bborbe/errors to v1.5.9
- update golangci-lint and transitive dependencies
- add autoRelease flag to dark-factory config
- downgrade several indirect deps for compatibility

## v1.9.15

- Update dependencies to fix security vulnerabilities (go-git/v5 v5.17.2, buildkit v0.29.0)

## v1.9.14

- Update go-git/go-git to v5.17.1 (fix security vulnerabilities)

## v1.9.13

- pin opencontainers/runtime-spec to v1.2.0 via replace directive
- allow parallel golangci-lint runners

## v1.9.12

- Update dependencies: bborbe/errors, sentry-go, golangci-lint, osv-scanner
- Update containerd, docker, moby/buildkit, opencontainers deps
- Remove golang.org/x/lint/golint tool import from tools.go
- Update shoenig/go-modtool v0.5.0 → v0.7.1
- Various indirect dependency updates

## v1.9.11

- chore: confirm precommit passes and Definition of Done criteria are met

## v1.9.10

- chore: verify precommit passes with exit code 0 and Definition of Done criteria are met

## v1.9.9

- standardize Makefile: add mocks mkdir, reorder lint, multiline trivy, add .PHONY declarations
- setup dark-factory config

## v1.9.8

- upgrade golangci-lint from v1 to v2
- update bborbe/errors to v1.5.5

## v1.9.7

- Update gosec/v2 to v2.25.0
- Update openai-go/v3 to v3.28.0
- Update golang.org/x packages (crypto, mod, net, tools, text, term, telemetry)
- Update google.golang.org/genai to v1.50.0
- Update google.golang.org/genproto/googleapis/rpc

## v1.9.6

- update dependencies (bborbe/errors, osv-scanner, otel, grpc, go-git)
- remove large exclude block and replace directive from go.mod
- add new indirect deps (charm.land, bazelbuild/buildtools, clipperhouse)
- bump golang.org/x/{oauth2,sync,sys} and google.golang.org/grpc

## v1.9.5

- go mod update

## v1.9.4
- Fix gosec G118 false positive in ContextWithSig
- Update dependencies (bborbe/errors, getsentry/sentry-go, google/osv-scanner, goimports-reviser, kisielk/errcheck, securego/gosec)

## v1.9.3
- Update Go from 1.25.7 to 1.26
- Use go-version-file in CI workflow instead of hardcoded version

## v1.9.2

- Update Go from 1.25.5 to 1.25.7
- Update direct dependencies: bborbe/errors, getsentry/sentry-go, google/osv-scanner, onsi/ginkgo, onsi/gomega
- Update numerous indirect dependencies and toolchain packages
- Add new .gitignore entries for .update-logs/ and .mcp-* directories

## v1.9.1
- update go and deps

## v1.9.0

- update go and deps

## v1.8.3
- Update dependencies (sentry-go v0.36.2→v0.40.0, osv-scanner v2.2.4→v2.3.0, goimports-reviser v3.10.0→v3.11.0)
- Update indirect dependencies to latest versions

## v1.8.2
- Update Go version from 1.25.2 to 1.25.4 (fixes crypto/x509 performance vulnerability GO-2025-4007)
- Update GitHub Actions CI workflow to use Go 1.25.4
- Update dependencies to latest versions

## v1.8.1
- Add nil validation in FuncRunnerFunc.Run to prevent panics
- Improve receiver name clarity in FuncRunnerFunc (b → f)
- Fix unchecked errors in test files (use proper Gomega assertions)
- Update copyright year in run_background-runner.go (2023-2025)

## v1.8.0
- Add FuncRunner interface for executing functions with custom behavior
- Add FuncRunnerFunc adapter for function-to-interface pattern
- Refactor BackgroundRunner to use FuncRunner interface composition
- Add comprehensive test suite for FuncRunner (8 new tests)
- Update BackgroundRunner documentation to clarify interface embedding
- Update bborbe/errors dependency from v1.3.0 to v1.3.1
- Clean up unused dependencies in go.mod

## v1.7.8
- Update Go version from 1.24.5 to 1.25.2
- Add golangci-lint configuration (.golangci.yml)
- Add security scanning tools (Trivy, gosec, osv-scanner) to Makefile
- Update GitHub Actions workflow with Trivy installation
- Update development dependencies (golangci-lint, osv-scanner, google/addlicense)
- Improve Makefile with new security and linting targets

## v1.7.7

- Code formatting improvements for better readability using golines
- Add golines tool dependency for automated line length management
- Update dependencies and go.mod with latest versions
- Update test files with improved formatting
- Enhance Makefile for better build process

## v1.7.6

- Add comprehensive Go documentation following best practices to all public APIs
- Create package documentation (doc.go) with usage examples 
- Update README with detailed library documentation and examples
- Improve function comments for better godoc rendering
- Update generated mocks (HasCaptureException interface)

## v1.7.5

- go mod update
- update mocks

## v1.7.4

- add tests
- go mod update

## v1.7.3

- add tests

## v1.7.2

- refactor
- add tests
- go mod update

## v1.7.1

- MultiTrigger.Add returns Trigger instead Fire

## v1.7.0

- add ContextWithSig
- go mod update

## v1.6.0

- remove vendor
- go mod update

## v1.5.7

- go mod update

## v1.5.6

- go mod update

## v1.5.5

- go mod update

## v1.5.4

- go mod update

## v1.5.3

- go mod update
- replace pkg/errors

## v1.5.2

- go mod update

## v1.5.1

- return Func

## v1.5.0

- add backoff factor 

## v1.4.0

- add background runner

## v1.3.1

- use github.com/bborbe/errors for better error list display

## v1.3.0

- retry check if err is retryable
- update deps and add vulncheck

## v1.2.0

- use errors join

## v1.1.0

- use ginkgo v2
- improve use of counterfeiter

## v1.0.0

- Initial Version
