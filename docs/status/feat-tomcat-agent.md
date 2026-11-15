| Owner | Update Time | State | Branch | Cov% |
| :--- | :--- | :--- | :--- | :--- |
| Tomcat Agent | 2026-11-15 16:59 +0800 | ACTIVE | feat/tomcat-agent | - |

### DONE

- Sync upstream `main` at `a9391290453268edf2d5bf249bc0f405b544859b` into fork `main`, then merge it into `feat/tomcat-agent`. Preserve Tomcat discovery, ACP effort, cleanup behavior and the sidebar notification fix alongside upstream changes.
- Resolve the four text conflicts and move the fork's colliding migration `607` to `660`. Align both migration directions with current supported upstream families, preserve historical `584`/`607` ledger entries, and update the existing migration regressions without executing them.

- Discover Tomcat's existing `supportedReasoningLevels` and `defaultModelId` through `serve models`, preserving model IDs, credential filtering and command identity. Register only Tomcat's dynamic thinking capability; do not change other providers or invent tiers.
- Apply the saved model before session-local effort and require confirmation before sending a prompt. Empty effort clears the override with `default`; unsupported, rejected or unconfirmed non-empty effort fails without prompting or silently creating a replacement session.
- Extend existing fake-process, daemon-selection, real ACP and browser coverage for new/resumed sessions, saved High/Low/Default and failure handling. The final isolated browser journey completed three tasks in one session with captured main-request effort `high -> low -> high`.

- Extend the existing Tomcat integration fixture to verify that all four custom arguments reach the real ACP/shared-service path before the first prompt. The fixture creates, starts and completes the same saved plan, checks the recorded recommended-answer source, and preserves the existing opt-in and disposable-HOME boundaries.
- Cover host cancellation while waiting for a manual answer through a same-project Native observer using the actual shared-service handshake. Require the pending question before cancellation, its withdrawal afterwards, process cleanup, the original session identity and a still-running private service.
- Add a process-free regression using the actual `session/load`, `-32603`, `session_config_failed` error contract so startup configuration failures do not discard an existing session as a rejected resume.
- Add `tomcat_config.md` as the maintained configuration and handoff guide: genuine Mika, planner and coder roles, custom arguments, original-plan IDs and paths, explicit human approval, attachment snapshots, progress queries, VS Code manual answers, upgrade behavior and scoped verification commands.
- Fix native Tomcat argument-parse failures being overwritten as `cleanup_unconfirmed`: only a built-in runtime exiting 2 with no stdout, no scan error and no shutdown timeout keeps the original failed/aborted/timeout result. Report the actual executable and `acp --help` check; retain the existing bounded stderr, session reference and cleanup timing. Custom commands and every other uncertain shutdown stay conservative.
- Add a failing-then-passing fake-process regression for native parse failure, custom-profile exit 2, output followed by exit 2 and silent exit 1. Run all existing Tomcat fixtures as built-in runtimes without changing their expected cancellation, timeout, terminal or process-tree behavior.
- Add the single-entry-per-backend guidance to the Tomcat section of `CLI_AND_DAEMON.md`, linking desktop profiles and existing status/stop commands. No automatic duplicate-daemon prevention or recovery mechanism is added.
- Retain the earlier model discovery, integration fixtures and disposable-HOME protections. This iteration changes only `server/pkg/agent/{tomcat.go,tomcat_models.go,thinking.go}` in production plus five related test paths. No mode parser, database field, settings form, approval service, polling mechanism or other-provider behavior is changed.

### INTERFACE

Tomcat discovery consumes existing catalog fields without changing Multica's public schema. Task setup now confirms ACP `session/set_config_option` for `effort` after model selection; Default inherits Tomcat configuration rather than disabling reasoning. The paired Tomcat CLI and running shared service must support the option. Settings affect the next new/resumed task, not a running task.

