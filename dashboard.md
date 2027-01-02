# Kairos Security Dashboard

_Updated 2027-01-02._

🌐 **[Live dashboard](https://kairos-io.github.io/security/)** — the published board with clickable links.

## 📋 This run

- **Scanned:** 17 repos
- **Findings:** 15 (0 critical / 5 high / 10 medium / 0 low / 0 unknown)
- **Informational (not counted):** 12
- **CVE-related PRs:** 1 (1 dependabot)
- **Remediation:** 1 open · 0 superseded · 0 merged · 0 need-human
- **Why:** 15 finding(s); 1 PR(s) open.

> Focus on the five high-severity vulnerabilities identified across the `html-minifier-terser`, `domutils`, and `golang.org/x/text` packages. These findings require immediate attention due to their high severity ratings.

## 🔥 Focus now

- [CVE-2026-162103](https://github.com/kairos-io/hadron/security/dependabot/144) — High severity vulnerability (CVE-2026-162103) in html-minifier-terser.
- [CVE-2026-162110](https://github.com/kairos-io/hadron/security/dependabot/141) — High severity vulnerability (CVE-2026-162110) in html-minifier-terser.
- [CVE-2026-145165](https://github.com/kairos-io/hadron/security/dependabot/135) — High severity vulnerability (CVE-2026-145165) in domutils.
- [CVE-2026-56852](https://github.com/kairos-io/hadron/security/dependabot/145) — High severity vulnerability (CVE-2026-56852) in golang.org/x/text.
- [CVE-2026-145164](https://github.com/kairos-io/hadron/security/dependabot/136) — High severity vulnerability (CVE-2026-145164) in domutils.

## 🌊 Waterfall fronts

_None._

## 📦 Per-repo findings

| Repo | Critical | High | Medium | Total | Status |
|---|---|---|---|---|---|
| [kairos-io/hadron](https://github.com/kairos-io/hadron) | 0 | 5 | 10 | 15 | ok |
| [kairos-io/cluster-api-provider-kairos](https://github.com/kairos-io/cluster-api-provider-kairos) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/entangle](https://github.com/kairos-io/entangle) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/entangle-proxy](https://github.com/kairos-io/entangle-proxy) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/go-nodepair](https://github.com/kairos-io/go-nodepair) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/go-ukify](https://github.com/kairos-io/go-ukify) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/kairos](https://github.com/kairos-io/kairos) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/kairos-lab](https://github.com/kairos-io/kairos-lab) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/kairos-operator](https://github.com/kairos-io/kairos-operator) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/netboot](https://github.com/kairos-io/netboot) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/provider-kubernetes](https://github.com/kairos-io/provider-kubernetes) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [kairos-io/tpm-helpers](https://github.com/kairos-io/tpm-helpers) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [mauromorales/xpasswd](https://github.com/mauromorales/xpasswd) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [mudler/edgevpn](https://github.com/mudler/edgevpn) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [mudler/entities](https://github.com/mudler/entities) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [mudler/go-pluggable](https://github.com/mudler/go-pluggable) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |
| [mudler/yip](https://github.com/mudler/yip) | 0 | 0 | 0 | 0 | clean (no crit/high/med) |

## Informational — not counted

These findings are separated from the counts above: CVEs we are already past, or components accepted as pinned risk.

| Package | Current | Fixed | Severity | CVE | Why |
|---|---|---|---|---|---|
| openssl-fips | 3.5.9 | 3.5.9 | high | [CVE-2026-95691](https://osv.dev/vulnerability/ALPINE-CVE-2026-95691) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.9 | high | [CVE-2026-88823](https://osv.dev/vulnerability/ALPINE-CVE-2026-88823) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.10 | high | [CVE-2026-124709](https://osv.dev/vulnerability/ALPINE-CVE-2026-124709) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.10 | medium | [CVE-2026-84785](https://osv.dev/vulnerability/ALPINE-CVE-2026-84785) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.10 | high | [CVE-2026-107493](https://osv.dev/vulnerability/ALPINE-CVE-2026-107493) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.9 | high | [CVE-2026-95692](https://osv.dev/vulnerability/ALPINE-CVE-2026-95692) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.9 | medium | [CVE-2026-88822](https://osv.dev/vulnerability/ALPINE-CVE-2026-88822) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.10 | high | [CVE-2026-107494](https://osv.dev/vulnerability/ALPINE-CVE-2026-107494) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.10 | medium | [CVE-2026-120666](https://osv.dev/vulnerability/ALPINE-CVE-2026-120666) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.9 | high | [CVE-2026-107496](https://osv.dev/vulnerability/ALPINE-CVE-2026-107496) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.10 | high | [CVE-2026-121482](https://osv.dev/vulnerability/ALPINE-CVE-2026-121482) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |
| openssl-fips | 3.5.9 | 3.5.10 | high | [CVE-2026-84786](https://osv.dev/vulnerability/ALPINE-CVE-2026-84786) | accepted-component: FIPS 140-3 validated module, pinned at 3.1.2; cannot bump without revalidation |

## 📋 Open PRs

**[kairos-io/hadron](https://github.com/kairos-io/hadron)**

- [#1047 chore(deps): bump golang.org/x/text from 0.37.0 to 0.39.0 in /tests](https://github.com/kairos-io/hadron/pull/1047) — dependabot — tracked

## 🤖 Bot PR ledger

| Repo | Bump | Kind | Source | State | PR |
|---|---|---|---|---|---|
| [kairos-io/hadron](https://github.com/kairos-io/hadron) | golang.org/x/text@0.39.0 | direct | dependabot | open | [#1047](https://github.com/kairos-io/hadron/pull/1047) |

## 🔎 Bot-PR reviews

**[kairos-io/cluster-api-provider-kairos](https://github.com/kairos-io/cluster-api-provider-kairos)**

- [#283](https://github.com/kairos-io/cluster-api-provider-kairos/pull/283) — ✅ **good** — This is a routine dependency update to a newer minor version of a widely used action. The changelog indicates feature enhancements and version bumps, with no apparent security risks or breaking changes. Therefore, it is safe to auto-approve.
  ↳ This PR updates the `codecov/codecov-action` dependency from version `v7.1.1` to `v7.2.0`. The update includes a feature to report the action name and version to the CLI and bumps the Codecov Wrapper to version `0.4.0`.
    - codecov/codecov-action v7.1.1..v7.2.0 (PR body): compare v7.1.1...v7.2.0 ✓ 2575 bytes
    - context: 5522 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#286](https://github.com/kairos-io/cluster-api-provider-kairos/pull/286) — ✅ **good** — The PR updates a dependency to a patch version of a widely used action. The release notes indicate this version fixes regressions and improves robustness in release handling, which is a positive change. The PR also includes updated documentation and test files, suggesting a thorough review of the changes.
  ↳ The PR updates the `softprops/action-gh-release` dependency to version v3.1.1. This patch addresses several regressions in v3.1.0, including improved handling of renamed files, ambiguous asset names, and updated documentation for boolean inputs and glob patterns.
    - softprops/action-gh-release v3.1.0..v3.1.1 (PR body): compare v3.1.0...v3.1.1 ✓ 40000 bytes
    - context: 45574 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#290](https://github.com/kairos-io/cluster-api-provider-kairos/pull/290) — ✅ **good** — This is a standard dependency update to a minor version of a well-known library. The upstream changes are feature and bug fixes, ensuring compatibility with newer Go versions and Gomega requirements. There are no indications of new security vulnerabilities introduced by this version bump.
  ↳ This PR updates the dependency `github.com/onsi/ginkgo/v2` from v2.40.4 to v2.41.1. The update includes fixes for ignoring empty `--focus` and `--skip` values, improved race reporting, and compatibility with Go 1.26 releases, which also requires an update to Gomega v1.47.7.
    - github.com/onsi/ginkgo/v2 2.40.4→2.41.1: compare v2.40.4...v2.41.1 ✓ 40000 bytes
    - github.com/google/pprof 0.0.0-20261213200306-ca7c90aa472b→0.0.0-20261226191747-6a9d7e0fa8d5: compare ca7c90aa472b...6a9d7e0fa8d5 ✓ 8908 bytes
    - onsi/ginkgo v2.41.0..v2.41.1 (PR body): compare v2.41.0...v2.41.1 ✓ 7323 bytes
    - context: 69267 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#291](https://github.com/kairos-io/cluster-api-provider-kairos/pull/291) — ✅ **good** — The change is a dependency update to a trusted Kubernetes project. The code changes within the dependency appear to be a positive refactor, improving error handling robustness and adding necessary test coverage. This is safe to auto-approve.
  ↳ This PR updates the `k8s.io/utils` dependency to a newer digest (`df350c7`). The upstream change refactors the error handling logic in `io/read.go` to use `errors.AsType` and adds a comprehensive test suite for `IsInconsistentReadError`.
    - k8s.io/utils 0.0.0-20261209134722-0fdc4ec4e9cd→0.0.0-20261228143213-df350c747765: compare 0fdc4ec4e9cd...df350c747765 ✓ 1602 bytes
    - context: 4681 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
**[kairos-io/entangle](https://github.com/kairos-io/entangle)**

- [#13](https://github.com/kairos-io/entangle/pull/13) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - github.com/emicklei/go-restful 2.9.5+incompatible→2.16.0+incompatible: compare v2.9.5+incompatible...v2.16.0+incompatible failed/empty (no upstream diff)
    - golang.org/x/crypto 0.52.0→0.53.0: compare v0.52.0...v0.53.0 ✓ 40000 bytes
    - golang.org/x/net 0.55.0→0.56.0: compare v0.55.0...v0.56.0 ✓ 40000 bytes
    - context: 97666 bytes
**[kairos-io/entangle-proxy](https://github.com/kairos-io/entangle-proxy)**

- [#6](https://github.com/kairos-io/entangle-proxy/pull/6) — ✅ **good** — The change is a standard dependency update to a core Kubernetes controller library (`controller-runtime`) to a newer, stable version. The changelog indicates that this version includes several bug fixes and improvements, suggesting it is a safe and necessary maintenance update. Since the PR only contains the dependency bump and no new code, it is safe to auto-approve.
  ↳ This PR updates the dependency `sigs.k8s.io/controller-runtime` from version v0.12.1 to v0.25.3. This version bump includes several bug fixes and improvements, such as fixes for signalProcess redeclaration on Windows and updates to underlying Kubernetes API dependencies.
    - k8s.io/api 0.24.0→0.37.0: compare v0.24.0...v0.37.0 ✓ 40000 bytes
    - context: 133803 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#14](https://github.com/kairos-io/entangle-proxy/pull/14) — ✅ **good** — This pull request primarily updates several dependencies to newer versions, including core packages like `golang.org/x` and `google.golang.org/protobuf`. Updating dependencies is a crucial security practice to ensure that known vulnerabilities are patched. The changes appear to be dependency hygiene improvements and do not introduce any obvious security risks.
- [#18](https://github.com/kairos-io/entangle-proxy/pull/18) — ✅ **good** — The PR updates a major dependency to version 7, which is a significant upgrade. The release notes indicate that this version includes important security fixes, specifically preventing workflow command injection in metadata logs. Given that this is an automated dependency update and the upstream changes include positive security enhancements, it is safe to auto-approve.
  ↳ This PR updates the `docker/build-push-action` dependency from version v2 to v7. This major upgrade includes security improvements, such as preventing workflow command injection in metadata logs, and updates to several sub-dependencies.
    - docker/build-push-action v7.3.0..v7.4.0 (PR body): compare v7.3.0...v7.4.0 ✓ 40000 bytes
    - context: 86573 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#20](https://github.com/kairos-io/entangle-proxy/pull/20) — ✅ **good** — The PR is a routine dependency update for core Kubernetes libraries, which is a standard maintenance task. The changes are safe as they involve upgrading to a newer, presumably stable, version of the dependencies. The accompanying CI/CD configuration updates are also benign.
  ↳ This PR updates three core Kubernetes dependencies—k8s.io/api, k8s.io/apimachinery, and k8s.io/client-go—from version v0.24.0 to v0.38.0. It also includes updates to several GitHub Actions and Go toolchain versions in the CI configuration.
    - github.com/go-logr/logr 1.4.3→1.4.4: compare v1.4.3...v1.4.4 ✓ 40000 bytes
    - context: 120988 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#23](https://github.com/kairos-io/entangle-proxy/pull/23) — ⚠️ **needs_human_verification** — The PR introduces a major version bump for `actions/checkout` (v2 to v7). The upstream changelog explicitly mentions breaking changes, specifically blocking checkout for fork PR targets and workflow runs in v7.0.0. Since this is a major version upgrade and introduces potential breaking changes to existing workflows, it requires human verification before auto-approval.
  ↳ This PR updates the `actions/checkout` dependency from v2 to v7. This major version upgrade includes breaking changes, such as blocking checkout for fork PR targets and workflow runs, which may require manual review to ensure CI/CD pipelines remain functional.
    - actions/checkout v7.0.0..v7.0.1 (PR body): compare v7.0.0...v7.0.1 ✓ 40000 bytes
    - context: 62796 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#25](https://github.com/kairos-io/entangle-proxy/pull/25) — ✅ **good** — This is a routine dependency update to a minor version of a well-known library. The release notes indicate that this update includes beneficial fixes and improvements, such as preventing stack overflows and handling recursive values, which are positive for the project's stability. The change is safe and necessary.
  ↳ The PR updates the `go-logr/logr` dependency from version v1.4.3 to v1.4.4. This update includes important fixes for stack overflow prevention and improved handling of recursive values, as well as a bump to Go 1.26.
    - github.com/go-logr/logr 1.4.3→1.4.4: compare v1.4.3...v1.4.4 ✓ 40000 bytes
    - context: 44312 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#26](https://github.com/kairos-io/entangle-proxy/pull/26) — ✅ **good** — The PR updates a dependency to a newer version (`v2.41.2`). The release notes primarily detail stability fixes and reporting enhancements, not security vulnerabilities. Since the changes are non-breaking and address known issues, it is safe to auto-approve.
  ↳ The PR updates the `github.com/onsi/ginkgo/v2` dependency from `v2.32.0` to `v2.41.2`. This update includes several stability fixes and reporting improvements, such as handling large numbers and enhancing the behavior of `ginkgo watch`. No security vulnerabilities are mentioned in the changelog.
    - github.com/go-logr/logr 1.4.3→1.4.4: compare v1.4.3...v1.4.4 ✓ 40000 bytes
    - context: 104431 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#27](https://github.com/kairos-io/entangle-proxy/pull/27) — ✅ **good** — This is a standard minor version update for the Go language compiler within the Docker build process. There are no immediate security concerns or obvious breaking changes indicated in the context that would warrant a manual review.
  ↳ The PR updates the base image for the Go build environment in the Dockerfile from version 1.26 to 1.27.
    - no upstream comparisons available (no go.mod bumps or compare links in the PR body)
    - context: 1693 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#29](https://github.com/kairos-io/entangle-proxy/pull/29) — ✅ **good** — The changes are standard dependency bumps. The upstream changes in both packages appear to be bug fixes and robustness improvements, specifically addressing panic conditions and ensuring compliance with RFC 8555. There are no obvious security regressions or introduction of new vulnerabilities.
  ↳ This PR updates the dependency `github.com/onsi/gomega` to v1.47.8 and `golang.org/x/crypto` to v0.61.0. The `gomega` update includes several fixes for panic conditions and improved error handling, while the `x/crypto` update addresses RFC 8555 compliance and enhances concurrency/error reporting in the ACME implementation.
    - github.com/onsi/gomega 1.40.0→1.47.8: compare v1.40.0...v1.47.8 failed/empty (no upstream diff)
    - golang.org/x/crypto 0.52.0→0.61.0: compare v0.52.0...v0.61.0 ✓ 40000 bytes
    - context: 82440 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#38](https://github.com/kairos-io/entangle-proxy/pull/38) — ✅ **good** — The PR addresses a critical security vulnerability (CVSS 9.1) in a core dependency. Updating to v2.16.0 resolves the authorization bypass issue, making this change safe and necessary.
  ↳ This PR updates the `go-restful` dependency from v2.9.5 to v2.16.0 to resolve a critical authorization bypass vulnerability (CVE-2022-1996 / GHSA-r48q-9g5r-8q2h). The update includes necessary changes to CORS handling and parameter processing.
    - github.com/emicklei/go-restful 2.9.5+incompatible→2.16.0+incompatible: compare v2.9.5+incompatible...v2.16.0+incompatible failed/empty (no upstream diff)
    - emicklei/go-restful v2.15.0..v2.16.0 (PR body): compare v2.15.0...v2.16.0 ✓ 11009 bytes
    - emicklei/go-restful v2.14.3..v2.15.0 (PR body): compare v2.14.3...v2.15.0 ✓ 40000 bytes
    - emicklei/go-restful v2.14.2..v2.14.3 (PR body): compare v2.14.2...v2.14.3 ✓ 23844 bytes
    - context: 85250 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#39](https://github.com/kairos-io/entangle-proxy/pull/39) — ✅ **good** — The PR addresses a known security vulnerability (CVE-2026-56852) in `golang.org/x/text` by updating it to a patched version. Furthermore, the PR includes related security improvements in the `pkcs12` package, such as enforcing iteration limits and checking key sizes, which are positive security enhancements. Therefore, this change is safe to auto-approve.
  ↳ This PR updates the `golang.org/x/text` dependency to a version that patches a high-severity vulnerability (CVE-2026-56852) related to infinite loops on invalid UTF-8 input. Additionally, it includes security hardening in the `pkcs12` package by adding iteration count limits and key size checks to prevent CPU exhaustion attacks.
    - golang.org/x/crypto 0.52.0→0.53.0: compare v0.52.0...v0.53.0 ✓ 40000 bytes
    - golang.org/x/mod 0.35.0→0.37.0: compare v0.35.0...v0.37.0 ✓ 32000 bytes
    - context: 82689 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
**[kairos-io/go-nodepair](https://github.com/kairos-io/go-nodepair)**

- [#65](https://github.com/kairos-io/go-nodepair/pull/65) — ✅ **good** — The PR is a dependency update for a core library (`go-log`) to a newer version (v2.9.2). The changes are maintenance and feature improvements, specifically adding support for `slog.Group` and updating underlying dependencies. The PR includes new tests to validate the `slog` integration, suggesting the changes are safe and beneficial.
  ↳ This PR updates the `go-log` dependency to v2.9.2, which introduces support for `slog.Group` and updates internal dependencies like `go.uber.org/zap` and `go-isatty`. The changes focus on improving `slog` integration and maintaining compatibility with modern Go logging standards.
    - ipfs/go-log v2.9.1..v2.9.2 (PR body): compare v2.9.1...v2.9.2 ✓ 12110 bytes
    - ipfs/go-log v2.9.0..v2.9.1 (PR body): compare v2.9.0...v2.9.1 ✓ 2149 bytes
    - ipfs/go-log v2.8.2..v2.9.0 (PR body): compare v2.8.2...v2.9.0 ✓ 40000 bytes
    - context: 70902 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#66](https://github.com/kairos-io/go-nodepair/pull/66) — ✅ **good** — The PR is a routine dependency update for a widely used action (`actions/setup-go`) to version v7. The changes involve standard version bumps for its sub-dependencies and necessary adjustments to workflow files to support the new action version and runner configurations. This appears to be a safe, routine maintenance update.
  ↳ This PR updates the `actions/setup-go` action to v7, which includes several dependency bumps for related packages like `actions/cache` and `undici`. It also modifies several workflow files to align with the new action version and updated runner configurations.
    - actions/setup-go v7.0.0..v7.1.0 (PR body): compare v7.0.0...v7.1.0 ✓ 40000 bytes
    - actions/setup-go v6.5.0..v7.0.0 (PR body): compare v6.5.0...v7.0.0 ✓ 40000 bytes
    - context: 87541 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#69](https://github.com/kairos-io/go-nodepair/pull/69) — ✅ **good** — This is a minor version bump for a security scanning action. The release notes indicate that this version includes several important bug fixes and stability improvements, such as resolving startup crashes, improving input handling for various ecosystems, and fixing parsing issues for lockfiles and malformed inputs. These changes enhance the reliability and robustness of the security scanning process without introducing new security risks.
  ↳ The PR updates the `google/osv-scanner-action` dependency from v2.8.0 to v2.8.1. This update includes several important bug fixes and stability improvements, such as resolving startup crashes on Apple M5 Macs, improving input matching for custom JSON files, and fixing parsing issues related to lockfiles and malformed inputs.
    - google/osv-scanner-action v2.8.0..v2.8.1 (PR body): compare v2.8.0...v2.8.1 ✓ 5405 bytes
    - google/osv-scanner v2.8.0..v2.8.1 (PR body): compare v2.8.0...v2.8.1 ✓ 40000 bytes
    - google/osv-scanner-action v2.7.1..v2.8.0 (PR body): compare v2.7.1...v2.8.0 ✓ 6448 bytes
    - context: 62726 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#75](https://github.com/kairos-io/go-nodepair/pull/75) — ✅ **good** — The PR updates a dependency to a newer, stable version (v1.47.7) of `github.com/onsi/gomega`. The changelog indicates this version includes several bug fixes and improvements, such as better Go version support and various internal fixes. No security vulnerabilities are indicated in the context.
  ↳ This PR updates the dependency `github.com/onsi/gomega` from v1.42.1 to v1.47.7, incorporating several bug fixes and feature improvements detailed in the release notes. Additionally, the PR includes updates to repository configuration files, such as CI/CD workflows, dependency management scripts, and the `CHANGELOG.md`.
    - github.com/onsi/gomega 1.42.1→1.47.7: compare v1.42.1...v1.47.7 ✓ 40000 bytes
    - context: 76915 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#81](https://github.com/kairos-io/go-nodepair/pull/81) — ✅ **good** — The change involves updating a core dependency to a newer version of a testing framework. The release notes for v2.41.2 indicate that the updates are primarily fixes and performance enhancements, which are beneficial for the project. The other changes are internal configuration updates (a new skill file and a deleted Dependabot config), which do not introduce security risks. Therefore, this change is safe to auto-approve.
  ↳ This PR updates the dependency `github.com/onsi/ginkgo/v2` from version v2.32.2 to v2.41.2, incorporating several fixes and performance improvements detailed in the new release notes. Additionally, it introduces a new internal skill definition file and removes the Dependabot configuration file.
    - github.com/onsi/ginkgo/v2 2.32.2→2.41.2: compare v2.32.2...v2.41.2 ✓ 40000 bytes
    - context: 105066 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#87](https://github.com/kairos-io/go-nodepair/pull/87) — ✅ **good** — The change addresses a known security vulnerability (CVSS 5.3) that could lead to a denial-of-service attack. This is a necessary security update and is safe to auto-approve.
  ↳ This PR updates `github.com/quic-go/webtransport-go` to v0.11.1, which includes a critical security fix for a memory exhaustion DoS vulnerability (CVE-2026-57497). The fix prevents excessive memory allocation by draining unknown capsules instead of buffering them.
    - github.com/quic-go/quic-go 0.59.1→0.60.0: compare v0.59.1...v0.60.0 ✓ 40000 bytes
    - github.com/quic-go/webtransport-go 0.10.0→0.11.1: compare v0.10.0...v0.11.1 ✓ 40000 bytes
    - context: 96052 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#88](https://github.com/kairos-io/go-nodepair/pull/88) — ✅ **good** — The PR bumps the dependency to a patch release (0.11.1) which contains several bug fixes and protocol updates. The release notes indicate stability improvements and fixes for race conditions, posing no immediate security risks.
  ↳ Bumps github.com/quic-go/webtransport-go from 0.10.0 to 0.11.1, incorporating fixes for stream close race conditions and protocol updates for draft-15 compatibility.
    - github.com/quic-go/quic-go 0.59.1→0.60.0: compare v0.59.1...v0.60.0 ✓ 40000 bytes
    - github.com/quic-go/webtransport-go 0.10.0→0.11.1: compare v0.10.0...v0.11.1 ✓ 40000 bytes
    - context: 115822 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#91](https://github.com/kairos-io/go-nodepair/pull/91) — ✅ **good** — The pull request is a dependency update for an external module, and the changes appear to be maintenance and feature additions from the upstream project. The PR correctly handles the necessary build and configuration updates required for the new version, including updating Go and Echo versions. There are no obvious security regressions or critical changes that would warrant a manual review beyond standard dependency management checks.
  ↳ This PR updates the `github.com/mudler/edgevpn` dependency from v0.35.5 to v0.37.8. The upstream changes include several dependency bumps (e.g., `golang.org/x/net`, `labstack/echo`), internal refactors, and the introduction of an embedded React UI package. The PR correctly updates the project's build configurations (Go version, Echo version) and necessary files to accommodate these changes.
    - github.com/mudler/edgevpn 0.35.5→0.37.8: compare v0.35.5...v0.37.8 ✓ 40000 bytes
    - github.com/dunglas/httpsfv 1.1.0→1.1.1: compare v1.1.0...v1.1.1 ✓ 5482 bytes
    - github.com/go-logr/logr 1.4.3→1.4.4: compare v1.4.3...v1.4.4 ✓ 40000 bytes
    - context: 123179 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#92](https://github.com/kairos-io/go-nodepair/pull/92) — ✅ **good** — The PR updates the dependency to a version that explicitly fixes a known security vulnerability (CVE-2026-128085) where attribute value length limits were bypassed by U+FFFD runes, leading to potential unbounded memory usage. The release notes confirm that the fix correctly counts U+FFFD characters toward the length limit, mitigating this risk.
  ↳ This PR updates the `go.opentelemetry.io/otel/trace` dependency to v1.47.0, which includes a critical fix for a memory exhaustion vulnerability (CVE-2026-128085) by correctly counting U+FFFD runes toward attribute value length limits.
    - github.com/go-logr/logr 1.4.3→1.4.4: compare v1.4.3...v1.4.4 ✓ 40000 bytes
    - context: 94735 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#95](https://github.com/kairos-io/go-nodepair/pull/95) — ✅ **good** — The PR updates a dependency to a newer, stable version (v1.5.0) of a well-known library. The changes documented in the changelog are purely functional improvements, feature additions, and bug fixes related to color space handling and precision. There are no apparent security vulnerabilities introduced by this update.
  ↳ This PR updates the `go-colorful` dependency to v1.5.0, which introduces new color spaces like `Okhsl` and `Okhsv`, improves blending functions by removing clamping, and fixes several issues related to CSS Color 4 matrices and color space conversions.
    - github.com/lucasb-eyer/go-colorful 1.4.1→1.5.0: compare v1.4.1...v1.5.0 ✓ 40000 bytes
    - context: 49783 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
**[kairos-io/go-ukify](https://github.com/kairos-io/go-ukify)**

- [#70](https://github.com/kairos-io/go-ukify/pull/70) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - github.com/onsi/gomega 1.43.1→1.44.0: compare v1.43.1...v1.44.0 ✓ 31883 bytes
    - context: 37768 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences   Allow printing terminal escape sequences
      --cache duration           Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value          Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value         Add a HTTP request header in key:value format
      --hostname string          The GitHub hostname for the request (default "github.com")
  -i, --include                  Include HTTP response status line and headers in the output
      --input file               The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                Query to select values from the response using jq syntax
  -X, --method string            The HTTP method for the request (default "GET")
      --paginate                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings          Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value      Add a string parameter in key=value format
      --silent                   Do not print the response body
      --slurp                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string          Format JSON output using a Go template; see "gh help formatting"
      --verbose                  Include full HTTP request and response in the output → retried next run
- [#79](https://github.com/kairos-io/go-ukify/pull/79) — ⚠️ **needs_human_verification** — review endpoint unreachable: Post "http://localhost:8080/v1/chat/completions": context deadline exceeded
    - github.com/onsi/ginkgo/v2 2.33.0→2.34.0: compare v2.33.0...v2.34.0 ✓ 40000 bytes
    - onsi/ginkgo v2.33.1..v2.34.0 (PR body): compare v2.33.1...v2.34.0 ✓ 40000 bytes
    - context: 84459 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences   Allow printing terminal escape sequences
      --cache duration           Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value          Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value         Add a HTTP request header in key:value format
      --hostname string          The GitHub hostname for the request (default "github.com")
  -i, --include                  Include HTTP response status line and headers in the output
      --input file               The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                Query to select values from the response using jq syntax
  -X, --method string            The HTTP method for the request (default "GET")
      --paginate                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings          Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value      Add a string parameter in key=value format
      --silent                   Do not print the response body
      --slurp                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string          Format JSON output using a Go template; see "gh help formatting"
      --verbose                  Include full HTTP request and response in the output → retried next run
- [#80](https://github.com/kairos-io/go-ukify/pull/80) — ✅ **good** — This is a minor version bump of a security tool. The changelog for v2.30.0 indicates bug fixes and new features, which is a positive change for security tooling. There are no indications of breaking changes or regressions. Therefore, it is safe to auto-approve.
  ↳ The PR updates the version of the `securego/gosec` action in the CI/CD workflows from v2.29.0 to v2.30.0. This update incorporates minor fixes and features from the new version of the security scanner.
    - securego/gosec v2.29.0..v2.30.0 (PR body): compare v2.29.0...v2.30.0 ✓ 40000 bytes
    - context: 54508 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
- [#81](https://github.com/kairos-io/go-ukify/pull/81) — ✅ **good** — The update to v2.0.3 is a major version bump that includes substantial security hardening, API changes, and toolchain updates. The changelog indicates that many previous high and medium severity security findings were addressed in the v2.0.0 release. The PR itself focuses on maintenance, toolchain bumps, and CI/CD improvements, making it a necessary and safe upgrade.
  ↳ This PR updates the dependency from v1.6.8 to v2.0.3, which is a major version release. It includes significant security hardening, API changes for post-quantum cryptography (ML-KEM/ML-DSA), and toolchain updates to Go 1.27.5. The changes also include improvements to metadata, CI/CD configuration, and security scanning workflows.
    - eclipse-keypont/crypto11 v2.0.2..v2.0.3 (PR body): compare v2.0.2...v2.0.3 ✓ 40000 bytes
    - context: 92046 bytes
    - comment not posted: list comments: gh api: the `--slurp` option is not supported with `--jq` or `--template`

Usage:  gh api <endpoint> [flags]

Flags:
      --allow-escape-sequences[=true|false]   Allow printing terminal escape sequences
      --cache duration                        Cache the response, e.g. "3600s", "60m", "1h"
  -F, --field key=value                       Add a typed parameter in key=value format (use "@<path>" or "@-" to read value from file or stdin)
  -H, --header key:value                      Add a HTTP request header in key:value format
      --hostname string                       The GitHub hostname for the request (default "github.com")
  -i, --include[=true|false]                  Include HTTP response status line and headers in the output
      --input file                            The file to use as body for the HTTP request (use "-" to read from standard input)
  -q, --jq string                             Query to select values from the response using jq syntax
  -X, --method string                         The HTTP method for the request (default "GET")
      --paginate[=true|false]                 Make additional HTTP requests to fetch all pages of results
  -p, --preview strings                       Opt into GitHub API previews (names should omit '-preview')
  -f, --raw-field key=value                   Add a string parameter in key=value format
      --silent[=true|false]                   Do not print the response body
      --slurp[=true|false]                    Use with "--paginate" to return an array of all pages of either JSON arrays or objects
  -t, --template string                       Format JSON output using a Go template; see "gh help formatting"
      --verbose[=true|false]                  Include full HTTP request and response in the output → retried next run
**[kairos-io/netboot](https://github.com/kairos-io/netboot)**

- [#46](https://github.com/kairos-io/netboot/pull/46) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - golang.org/x/crypto 0.53.0→0.57.0: compare v0.53.0...v0.57.0 ✓ 40000 bytes
    - golang.org/x/net 0.56.0→0.59.0: compare v0.56.0...v0.59.0 ✓ 40000 bytes
    - context: 83965 bytes
- [#47](https://github.com/kairos-io/netboot/pull/47) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - actions/setup-go v7.0.0..v7.0.0 (PR body): compare v7.0.0...v7.0.0 failed/empty (no upstream diff)
    - actions/setup-go v6..v7.0.0 (PR body): compare v6...v7.0.0 ✓ 40000 bytes
    - actions/setup-go v6.5.0..v7.0.0 (PR body): compare v6.5.0...v7.0.0 ✓ 40000 bytes
    - context: 83203 bytes
- [#48](https://github.com/kairos-io/netboot/pull/48) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - golang.org/x/crypto 0.53.0→0.57.0: compare v0.53.0...v0.57.0 ✓ 40000 bytes
    - golang.org/x/net 0.56.0→0.58.0: compare v0.56.0...v0.58.0 ✓ 40000 bytes
    - context: 83976 bytes
- [#49](https://github.com/kairos-io/netboot/pull/49) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - google/osv-scanner-action v2.5.0..v2.5.1 (PR body): compare v2.5.0...v2.5.1 ✓ 9140 bytes
    - google/osv-scanner-action v2.3.8..v2.5.0 (PR body): compare v2.3.8...v2.5.0 ✓ 12179 bytes
    - context: 25806 bytes
**[kairos-io/tpm-helpers](https://github.com/kairos-io/tpm-helpers)**

- [#12](https://github.com/kairos-io/tpm-helpers/pull/12) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - github.com/gorilla/websocket 1.5.0→1.5.3: compare v1.5.0...v1.5.3 ✓ 7569 bytes
    - gorilla/websocket v1.5.1..v1.5.3 (PR body): compare v1.5.1...v1.5.3 ✓ 40000 bytes
    - context: 62623 bytes
**[mauromorales/xpasswd](https://github.com/mauromorales/xpasswd)**

- [#64](https://github.com/mauromorales/xpasswd/pull/64) — ✅ **good** — This is a standard dependency version bump to a newer release. The changelog indicates a new feature addition, and the diffs show the necessary code changes to support this new functionality. There are no obvious security risks or breaking changes indicated in the provided context.
  ↳ The PR updates the dependency `github.com/onsi/gomega` from version `v1.42.1` to `v1.43.0`. This update introduces a new feature: a gomock adaptor extension that allows Gomega matchers to be used as gomock argument matchers.
    - github.com/onsi/gomega 1.42.1→1.43.0: compare v1.42.1...v1.43.0 ✓ 3786 bytes
    - context: 6711 bytes
- [#65](https://github.com/mauromorales/xpasswd/pull/65) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - golang/go go1.27rc3..go1.27.1 (PR body): compare go1.27rc3...go1.27.1 ✓ 40000 bytes
    - context: 41548 bytes
- [#66](https://github.com/mauromorales/xpasswd/pull/66) — ⚠️ **needs_human_verification** — tool-call arguments were not valid JSON
    - github.com/onsi/ginkgo/v2 2.32.1→2.32.2: compare v2.32.1...v2.32.2 ✓ 18518 bytes
    - context: 21369 bytes
**[mudler/edgevpn](https://github.com/mudler/edgevpn)**

- [#804](https://github.com/mudler/edgevpn/pull/804) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - c-robinson/iplib v2.0.4..v2.0.5 (PR body): compare v2.0.4...v2.0.5 ✓ 6378 bytes
    - c-robinson/iplib v2.0.3..v2.0.4 (PR body): compare v2.0.3...v2.0.4 ✓ 3273 bytes
    - c-robinson/iplib v2.0.2..v2.0.3 (PR body): compare v2.0.2...v2.0.3 ✓ 9999 bytes
    - c-robinson/iplib v2.0.1..v2.0.2 (PR body): compare v2.0.1...v2.0.2 ✓ 15662 bytes
    - c-robinson/iplib v2.0.0..v2.0.1 (PR body): compare v2.0.0...v2.0.1 ✓ 1844 bytes
    - context: 44506 bytes
- [#905](https://github.com/mudler/edgevpn/pull/905) — ✅ **good** — This is a routine dependency bump for a tool used in the CI/CD workflow. The changelog indicates that version 2.4.0 includes various maintenance updates and fixes, suggesting this is a safe and necessary update. There are no immediate security red flags indicated by the context.
  ↳ This pull request updates the version of the `dependabot/fetch-metadata` dependency from 2.3.0 to 2.4.0. This upgrade incorporates various fixes, updates to actions, and improvements to the dependency fetching mechanism.
    - dependabot/fetch-metadata v2..v2.4.0 (PR body): compare v2...v2.4.0 failed/empty (no upstream diff)
    - dependabot/fetch-metadata v2.3.0..v2.4.0 (PR body): compare v2.3.0...v2.4.0 ✓ 40000 bytes
    - context: 49729 bytes
- [#923](https://github.com/mudler/edgevpn/pull/923) — ⚠️ **needs_human_verification** — review endpoint unreachable: Post "http://localhost:8080/v1/chat/completions": context deadline exceeded
    - github.com/miekg/dns 1.1.66→1.1.68: compare v1.1.66...v1.1.68 ✓ 40000 bytes
    - miekg/dns v1.1.64..v1.1.68 (PR body): compare v1.1.64...v1.1.68 ✓ 40000 bytes
    - context: 86107 bytes
- [#927](https://github.com/mudler/edgevpn/pull/927) — ✅ **good** — This is a standard dependency upgrade to a newer major version, which is generally a positive security and maintenance practice. The changes include necessary updates to workflows to use the new action version and Node.js version, as well as internal code refactoring to align with the v5 API. No security regressions are apparent.
  ↳ This pull request bumps the `actions/checkout` dependency from version 4 to 5.0.0 and updates related configurations across workflows and source code. It also updates the Node.js version used in workflows to 24.x and refactors the URL helper logic for improved handling of GitHub Enterprise Cloud and other hostnames.
    - actions/checkout v4..v5.0.0 (PR body): compare v4...v5.0.0 ✓ 11870 bytes
    - actions/checkout v4..v4.3.0 (PR body): compare v4...v4.3.0 failed/empty (no upstream diff)
    - actions/checkout v4.2.1..v4.2.2 (PR body): compare v4.2.1...v4.2.2 ✓ 9872 bytes
    - actions/checkout v4.2.0..v4.2.1 (PR body): compare v4.2.0...v4.2.1 ✓ 3510 bytes
    - actions/checkout v4..v5 (PR body): compare v4...v5 ✓ 40000 bytes
    - context: 84131 bytes
- [#942](https://github.com/mudler/edgevpn/pull/942) — ✅ **good** — This is a routine dependency update to a newer minor version of a well-known testing library. The changes primarily involve version bumps and internal code refactoring, which are typical for dependency maintenance. Since this is a standard update and the changes appear to be focused on compatibility and minor fixes, it is safe to auto-approve.
  ↳ This PR bumps github.com/onsi/gomega to version 1.38.2 and updates several related dependencies, including golang.org/x/net, google.golang.org/protobuf, and gopkg.in/yaml.v3. It also includes internal refactoring in gstruct to improve handling of unexported fields and updates to internal error handling.
    - github.com/onsi/gomega 1.37.0→1.38.2: compare v1.37.0...v1.38.2 ✓ 34194 bytes
    - github.com/Masterminds/semver/v3 3.3.1→3.4.0: compare v3.3.1...v3.4.0 ✓ 40000 bytes
    - context: 89137 bytes
- [#943](https://github.com/mudler/edgevpn/pull/943) — ✅ **good** — This is a routine dependency update for a well-known action. The changes are confined to updating the version number, and the upstream changes detailed in the changelog appear to be standard maintenance and minor feature updates, posing no immediate security risk.
  ↳ This pull request updates the `codecov/codecov-action` dependency from version 5.5.0 to 5.5.1. This version bump incorporates several underlying dependency updates for related actions, such as `actions/checkout` and `github/codeql-action`.
    - codecov/codecov-action v5.5.0..v5.5.1 (PR body): compare v5.5.0...v5.5.1 ✓ 10680 bytes
    - context: 21031 bytes
- [#951](https://github.com/mudler/edgevpn/pull/951) — ✅ **good** — This is a standard dependency bump for a widely used GitHub Action. The changes primarily involve updating the version number and migrating usage patterns in workflows, which is typical for dependency maintenance. The noted breaking change regarding Node v24.x support is documented, making the update safe to proceed with for automated approval.
  ↳ This PR bumps the dependency `actions/download-artifact` from version 5 to 6. It updates the dependency version in the configuration, modifies usage in workflow files to use the new version, and updates internal code imports. The release notes indicate a breaking change related to Node v24.x support.
    - actions/download-artifact v5..v6.0.0 (PR body): compare v5...v6.0.0 ✓ 40000 bytes
    - actions/download-artifact v5..v6 (PR body): compare v5...v6 ✓ 40000 bytes
    - context: 88447 bytes
- [#961](https://github.com/mudler/edgevpn/pull/961) — ✅ **good** — The changes are a dependency bump to a newer minor version of a well-maintained library. The diffs show internal refactoring, modernization of logging, and the addition of new features (GossipSub v1.3 support and peer extensions). There are no apparent security regressions or breaking API changes that would warrant manual review.
  ↳ This PR bumps `go-libp2p-pubsub` to version 0.15.0, which includes internal refactoring for logging (migrating to `log/slog`), the addition of support for GossipSub protocol version 1.3, and the implementation of a new Peer Extensions mechanism for testing. These changes are primarily internal improvements and feature additions.
    - github.com/libp2p/go-libp2p-pubsub 0.14.2→0.15.0: compare v0.14.2...v0.15.0 ✓ 40000 bytes
    - libp2p/go-libp2p-pubsub v0.14.3..v0.15.0 (PR body): compare v0.14.3...v0.15.0 ✓ 40000 bytes
    - context: 116011 bytes
- [#1006](https://github.com/mudler/edgevpn/pull/1006) — ✅ **good** — The upgrade is to a newer minor version (4.15.1) which includes security enhancements, such as the new CSRF middleware features detailed in the release notes. There are no immediate red flags or known critical vulnerabilities associated with this specific version jump. Therefore, this change is safe to auto-approve.
  ↳ This pull request updates the dependency `github.com/labstack/echo/v4` from version 4.13.3 to 4.15.1. This upgrade incorporates several enhancements, including improved CSRF protection features and minor internal fixes related to time comparison logic.
    - github.com/labstack/echo/v4 4.13.3→4.15.1: compare v4.13.3...v4.15.1 ✓ 40000 bytes
    - github.com/mattn/go-colorable 0.1.13→0.1.14: compare v0.1.13...v0.1.14 ✓ 6350 bytes
    - golang.org/x/time 0.12.0→0.14.0: compare v0.12.0...v0.14.0 ✓ 606 bytes
    - context: 76092 bytes
- [#1056](https://github.com/mudler/edgevpn/pull/1056) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - github.com/libp2p/go-libp2p-pubsub 0.16.0→0.17.0: compare v0.16.0...v0.17.0 ✓ 40000 bytes
    - context: 45663 bytes
- [#1057](https://github.com/mudler/edgevpn/pull/1057) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - actions/setup-go v6.5.0..v7.0.0 (PR body): compare v6.5.0...v7.0.0 ✓ 40000 bytes
    - actions/setup-go v6..v7.0.0 (PR body): compare v6...v7.0.0 ✓ 40000 bytes
    - context: 84432 bytes
- [#1059](https://github.com/mudler/edgevpn/pull/1059) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - github.com/libp2p/go-libp2p 0.48.0→0.49.0: compare v0.48.0...v0.49.0 ✓ 40000 bytes
    - github.com/libp2p/go-libp2p-kad-dht 0.41.0→0.42.2: compare v0.41.0...v0.42.2 ✓ 40000 bytes
    - context: 111567 bytes
- [#1061](https://github.com/mudler/edgevpn/pull/1061) — ✅ **good** — The change is a routine dependency update involving a digest change for a known library. There are no apparent security risks or changes to the application logic, making it safe to auto-approve.
  ↳ This PR updates the dependency `github.com/mudler/go-libp2p-pubsub` by replacing its old digest (`205ded1`) with a newer one (`2a31b5e`). This is a routine maintenance update to pull in the latest version of the library.
    - no upstream comparisons available (no go.mod bumps or compare links in the PR body)
    - context: 2511 bytes
- [#1067](https://github.com/mudler/edgevpn/pull/1067) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - actions/setup-go v6..v7.0.0 (PR body): compare v6...v7.0.0 ✓ 40000 bytes
    - actions/setup-go v6..v6.5.0 (PR body): compare v6...v6.5.0 failed/empty (no upstream diff)
    - actions/setup-go v6..v6.4.0 (PR body): compare v6...v6.4.0 failed/empty (no upstream diff)
    - actions/setup-go v6..v6.3.0 (PR body): compare v6...v6.3.0 failed/empty (no upstream diff)
    - actions/setup-go v6..v7 (PR body): compare v6...v7 ✓ 40000 bytes
    - context: 89775 bytes
- [#1068](https://github.com/mudler/edgevpn/pull/1068) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - github.com/libp2p/go-libp2p-kad-dht 0.41.0→0.42.1: compare v0.41.0...v0.42.1 ✓ 40000 bytes
    - github.com/ipfs/boxo 0.39.0→0.41.0: compare v0.39.0...v0.41.0 ✓ 40000 bytes
    - context: 189140 bytes
- [#1069](https://github.com/mudler/edgevpn/pull/1069) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - nodejs/node v20.20.1..v20.20.2 (PR body): compare v20.20.1...v20.20.2 ✓ 40000 bytes
    - context: 65436 bytes
- [#1070](https://github.com/mudler/edgevpn/pull/1070) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - actions/setup-node v6.5.0..v7.0.0 (PR body): compare v6.5.0...v7.0.0 ✓ 40000 bytes
    - actions/setup-node v6..v7.0.0 (PR body): compare v6...v7.0.0 ✓ 40000 bytes
    - context: 95909 bytes
- [#1077](https://github.com/mudler/edgevpn/pull/1077) — ✅ **good** — The PR updates a dependency to a newer version that includes a bug fix, which is a positive change. The accompanying code modifications in `src/pure.js` and the new test file appear to improve the robustness of event handling and test for act warnings, making this a safe and beneficial update.
  ↳ This PR updates the `@testing-library/react` dependency to version `16.3.3`, which includes a bug fix for `act()` re-entrant behavior. It also introduces code modifications in `src/pure.js` to improve event wrapper handling and adds a new test file to verify the fix.
    - testing-library/react-testing-library v16.3.2..v16.3.3 (PR body): compare v16.3.2...v16.3.3 ✓ 4007 bytes
    - context: 7242 bytes
- [#1079](https://github.com/mudler/edgevpn/pull/1079) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - react/react v19.2.8..1d34f91dfde6bba84d08b683aaba164c7194dacb (PR body): compare v19.2.8...1d34f91dfde6bba84d08b683aaba164c7194dacb ✓ 40000 bytes
    - react/react v19.2.8..v19.3.0 (PR body): compare v19.2.8...v19.3.0 ✓ 40000 bytes
    - context: 87315 bytes
- [#1081](https://github.com/mudler/edgevpn/pull/1081) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - vitest-dev/vitest v4.1.10..v4.1.11 (PR body): compare v4.1.10...v4.1.11 ✓ 40000 bytes
    - context: 143656 bytes
**[mudler/entities](https://github.com/mudler/entities)**

- [#10](https://github.com/mudler/entities/pull/10) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - golang.org/x/text 0.3.2→0.3.8: compare v0.3.2...v0.3.8 ✓ 40000 bytes
    - context: 7549113 bytes
- [#11](https://github.com/mudler/entities/pull/11) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - golang.org/x/net 0.0.0-20191209160850-c0dbc17a3553→0.7.0: compare c0dbc17a3553...v0.7.0 ✓ 40000 bytes
    - context: 8673179 bytes
- [#12](https://github.com/mudler/entities/pull/12) — ⚠️ **needs_human_verification** — review endpoint returned HTTP 500
    - golang.org/x/sys 0.0.0-20200102141924-c96a22e43c9c→0.1.0: compare c96a22e43c9c...v0.1.0 ✓ 40000 bytes
    - context: 8083956 bytes

