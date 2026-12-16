# Neomax Rust development guide

This is the provider-neutral development contract for the native Rust
implementation of Neomax. Read it before changing source, tests, installers,
distribution files, or documentation. The repository must remain portable,
modular, privacy-safe, and behaviorally compatible with the Neomax contracts
described in `README.md`.

## Product boundaries

- Neomax coordinates Claude, Codex, OpenCode, Kimi, and Grok through one
  provider-neutral core. The universal launcher and the five provider-pinned
  launchers are separate public surfaces over the same domains. A pinned
  launcher selects the main orchestrator only; `--workers all` or an explicit
  provider subset controls the independent worker pool.
- `neomax-core` owns behavior. `neomax-cli`, `neomax-portal`,
  `neomax-usage-agent`, and `neomax-worktrees` are composition roots and must
  keep domain behavior in the core.
- Routing is task-aware. Plans may select different providers and locally
  supported models by task, repository stack or scheduler area, dependency
  state, project and session history, active subagents, and usage or quota
  evidence. Preserve those records so recovery, rotation, the portal, and
  later routing decisions can use them.
- Root interactive launches resolve a provider, account, model, and worker
  scope, build a typed provider-native command, inherit terminal input and
  output, and register live ownership in `OrchestratorStore`. They do not
  create a durable run merely to open the provider session. Guarded headless
  workers use the durable `RunStore`, worker coordinator, supervision,
  continuation, and failover services. Keep repository verification hermetic
  and never turn a unit test into an authenticated provider request.
- The current working directory is the default project. Do not add customer
  repositories, usernames, home-directory assumptions, private project seeds,
  account identities, or machine-specific paths to tracked files.
- Keep shared commands, state, environment variables, tools, and auxiliary
  binaries under the `neomax` namespace. `cmax` is reserved for the
  Claude-pinned launcher.

## Architecture and modularity

- Keep one responsibility owner for each domain and public compatibility
  symbol. Update `neomax_core::registry` whenever a public domain boundary is
  added or moved.
- Split production code and tests by stable responsibility and dependency
  boundary. Do not use an arbitrary line-count target, and do not rebuild a
  monolithic core or test suite.
- Keep binaries thin. Argument parsing, process wiring, rendering, and
  platform integration belong at the executable boundary; routing, state,
  persistence, provider behavior, and policy belong in their domain modules.
- `neomax-tui` provides terminal rendering and interaction over the shared
  portal projections and normal launcher. It must not own a separate routing
  policy or start providers while the user is browsing.
- Bare `neomax` opens the TUI. `neomax orchestrator` starts a direct root
  session. `neomax PROVIDER [ACCOUNT]` signs in only when needed, then follows
  the normal pinned launch policy. Preserve old aliases for compatibility.
- Preserve typed boundaries between provider adapters and shared behavior.
  Provider command construction, environment isolation, event parsing, model
  resolution, authentication detection, and usage collection must remain
  injectable where they touch the process or filesystem.
- Kimi 0.38 root sessions are interactive and use the installed `--agent-file`.
  Because Kimi's `-p` and `--prompt` flags are headless, an explicit initial
  task is first sent through a bounded headless bootstrap; Neomax then resumes
  the returned session with `-S ... --auto` for the user-facing root session.
  The final interactive process must not receive a positional task or prompt
  flag, and a resume launch cannot combine a new task with an existing session.
- Preserve state compatibility. Unknown future fields must survive round trips;
  malformed optional records should degrade to an isolated warning or empty
  view where the contract permits; mutations must be atomic and locked.
- Keep comments rare. A comment is warranted only for a security boundary,
  compatibility rule, external protocol detail, or non-obvious invariant.

## Routing and model invariants

- Dynamic selection must consider every connected provider, not assume Claude
  exists, and must work with any non-empty connected subset.
- Automatic account selection uses a 92 percent proactive threshold for a
  reported five-hour window and excludes quota profiles at or above the 99
  percent wall. Weekly windows use the 99 percent wall. Exclude
  unauthenticated, paused, and cooled profiles, and prefer another account
  from the same provider before crossing providers when the worker scope
  permits.
- A quota event on a live task must preserve the task, run, branch, worktree,
  and session metadata so continuation can be handed to an eligible account.
  Do not silently restart work from scratch or dispatch known-exhausted
  profiles.