No new Multica production interface fields. Native argument rejection now retains the original execution status and identifies the executable instead of claiming uncertain cleanup; custom profiles do not receive that exception. Custom arguments, resume identity, cancellation and cleanup contracts otherwise stay unchanged. The existing guide documents Tomcat's `--mode`, `--plan-review`, `--question-policy` and `--plan-start` through the per-agent custom-argument field. Ordinary questions default to manual; recommended answers do not authorize implementation or tools. Manual answer cards belong in a same-HOME, same-project VS Code observer, not the Multica task page.

### VERIFICATION

| Scope | Result | Evidence and boundary |
| :--- | :--- | :--- |
| Upstream synchronization | Go packages, API/CLI consumer builds, conflicted TSX lint and static merge checks passed; no test suites run | `1794733133890-aumrcx`: agent/execenv/migrate build; `1794733258702-qmkwnh`: API and CLI build; `1794733133979-ub346g`: focused ESLint; `1794733339226-akgs5n`: unique migration prefixes, provider sets, retained fork files, gofmt and whitespace. Earlier functional results below predate this merge; SQL execution and UI acceptance were not rerun |
| Current reasoning integration | Focused guarded race and real cross-repository ACP checks passed during implementation | `1794673959317-ia8m5o` and the sibling Tomcat acceptance records; no fresh test execution during this commit operation |
| Current browser journey | Final r11 passed; three completed tasks in one session, actual effort high/low/high | 13 final Multica PNG/ARIA/console groups; related VS Code DevHost evidence is separate, not a full notification-chain claim |
| Commit-stage checks | User requested no tests; version/diff/whitespace/scope checks only | Earlier implementation results are reused, coverage is not measured; no repository-wide green claim |
| Native parse-failure regression | Failed before the fix, then all four cases passed | `1794185535271-a6wedj` red / `1794185709668-qdvnoy` green; `TestTomcatArgumentParseFailure` also asserts session pinning, flags, stderr/path and `taskfailure.Classify` process-failure routing |
| Agent package L1 | `bash scripts/test-go.sh --race --only agent` passed in 574.389s | `1794185854916-6izl5o`, exit 0; covers existing cancellation, 65-second grace/kill, late completion, timeout and resume cases under the default CLI guard |
| Format and whitespace | gofmt produced no filenames; `git diff --check` passed | `1794185883867-a3l3kb`, exit 0; corrects an earlier verification command's wrong working directory, not a product-code failure |
| Single-entry guide | Existing `#start`, status/stop/logs commands and persistent `--profile` flag checked against source | `cmd_daemon.go:46-74,1407-1411`, `main.go:47` and unchanged `tomcat_config.md:123`; no daemon stopped or configuration changed |
| Cross-repository / UI / paid models | Not rerun for this scoped exit-classification fix | No provider wire, daemon, service or UI changes; historical evidence remains in the reports below, not a fresh acceptance claim |

Historical and current local evidence remains in the sibling Tomcat checkout under `.agents/acceptance/multica-plan-collaboration/`, `.agents/acceptance/multica-tomcat-remediation/` and `.agents/acceptance/multica-reasoning/`. The user authorized committing all related adapter, regression and status changes locally, without running tests again. This plan's feature and adaptation bundle acceptance is complete; unrelated repository-wide failures retain their original results and are not a prerequisite for closing this plan. Coverage was not measured, so no numeric coverage is claimed. That earlier local-only reasoning delivery did not change dependencies, push, release, install, call a real model or restart a shared service. The later upstream synchronization includes upstream dependency updates and normal branch pushes; it does not install, migrate the running database or restart services.

### BLOCKED

| Item | Limitation | Boundary |
| :--- | :--- | :--- |
| Platform and release readiness | Windows/Linux/arm64 native acceptance, remote CI and release readiness are not established by these macOS checks | Do not claim whole-workspace, cross-platform or fresh paid-model acceptance |
| Existing environment limitations | Earlier unrelated CLI failures, the un-injected failed-stop branch and retained failed-fixture resources remain documented in the Tomcat evidence | Do not count them as new regressions or silently claim they were resolved |
| Runtime upgrade | Installing a package does not replace an already running Tomcat shared service; explicit executable overrides may still select an older build | No installation, configuration changes or service restart in this source-delivery operation; the original help plan still needs independent review after deployment of the Tomcat cache-key fix |