- Keep rotation provider-neutral at the command boundary. The provider owns
  whether its safe operation swaps credentials in place or starts a same-
  provider handoff. Continue with another same-provider account first; only a
  quota event or maintenance tick may fall back to another provider inside the
  worker scope. Do not create one global behavior that assumes every CLI has
  the same session model.
- Preserve the strict defaults: Claude `claude-opus-5-5[1m]`, Codex
  `gpt-6-astra`, OpenCode `opencode/big-pickle`, Kimi `kimi-code/k3`,
  and Grok `grok-4.6`.
- Every provider accepts explicit locally supported model IDs. OpenCode IDs
  must remain qualified as `provider/model`. Claude Opus 5.5 is the default;
  explicit model overrides remain authoritative.
  Never add silent model fallback. Record the effective model on every run,
  usage row, portal row, and scheduler part where that record exists.
- Codex uses standard service by default. Fast mode requires an explicit user
  choice. Preserve that choice through worker preparation and recovery without
  changing the provider's saved configuration.
- A scheduler part owns its engine, model, dependencies, and affected areas.
  Validate scope, reject dependency cycles, acquire all required area locks
  atomically, and release locks only for the owning run.

## Agent tools and concurrency

- Every orchestrator and worker receives the canonical agent-tool manifest and
  the `NEOMAX_BIN`, `NEOMAX_TOOL_MANIFEST`, `NEOMAX_TOOL_INSTRUCTION`,
  `NEOMAX_TOOL_DEPTH`, and `NEOMAX_TOOL_MAX_DEPTH` environment values.
- Keep tool command ownership in `neomax_core::agent_tools`. Any new command
  requires a canonical manifest entry, command class, policy decision,
  executable-resolution behavior, and hermetic coverage.
- Worker policy must not grant destructive or external authority by accident.
  Recursion limits, manifest completeness, absolute executable paths, and
  environment isolation are fail-closed checks.
- The shared concurrency setting is `~/.config/neomax/config.toml` under
  `[concurrency]`. `NEOMAX_MAX_SUBAGENTS` is the one-run override and must be
  exported to child agents. Queue reservations, task caps, account lanes,
  and live session caps must use the same effective settings.

## Privacy and security

- Never commit credentials, API keys, OAuth payloads, cookies, provider
  profile state, session databases, private logs, local project definitions,
  user names, machine paths, or proprietary source.
- Keep developer-specific privacy patterns only in the ignored
  `.neomax-privacy.local` file. Never commit that file or copy its values into
  product code, tests, scripts, or documentation.
- Never copy credentials between accounts outside the explicit, permission-
  preserving rotation transaction. Keep backups private and preserve file
  permissions.
- Tests must use temporary directories, sanitized fixtures, injected command
  runners, and fake provider executables. They must not read a real login or
  make an authenticated model request.
- The portal binds to loopback by default. Read endpoints remain separate from
  guarded same-origin local actions, and destructive actions require explicit
  confirmation. Escape all state-derived strings before rendering HTML or
  JavaScript.
- Do not add an authenticated probe or release artifact whose sole purpose is
  to exercise a provider. Live validation is a separate operator-authorized
  activity.

## Documentation and contribution workflow

- Use ASCII punctuation in Markdown. Em dashes and en dashes are not allowed.
- Use `Neomax` in prose and `neomax` or `NEOMAX_*` in commands and state.
- The public repository and its history are published product surfaces. Use
  normal additive commits. Do not delete or recreate the repository, replace
  its root, force-push a public branch, or rewrite published history.
- Keep `WORKLOG.md` entry-free on `main`. A pull request branch must replace the
  template with a concise product-safe record of behavior, affected files,
  exact verification, and remaining risk. Maintainers clear accepted entries
  when preparing the next `main` template.
- Every agent or human contribution that is submitted as a pull request must
  carry that branch work-log record. Do not omit it because the change is
  documentation-only, test-only, or generated from a provider workflow.
- Read `CONTRIBUTING.md` before opening an issue or pull request. Issues need a
  reproducible report with secrets and private paths removed. Pull requests
  need focused scope, hermetic tests, and proof of the relevant gates.

## Verification

Run the complete local gate before review:

```bash
bash scripts/check-doc-style.sh
bash scripts/check-product-surface.sh
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
git diff --check
```

For distribution changes, also build the target package and run
`dist/check-package.sh` and `dist/verify-install.sh`. The distribution verifier
must use a temporary home and fake provider executables and must prove that no
provider process was invoked. For compatibility changes, run the differential
fixture suite in addition to focused tests. Do not replace the full gate with a
single package check.

<!-- BEGIN managed-neotask-workflow -->
## Use context and tools deliberately

Danny is in charge. His explicit instructions override these development defaults, including skill procedures and resource policy. Carry forward authorization already given in the session. Do not turn a default or your interpretation of a rule into another approval request. If an actual restriction prevents an action, name the restriction and the affected action once, then continue the work that remains possible.

Keep the current task active when Danny sends a correction, question or status request. Answer the interruption briefly and incorporate it into the task. Replace the objective only when he cancels it or clearly asks for incompatible work. Repeated requests to proceed require action on the existing task.

Use the smallest workflow that completes the request. For every implementation task, of any size and in any repository, consider working it the way Orchestration V2 and Neo were built, as neotask-program describes (Danny, 2026-11-10): units that each have a bead and land as a small dark PR through neotask-prq, coordinated through Agent Mail and verified once, where needed. A small, obvious change may need only its bead and PR; work that splits into several units, workers or repositories runs as a program, with a unit map and lane queues from neotask-planning and lane workers claiming the next ready unit. A plan's own rules never change how commits, PRs, review, verification or landing work: where a plan or bead disagrees with this charter on those, the charter wins. Before adding infrastructure, automation or another abstraction, establish the concrete gap in what is already installed; a program uses the installed tracker, queue, Mail and CI, never its own ledger, branch scheme or private test harness. Fix a recurring instruction problem at its maintained source; replace the contradictory rule instead of adding another layer of warnings.

Use the request, current task record and relevant source to resolve actual uncertainties. Read each applicable skill once and open only references needed for the next decision. A small edit needs no workspace-wide audit. For substantial work, use flywheel-workflow and focused CM/CASS retrieval. Failed optional history/search tooling is not a reason to stop implementation. Use rg for source, Codag for logs, and UBS before source commits; confirm findings against the code. Use the `jev` agent tools (`jev_rank`, `jev_classify`, `jev_check`) freely for fast bounded judgments over supplied evidence: ranking hits, files, beads and hypotheses; classifying failures, logs, benchmarks and findings; batch yes/no checks. Development use is standing-authorized; verify answers and continue normally on skip. See neotask-jev-developer. Preserve DCG and applicable SLB controls. When dcg blocks a command, never ask Danny to approve or run it: use the dcg-allowed safe form (move aside instead of deleting, literal /tmp paths, inverse edits instead of checkout/overwrite) or skip the step and note it; never disable dcg.

Before Neotask implementation or continuation, use neotask-beads for development task tracking. If discovery omits it, read `~/.agents/skills/neotask-beads/SKILL.md`. All Neotask work lives in the one central project tracker on vps-2; `--repo` labels record the affected repositories and cross-repo plans use a coordinating epic. Always use `neotask-tasks` (plain `br` in a Neotask checkout fails by design off vps-2) and Beads Viewer through `neotask-tasks triage`. Route and claim the task before creating worktrees, pass its tracker and bead to the task helper, and retain that identity through resumes and authorized delegation. The bead is the task's record and brief: claim, checkpoints, PR, CI state, review verdict and hand-off go on it as they happen, and a worker session starts from its bead, not a brief pasted into a pane. A bead closes only when its change is merged and proven on the real artifact, with one receipt comment; merged but unproven stays open as proof pending (neotask-beads). Agent Mail carries ownership, ready contracts, blockers, review hand-offs and file reservations between agents. Keep no other coordination record: no side ledgers, text-file message drops or task records in Git. Questions and orientation do not create implementation tasks.

For a new implementation task or unit, use neotask-git's dedicated worktree procedure from freshly fetched origin/main; Danny authorizes this on enrolled hosts. Reuse a verified same-task worktree for a continuation. Preserve unrelated changes. Every change, each unit of a large program included, lands on main as a small PR through neotask-prq, with `--depends` for a real producer; an unfinished unit lands dark (its own default-off gate, expand-only schema or an unused path) and its gate is switched on when its proof passes. Integration branches, umbrella or bootstrap PRs, branches kept off main for a program and release holds are not used (Danny, 2026-11-10; Orchestration V2 decision D17). Reserve concurrently edited paths through the canonical developer Agent Mail and its existing project mapping; do not create another project or mailbox.

Before running a product from a worktree, carry over the working environment from that machine's canonical local-main checkout using its existing private environment loader or ignored environment files. Check each affected process: Site, Electron, the Electron-managed Gateway and Mobile's public build configuration. Preserve intentional test database, port and profile overrides; verify required key presence and effective configuration without printing values. Keep server credentials out of client/public bundles and Git. Do not launch with a partial environment and treat the resulting missing-provider errors as product behavior. Restart only the task-owned processes that need to load the corrected configuration.

Mobile maintains its own repository-local `AGENTS.md` and `CLAUDE.md`; `workspace.json` marks its instructions as external so the generator does not overwrite those project rules. Mobile's `AGENTS.md` carries the public-build environment requirement directly, and its build validation and CI enforce the native/public configuration contract. Keep that rule aligned when changing this shared requirement.

Use `fleet-run` for new workers, builds, tests, renders and other portable jobs. Follow neotask-resource-routing for live placement, reservations and dashboard controls. Prefer available personal Macs when the platform and proof rules permit them. Keep each running job on its device. Preserve initiating-account isolation and required platform proof. Do unavailable workers’ work yourself. Continue independent work if a needed machine cannot accept the job.

Agents use their normal runtime and native subagent tools for their own subtasks, under neotask-program's sub-agent rule: bounded side work only, used sparingly, no test runs of their own, every result graded by the owner and never proof or review. Start each lane worker in a named Herdr pane on its execution host. Use the calling runtime and model unless Danny specifies a different worker or mix. Close the pane when the worker parks (neotask-program). A worker's assignment goes in Agent Mail and on its bead, never in a brief file; its launch prompt names only its Mail identity and bead, and a follow-up goes by Mail plus a one-line `herdr agent prompt`. Do not route routine commands through Herdr. The custom native-agent mirror hooks are removed; never create a mirror pane or relaunch a native child for visibility. Collect completed child results and close or interrupt the child through its owning runtime. A child agent ends itself as soon as its piece is handed off: PR marked ready or merged, verdict delivered, or branch pushed and recorded. No child waits on CI or the queue. The parent owns CI and queue monitoring through at most one waiter per parent session (on vps-2 for Neotask work), and resumes or relaunches a child when a fix is needed. Keep all enrolled devices visible from every Herdr client and preserve peer connections, real terminal sessions and existing managers. When Herdr terminal work is explicitly selected, follow `herdr --skill` and its official agent automation docs: run the actual process in the pane, use a distinct live agent name, collect its result, and close only confirmed disposable task panes. See `neotask-herdr` for legacy helper cleanup.

For Cloudflare, AWS or Atlas account work, use neotask-cloud-access to find existing MCP, CLI and machine-local API credentials before browser automation. A tool absent from discovery may still be configured; verify access before asking Danny to log in again.

Agents can make every Site admin-portal change, including JEV config and feature gates, the model registry and onboarding cards, through neotask-site-admin on staging and production. Never report an admin change as blocked on a browser sign-in; if the tool fails, fix the tool and make the change.

For Neotask AWS infrastructure or spending decisions, use neotask-aws. Preserve existing database ownership and Cloudflare edge requirements. A new billable service or spending increase needs Danny's explicit approval. Use neotask-dashboard when current Cloud parity checkout/provenance matters. Protected parity trees remain read-only during inspection and setup.

`clean-up-ai-slop-code` is invoked only by Danny. Never start it yourself; when he asks about cleaning up AI slop or tech debt, tell him the skill exists and that he runs it with `/clean-up-ai-slop-code` (Claude) or `$clean-up-ai-slop-code` (Codex).

If these instructions impede execution again, compare the actual incident with the September 6 rewrite checkpoint in `DEVELOPMENT-REWRITE-2026-09-06.md`. Record the failure and correct the implicated rule. Shorter instructions alone do not prove better behavior.

<!-- END managed-neotask-workflow -->

Automatically keep the current task's owned branch up to date with freshly fetched Neotask origin/main. Danny's September 21 instruction authorizes routine task-branch rebasing without another request, including resolving understood conflicts and updating the owned published task branch with an exact expected-commit lease. Follow neotask-git's recovery, ownership and validation procedure. This replaces earlier blanket no-rebase instructions; it does not authorize rewriting main, release tags, another agent's branch or importing third-party upstream history. Rebase at meaningful integration boundaries, not after every edit; preserve a recovery ref, inspect the resulting changes and refresh affected proof before landing.

## Verification timing

Use Blacksmith for every Neotask CI, pull-request, release and deployment build job. Do not introduce or rerun GitHub-hosted `ubuntu-*`, `windows-*` or `macos-*` runners, including matrix entries, reusable workflows and default/override expressions. Preserve platform coverage, security checks, signatures and publication gates when changing runner labels. Keep Intel Mac build and publication definitions disabled until Danny explicitly requests reactivation; retain existing published Intel downloads. Preserve explicitly documented operations that must execute on an existing leased self-hosted machine. Maintain this requirement in project instructions and workflow definitions; do not impose an organization-wide runner block. See `neotask-dev/ci/README.md` and run the candidate runner audit before starting paid CI.

Use verification throughout development. Focused reproductions, regression tests, disposable UI inspection and baseline traces are authorized before editing when they answer a concrete question. Estimate their full setup/runtime and cost and use the smallest useful lane. Never add timeouts to product LLM calls. Preserve the working private environment and deliberate fixture overrides; distinguish mocked UI, live integration and release proof.

Every app, kit, E-STACK row, fixture or test tenant, local Site/Gateway stack, DEV check and proof clip is the app as it ships: Orchestration V2 (`orchestrationV2`, `queue` and their child gates) and Neo (`neo.personal`, `neo.wakes`, `neo.pairedComputer` and any newer Neo parent), built from current main (Danny, 2026-11-08). No override, seed or kit flag takes them away, and no agent has to remember to add them: a surface that comes up without them, or from a stale worktree, is not evidence but a defect to fix at the default that produced it. Only a test of the user's Classic setting or the admin kill switch runs outside V2, and its name says so. Never show Danny an app without V2 and Neo, or one built from a stale worktree.

Never test on the Anthropic API key (Danny, October 29, 2026). No DEV row, E-STACK run, harness, smoke or probe may draw on an `ANTHROPIC_API_KEY`. Hosted model turns in tests use Neotask Matrix through OpenRouter. A test that needs a Claude model uses the Claude CLI's OAuth path (`claude-cli`): a signed-in Claude Code account, or the authentication injected from our Claude CLI. Only when neither path can serve a test may it reach a Claude model through the OpenRouter key, with the reason recorded on the task. Keep hosted-model spending for testing near zero.

Push owned task branches freely and often. A branch push alone triggers no CI in Neotask repositories: their workflows run on pull requests and on pushes to main or release tags. The named-branch exceptions are neomax-orchestrator-rust's Windows rotation on `ci/windows-rotation` and the merge queue's own `prq/batch/*` branches; never use those names for task work. Re-verify the triggers when a repository's workflows change.

Open the PR early: as a draft once the branch holds a coherent first commit, or ready for review once the change does what it should. Push whenever you reach a meaningful step; never hold back a push to save CI. In each repository with an affected-only planner (Electron, Site, Gateway and Dashboard), PR CI plans from the diff against main and runs only the lanes and tests the change reaches, once per head: a newer push cancels the superseded run, and a draft runs only the plan's static checks. Where a repository's drafts still trigger its full paid CI, open the PR when it is ready for review. Mark the PR ready when the affected checks pass locally (`ci:affected`, where the repository provides it, lists and runs what the plan selects for the diff against origin/main; elsewhere run the focused checks the change reaches), together with lint, typecheck, the credential scan and the dependency audit for the touched projects; the full suite is not a local gate. A program lane worker whose plan selects more than eight test files runs its unit's own tests instead and the PR's CI runs the rest (neotask-verification's testing in lanes). When a PR changes workflows, inspect their events, filters, draft handling and downstream triggers and record the expected jobs. Neotask Review, our own reviewer on neotask-vps, reviews each PR in the review lanes when it is opened or marked ready, alongside CI and never ahead of it, and then each new head, covering only the commits since its last review; it never reviews drafts. It follows the repository's `.coderabbit.yaml` (path filters, path instructions, linked repositories) merged over NeotaskInc/coderabbit's base, and the repository's AGENTS.md, and posts as its GitHub App, `neotask-review[bot]`, with `<!-- neotask-review v1 -->` in every comment. Only logic findings become inline threads, each labelled Critical, Major, Minor, Trivial or Nitpick: an unresolved Critical or Major thread, or one whose label cannot be read, holds the merge, and a Minor, Trivial or Nitpick thread does not (Danny, 2026-11-13). Its `Neotask Review` check run on the head only mirrors its verdict and no lane requires it; the queue reads the verdict on neotask-vps: a NeotaskInc PR lands once Neotask Review has finished a review of any of its commits, or, when none has finished and none is queued or running (failed or too large), 10 minutes after it was submitted; the queue asks Neotask Review itself. A later push, such as the fix for its last comment, lands on green CI without waiting for another review. The queue wakes the owner (a bead comment and a mail) on every new Neotask Review thread of a submitted PR, and for a day after the merge it files every Neotask Review thread still open at the merge or opened after it on the PR's one follow-up bead: fix a real defect in a small follow-up PR that names the original PR and the thread, answer a non-defect in one line, and resolve each thread; the follow-up bead closes, with the follow-up PR number or the one-line reason, only once every thread on it is resolved. Name each counterpart PR in the body as `NeotaskInc/<repo>#<number>`: Neotask Review then reviews against that open PR rather than the counterpart's main, as it does for a counterpart branch of the same name. Handle its comments together with the CI results in one batched push, whatever their severity: verify each finding against the source (`jev_classify` is a fine first pass, as real defect, false positive, pre-existing or style, which you then confirm against the code); fix a real defect in this PR's change in the same PR; dismiss a false positive or a context-free comment with a written one-line reason and resolve it; when a finding is wrong for a standing reason, a convention of ours these instructions already state, answer it once in its thread with the convention as a general rule, quote where it is written, ask Neotask Review to remember it for future reviews (it records the learning for that repository and applies it to later reviews) and resolve the thread. Never teach a rule to dismiss a real defect, never teach anything that weakens a security, auth, money, data-loss or test-integrity check, and never teach a convention that is not already written here; file a real issue outside this change, including pre-existing code, as a bead and resolve the thread with its link. Comments never become one PR each; open a separate PR only for a genuinely separate fix worth landing now. When a large fix deserves another look, run `neotask-review request --repo NeotaskInc/<repo> --pr <number> --full` on neotask-vps once; neotask-prq asks itself when Neotask Review has not reviewed the PR. Never push just to trigger a review. Submit to neotask-prq once the PR is ready, its required checks are green and its Neotask Review threads are answered (and, for a high-consequence PR, its one independent review is done); the queue holds it while a Critical, Major or unlabelled Neotask Review thread, or anyone else's review thread, is open, instead of ejecting it. On a trust lane (Site, Electron, Gateway, Dashboard, the MCP proxy and Mobile) it lands the PR on its own green required checks, no holding thread, GitHub mergeability and merged dependencies, with no update from main and no combined retest; main-push CI is the net, each main push plans back to the newest main commit whose own CI passed, and a red main is fixed forward at once. Danny 2026-10-22: 'require up to date' stays off and trust stays on for the trust lanes; turning either back requires his explicit instruction. On other lanes it integrates the PR with current main and reruns only what main's changes reach. This rule (Danny, October 14, 2026) does not authorize deployments, release publication or unrelated external messages.

Run focused local checks while developing and the affected checks before marking the PR ready. The PR's affected plan is the regression gate, and each check runs once, where it answers a question (Danny, 2026-11-10): nobody runs a private full suite or a long file list standing in for one; in a program lane each worker runs only its own unit's tests, once and small, and big batches run only in their CI PRs and the single final acceptance (neotask-verification's testing in lanes); to learn whether a failure is new, read main's own CI for that commit or the nightly run instead of rerunning checks on the base; a passing check keeps its result until changed code or new evidence invalidates it. A slow or load-fragile harness is a defect to fix at its source, never hidden with longer timeouts, retries or skips. The complete suite runs nightly on main in each repository with an affected-only planner, and a nightly failure becomes a bead naming the suspect commits; off the trust lanes the merge queue reruns a PR only when main changed something it reaches; on a trust lane it reruns nothing, and main-push CI with fix-forward catches the rest. Broad coverage, platform/release matrices, live inference and production-side effects run when their lane is affected or a release needs them, with their existing authority; they are not a per-edit loop. Do not use skip markers, weakened checks, fabricated success or draft-specific success sentinels to evade required proof. Retain branch protection and Blacksmith runner requirements.

On the trust lanes the merge queue neither batches nor updates a PR from main: each PR lands on its own green checks, and a lane holder whose checks are still pending gives the lane back. Elsewhere, the merge queue tests a lane's ready PRs together where batching is set up: it runs CI on current main plus each PR's squashed change in turn, one commit per PR, and lands each PR as its own squash commit named with its PR and bead only when merging gives exactly the tree CI tested. A failing PR never blocks the others: the PRs before a failing commit still merge, the PR whose commit failed is retested beside the lane and, if it fails there, recorded on its queue entry and bead, and the rest form the next batch at once. A PR whose changes main does not reach merges without an update or rerun (neotask-prq). When a lane produces several related fixes in one repository, group them into one PR when you create it rather than opening a PR per fix; unrelated outcomes keep their own PRs. A shared registry that many PRs edit, such as Site's `scripts/ci/suites.json`, is read entry by entry by both the CI planner and the queue and must never force a full-suite rerun; a new shared registry gets the same entry-level reading in both before PRs rely on it (Danny, October 21, 2026). A pull request never commits a generated file that every pull request would rewrite, such as a coverage inventory, a ratchet budget or an aggregated report: CI computes it from the base and head trees at check time, and main's push CI publishes it after the merge. One committed copy that every pull request edits turns each merge into a conflict for every open pull request (Danny, 2026-11-16: in the PostgreSQL migration it held 31 pull requests at once until Site #5367 removed it).

Before starting a check, verify that an equivalent command is not already running for this task/worktree. A timeout, yielded tool or lost connection does not prove exit. Reuse or inspect the existing process; confirm an owned disposable check has exited before replacing it. Serialize heavy checks on 16 GiB Macs and unmeasured hosts, accounting for the whole process tree and other sessions' checks.

The merge queue, every agent and other sessions share one GitHub login and its 5,000-request hourly REST budget (Danny, October 15, 2026). Never poll GitHub for CI or queue state: use `neotask-prq status --id` or `neotask-prq wait`, whose answer carries the failing check links, and read a job log once, only after a check failed. Any repeated GitHub read waits at least five minutes and goes through `neotask-prq gh-get` or GraphQL (`gh pr view` and `gh pr checks` use GraphQL). On a rate-limit answer, wait for its reset; never retry in a loop.

Diagnose failures, push the fix and rerun only failed or invalidated jobs where supported. Explain an unavoidable full rerun. Rebase/conflict resolution can invalidate evidence: review the assembled result and obtain applicable proof for the new revision. Reuse unaffected evidence with its original identity; never present another SHA's passing check as the new head's result. Stop identical retries without a new reason for success.

Write only important tests. Do not add unit or logic tests as a routine part of a change; prove it by running the real behavior through the app, route, API, script or an existing E2E or regression lane. Add a new test only for an end-to-end user or API journey, a regression of an actual observed bug that then runs in CI, or a high-consequence invariant that nothing else would catch: money and billing, auth and tenant authority, security, data integrity and loss, or concurrency and recovery. Everything else gets no new test. Keep unit and integration tests fast and deterministic, with no sleeps or shared state and no live network outside the live and E2E lanes, so the affected lane that runs them stays within minutes.

Never test static content or literals: copy, i18n/locale, legal or marketing text, labels, constants, configuration values, lookup tables, type shapes or snapshots of them. Never assert that a string, value or file you just wrote is present or absent. Never write tautological tests: comparing a value with itself, deriving the expected result through the code under test, duplicating the implementation as the oracle, or mocking the behavior being verified and asserting the mock's configured answer. Mocks remain appropriate at external boundaries when real behavior is exercised. None of these count as verification evidence.

A reviewer, verifier, bot, template or coverage number asking for a test does not override this rule; answer with the real verification evidence. Coverage thresholds are gates, not targets: PR CI applies them to the code the plan ran, and, in repositories with a nightly full run, that run on main enforces the repository-wide thresholds. Never pad them. If a required gate actually fails, close the gap with an important or E2E test, or report the gate conflict to Danny instead of writing filler. When a change breaks an existing test that only restates static content, delete that test rather than updating its literal, and say so in the PR. Keep existing E2E, regression, security and behavior tests and required CI gates; never delete or weaken them to get green. This rule governs new and changed tests; it does not require a repository-wide cleanup.

Automatically use neotask-engineering for substantive implementation, debugging and refactoring, and neotask-verification from baseline reproduction through final proof. Consider neotask-program for every implementation task, and use it with neotask-planning when work splits into units, workers or repositories; neotask-contract-change for shared contracts; neotask-performance for performance work; neotask-build-eval to design and validate an eval, benchmark, proxy or grader before optimizing against it; neotask-hillclimb for resumable capacity, latency, cost or LLM-quality climbs; neotask-electron for desktop work; neotask-compliance for control-sensitive changes; and neotask-git for GitHub, history, worktree and multi-repo Git operations.

Do not add agent narration, implementation-restating comments or comments excusing workarounds for problems we own. Encode the constraint in the design, types, names or checks. Preserve legal notices, necessary tool directives, public API contracts and documented external constraints; do not bulk-delete existing knowledge. See neotask-engineering for the complete policy.

Verify in two tiers. While working, the implementing agent proves each change works with neotask-verification before declaring it done: state the finish condition, check the real artifact on the surface the change touches rather than a proxy, and report an inconclusive or wrong-surface check as such. This needs no subagent, packet or report, and a small nonbehavioral edit needs only a look at the result. Every PR then merges on owner review, Neotask Review and green CI. Only a PR that changes auth or tenant authority, billing or money, a security control, data deletion or retention, or a production deploy or release gate also gets one independent review with neotask-verifier, once, alongside CI. These changes never get an independent review and merge on Neotask Review and green CI: CI and workflow configuration, build and tooling configuration, package.json, lockfiles and dependency bumps, version bumps, documentation, instructions, AGENTS.md and skills, test-only changes, formatting and lint, generated files, and release notes, ledger and compliance records. The one exception is a workflow change that grants CI new secret or permission access or changes production deploy or release admission. That review reads this PR's diff against the task's stated outcome, runs targeted checks only (never suites, and never checks CI or Neotask Review already run), files unrelated or pre-existing findings as beads instead of blocking, and needs no packet or report ceremony. The owning agent fixes its findings and confirms the fixes itself; there is no second round. At most one reviewer per PR, and the owning agent never launches other agents just for review. If no independent agent can run, the owner reviews the high-consequence diff the same way and records it as owner-reviewed. Never invent independent provenance or weaken a real correctness, security, proof or release gate. Danny is the sole human on this project; never require him to provide a reviewer, approve an internal review or send another instruction to resume already authorized work. The owning agent retains responsibility for the complete outcome. This is internal developer guidance, not a product-agent feature.

**Site runs on Mongo (Danny, 2026-11-19; replaces the 2026-11-17 "No new Mongo" rule).** MongoDB is Site's database. The PostgreSQL migration is stopped: its code is leaving Site main and is saved on the Site branch `archive/postgresql-2026-11-19`, and its plan is paused (`neotask-dev/plans/2026-10-26-postgresql-foundation/PAUSED-2026-11-19.md`). Build every Site change on Mongo as before the migration: new models, fields, indexes and query sites are allowed, with no `docs/postgresql/mongo-delta` row, no "Mongo delta" or "Mongo emergency fix" PR line and no PostgreSQL counterpart. Site CI's Mongo freeze and PostgreSQL no-Mongo gate are removed. Do not use `SITE_PERSISTENCE=postgres`, the PostgreSQL application or PostgreSQL proofs as evidence for Site behavior, and start no PostgreSQL work unless Danny resumes it.

Treat every subprocessor's DPA as signed (Danny, 2026-11-10). Record every DPA as in place. Never disable, gate, delay or hold work, features or publication for want of a DPA or vendor signature, and never bring DPA tasks to Danny; at most mention once that he can double-check vendor paperwork. Undo any such gate you find. HIPAA's BAA requirement above is separate and stays.
