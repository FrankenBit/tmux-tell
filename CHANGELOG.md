# Changelog

All notable changes to tmux-msg (originally `cli-semaphore`,
re-grounded on its substrate primitive in v0.5.0) are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
the project adheres to [Semantic Versioning](https://semver.org/).

Cadence (clarified per Surveyor review of v0.2.0):

- **Minor bumps** (`0.1.0` → `0.2.0`) carry **feature batches**.
  Strict semver would let backward-compatible additions ride patch
  bumps; we lift them to minor so an operator reading the version
  number knows "something genuinely new shipped." Minor bumps MAY
  break compatibility while we settle the post-MVP shape; the
  CHANGELOG entry calls out any break explicitly.
- **Patch bumps** (`0.2.0` → `0.2.1`) carry **bug-only fixes and
  policy corrections** — including default-behaviour changes that
  fix a bug class (e.g. v0.2.1's fail-loud drift policy). Patch
  bumps avoid removing or renaming existing fields/flags.
- **`0.x.y`** signals pre-1.0 instability. See `[Unreleased]`'s
  1.0 trigger discussion for the criteria we'd want before the
  major bump.

- **Post-1.0 deprecation** follows the two-minor-cycle floor in
  [ADR-0008](docs/adr/0008-deprecation-policy.md): a deprecated public surface
  stays functional for at least two minor cycles (deprecate in `v1.X`, earliest
  removal `v1.X+2`), emits a `WARN deprecated_surface_used` log, and gets a
  `### Deprecated` entry here. Pre-1.0 keeps the looseness above.

Run `tmux-msg-claude --version` to see what's installed (`claude-msg` works as a
deprecated alias through the v1.0 stability boundary — earliest removal extended
at the v0.11.0 cut per ADR-0008 §Discretion clause; operator decision 2026-06-08).

## [Unreleased]

## [0.40.0] — 2026-10-05

### Added

None.

### Changed

- **release machinery**: the release-toolkit PR gates now run from one `pr.yml`, and every pin moves to v0.66.0 (#963).

### Fixed

None.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.39.2] — 2026-09-08

### Added

None.

### Changed

- **release machinery**: the release-toolkit pins move from v0.42.0/v0.56.0 to v0.63.1 (release-toolkit#1477).

### Fixed

None.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.39.1] — 2026-09-07

### Added

None.

### Changed

None.

### Fixed

- **register**: the refused-inbound field is now covered by a test (#933)

    Three mutations to the field survived a full green suite: never emitting it, emitting it for an honest zero, and swapping `recent` with `total`. The store query behind it was already well covered; the field that renders it was not.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.39.0] — 2026-09-05

### Added

None.

### Changed

- **fragment coverage**: every pull request now declares a fragment or a reason for no changelog entry (#498).

### Fixed

**status**: `mailman_running` now reports the recipient's mailman rather than the sender's (`#923`).

The send receipt and `ping` resolved the systemd unit from the running binary's
adapter. So every probe of a Codex chamber asked about a Claude unit that does
not exist, and returned false for mailmen that had delivered hundreds of
messages. Both call sites now resolve the unit from the recipient's persisted
provider, which is what the health and status probes already did (`#923`).

**The backlog nudge**: it now names how old the oldest message is, and whether you were told before (`#934`).

The nudge said `📬 N queued`, which reads the same on the first register and
the fifth. A chamber could not tell today's traffic from a row that had been
waiting since yesterday.

It now reads `📬 2 queued, oldest 1d, announced 2× before — run
tmux-tell.inbox`. The age appears only once it is over a minute, so an ordinary
register is unchanged. The repeat count is the useful half: it means you were
told already and the messages are still unread.

The register response carries the same two facts as `backlog_oldest_age_seconds`
and `backlog_announced_before`.

This surfaces the backlog. It does not deliver it, and it does not change which
messages the mailman skips.

**metrics**: `tmux_tell_mailman_stuck` is now present-at-zero from mailman startup (`#946`).

The gauge was edge-triggered: it was only ever written on a stuck/clear
transition, so a mailman that never went stuck never emitted the series at
all. An absent series then meant either "healthy" or "the metrics pipeline
died" — indistinguishable. That turned a correctly-configured Grafana rule
into a 36-day repeat-page loop, with no chamber or reason to show in the
notification.

Mailman startup now materializes `tmux_tell_mailman_stuck{agent=<agent>,
reason=""}` at 0 unconditionally, alongside the existing per-agent
present-at-zero metrics (`#526`/`#531`). Absence now means the pipeline is
not reporting; a genuine stuck episode still creates its own
`reason=<stuck-reason>` series exactly as before.

**doctor e2e**: the orphan-MCP test no longer fails on a reap race it names as out of scope (`#948`)

`TestDoctor_E2E_FlagsOrphanedMCP` used `t.Fatalf` on a condition its own
message says is not what it targets: the spawned mcp process reaping
(state `Z`) before `doctor` gets a chance to observe it. That is an
environment race, not the `/proc`-scan slew `#605` this test exists to
pin. It reddened `PR#947` — four lines of changelog — with a plausible
but false "the diff broke it" read.

Now `t.Skipf`, with the pid and state named in the skip reason so the
coverage loss is visible rather than silent.

Measured before shipping: 20/20 local runs completed the real assertions
with zero skips (the race did not reproduce here). 5/5 runs against a
deliberately broken orphan-detection build still failed for the named
`db_deleted` reason. Forcing the skip branch itself, 1/1 reported `SKIP`
with a real pid and state rendered, and did not fall through to the
assertions below it.

**budget**: the MCP send path now charges the communication budget (`#950`)

The budget was charged on the CLI send path only. Every chamber sends
through the MCP tool, so it had never charged one.

Measured on `main@6ebbc6b`: `internal/cli/mcp.go` carried zero budget
references against 13 in `send.go`. The `budgets` table agreed from the
other side. The six heaviest senders had no row at all, while the five
that did were the five lightest.

The decision is now split from its rendering. `chargeSend` and
`refundSend` hold the policy and return values. The CLI's
JSON-and-exit-code wrapper and the MCP tool's Go-values wrapper both call
them. The policy could not be reused before, because it was written
inside one surface's output shape.

A config that fails to load is reported rather than discarded.
`config.Load` returns an empty file alongside its error, so the previous
`cfg, _ :=` fell back to compiled defaults and silently widened every
configured limit. The send still proceeds, and says so in a new
`warnings` field on the send response. Refusing every send over one
malformed file would take down the channel needed to coordinate the fix.

Replayed before enabling: today's 657 delivery rows fold to 471 sends,
and the shipped 120/16 refuses none of them. The harness ships as
`internal/budget/replay_test.go` and skips without `REPLAY_DB`. It
reproduces `refill.go`'s published table on the days it was derived from
(08-26 17.4%, 08-19 24.2% against 17.4%/24.0%).

- **lint**: errcheck on the replay harness's deferred Closes
- **lint**: the two golangci-lint findings this PR introduced

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.38.1] — 2026-08-27

### Added

None.

### Changed

None.

### Fixed

- **bus**: surface refused inbound to the RECIPIENT (#933)

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.38.0] — 2026-08-27

### Added

A per-sender communication budget prices fan-out by breadth rather than by
message count. Reaching a new recipient costs more than repeating to one already
reached this window. The budget therefore bounds how many people a sender pulls
into a conversation, not how much they say. Splitting one fan-out into several
sends is exactly cost-neutral by construction, so the cheap way around a volume
cap is not available here (`#918`).

The budget is OFF by default. Enable it with `budget-enabled = 1`. The cap and
refill rate are configurable. Their current defaults are provisional, chosen so
an ordinary day does not touch the ceiling rather than measured against real
traffic. `tmux-tell budget` and `send --dry-run` both price a hypothetical send
without charging for it. Each reports the windowed cost and the cost into an
empty window side by side.

A refusal names the balance, the cost and when the send becomes affordable. A
sender can then choose between waiting, shortening and dropping recipients. A
multi-recipient send is priced once before the first insert, so a refusal
delivers to nobody rather than to a subset (`#918`).

### Changed

None.

### Fixed

Refused rows now record why they were refused. A cap rejection writes a
durable row carrying the message body, and until now it carried no
diagnosis at all.

Across the store, failed rows had error text on 189 of 189 and refused
rows on 0 of 1030. The reason survived only in the sending agent's own
`ok:false` receipt. That receipt is ephemeral and not shared, so the
cause of a refusal was unrecoverable by anyone else.

The `error` column already existed and `MarkFailed` already used it, so
this is a write that was not happening rather than a schema change. Read
the reason with `inbox --state refused` or `message_status` (`#921`).

- **budget**: satisfy staticcheck QF1001 in the calibration arm
- **budget**: re-derive cap/refill against the function that actually ships

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.37.2] — 2026-08-27

### Added

None.

### Changed

None.

### Fixed

Mailman units now skip startup when `/srv` is not mounted. They write caches
under `/srv`, a separate volume; unmounted, those writes land on the root volume
and are then shadowed by the mount, consuming space no `du /srv/cache` can see.
The guard is `ConditionPathIsMountPoint`, which skips rather than fails, so
`Restart=on-failure` never fires and the unit starts cleanly once `/srv` returns
(`#583`).

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.37.1] — 2026-08-21

### Added

None.

### Changed

None.

### Fixed

A stranded-draft notification no longer re-strands itself. Delivering a
stranded-draft row to its own agent no longer archives the pane content as
another stranded-draft notification. That breaks the self-sustaining loop, which
produced up to 15 identical rows from a single trigger and occupied inbox queue
slots needed for real messages (`#906`).

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.37.0] — 2026-08-05

### Added

- **#881**: refused enqueue durability — StateRefused row + CapRejectionError

### Changed

None.

### Fixed

A `/compact` sent over the bus no longer kills its own mailman. The delivery loop now
signals systemd's watchdog while it waits, so a slow post-compaction resume is supervised
rather than killed mid-paste (`#883`).

Previously the delivery budget ran to about 1m44s while the mailman units set
`WatchdogSec=30s`. One mailman was killed 29s into a delivery. It restarted and
redelivered. Only chambers that compact through the bus reach this path.

A mailman that is genuinely stuck stops signalling and is still killed. That is what
the watchdog is for.

Startup now logs both delivery timeouts beside the watchdog interval. A budget that
outgrows its supervisor is now visible before it causes a kill.

- **#879**: correct stale-flush guard + add 3 test arms per [reviewer] review
- **#879**: 📫 injects mid-word + snapshot captures stale content + no scroll disclosure
- **test**: drop unit-specific suffix from watchdogSec (staticcheck ST1011)

### Removed

None.

### Deprecated

None.

### Upgrade

None.
## [0.36.1] — 2026-07-27

### Added

None.

### Changed

None.

### Fixed

Post-compaction resume messages no longer stall pasted-but-unsubmitted after `#866` — the verify no longer mistakes a busy-restoring pane's empty composer for a successful submit (`#873`).

`#866` extended the post-`/compact` verify budget so the settle-gated resubmit could fire once the pane settled, but a race upstream of it kept firing: right after `/compact`, the TUI has been sent the pasted bytes but has not yet *drawn* them, so the composer reads empty. The cursor-anchored "input cleared" check read that pre-render empty as a submission and returned verified in ~1-4s — before the paste ever appeared — so the extended budget never engaged, the eaten submit-Enter left the paste sitting, and the operator had to press Enter by hand (measured n=5 and n=6 on post-`/compact` wake).

The verify now refuses to credit a cleared composer as submitted until it has seen our paste *present* in the live input at an earlier poll — the non-empty→empty transition is the evidence the paste actually landed and then submitted. A clear with no prior present observation is the pre-render empty, not our submission, so the loop keeps polling; once the paste renders, the existing settle-gated resubmit submits it. Scoped to the post-compact settle path, so normal deliveries are unchanged.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.36.0] — 2026-07-26

### Added

Added a resume-session-modal pane classification so the mailman no longer pastes deliveries into Claude Code's session-resume choice modal (`#719`).

When `claude` launches with more than one resumable session and no `--resume <id>`, Claude Code shows a full-screen search modal. This happens on a raw launch that bypasses `chamber-claude.sh`'s UUID picker. A live pane sitting at the modal looked deliverable — pane live, coarsely idle. Paste-and-Enter was then consumed as the modal's search input, and Enter selected a session. That is the multi-hour queue-silence the tracker anchors.

The new `capturedResumeModal` predicate classifies such a pane `StateAwaitingOperator` (paste-unsafe). The observe-gate defers it and the pre-paste safety belt aborts.

Detection is structural, not a bare substring. The modal's footer legend (`Type to Search · Enter to select · Esc to clear`) is prose-collidable — the tracker dispatch itself quotes it. A whole-pane match would defer all delivery to any pane merely displaying such a message. That is the `#647` outage class, re-measured for the neighbouring `AwaitingOperatorMarker` in `#852`.

The durable guards are the version-pinned footer legend and live-scope: no composer `❯` prompt below the footer. So a faithful full-modal capture quoted above a live prompt is still rejected. That guard does not decay as the marker enters discussion.

A whitespace-gated search-widget row narrows the surface further — a `│` box-border, whitespace, then the `⌕` glyph, the field's real `│ ⌕` render. It excludes the `│+⌕` prose shorthand chambers type when discussing the detector. It is deliberately NOT claimed as independently prose-proof, since a faithful paste reproduces `│ ⌕`. MEASURED: a same-row `│…⌕` grew from 0 to 4 of ~19400 messages during this change's own review — the self-referential-marker temporal-extension. That is why the durable weight sits on the footer and live-scope.

The check is placed before the frame-change classifier, mirroring the compaction check and for the same reason. The modal's relative-time entries (`17 seconds ago`) tick across the 200 ms capture window. The frame-change branch would read the tick as `StateWorking`, which is paste-safe — delivering into the modal.

Claude-only: codex parks it via an empty `ResumeModalMarker`. Verified against a byte-captured fixture plus a negative-control corpus of real bus messages that quote the markers, with each structural gate exercised by a targeted mutation.

### Changed

CI now pins release-toolkit v0.33.0 (was v0.32.0). The bump pulls release-toolkit#493's compose fixes: `release-prep` no longer drops the `### Upgrade` section, nor emits summary bullets that duplicate an authored fragment, when composing over pre-existing `## [Unreleased]` content. Both defects hit the v0.34.0 cut and were fixed by hand at review. v0.33.0 also makes `PREP_SUBJECT_RE` accept the Forgejo squash-merge ` (#NN)` subject suffix, closing a silent skip-gate.

### Fixed

Live-scoped the awaiting-operator picker detector so a bus message that merely quotes the picker footer no longer defers delivery (`#852`).

The classifier's precedence-7 check matched `↑/↓ to navigate ·` anywhere in the pane. Any chamber whose scrollback held a message quoting that footer could classify paste-unsafe and silently defer all inbound delivery. 18 messages do, and the count grows as the fix is discussed. The fire was intermittent. The check sits below the cursor-at-prompt idle check, so a cleanly-idle pane stayed safe. The false fire needed a stable frame with the cursor off the prompt, such as a cursor-query hiccup.

The fix requires the marker on a live picker footer with no composer prompt below it. A real picker replaces the composer; a scrollback quote sits above it. This mirrors the compaction, API-error, and resume-modal live-scope guards. A real AskUserQuestion popup or `/mcp` picker still classifies awaiting-operator.

Post-compaction resume messages now submit on their own instead of sitting pasted-but-unsent in the composer until the operator presses Enter by hand (`#865`).

When a chamber's `/compact` takes longer than the stability ceiling to settle, the mailman delivered the promoted resume into a still-redrawing pane. Every submit-Enter was eaten by the redraw. The delivery is now marked `PostCompactSettle` and runs an extended verify budget so the settle-gated resubmit fires once the pane finally settles. The flag is armed only on a stability-ceiling blow and consumed once by the next delivery. General-work delivery stays byte-identical — mid-work steering messages still land in the composer during active work.

The class hid through the v0.35.0 fix arc: the delivery verifier keyed on "did the composer empty", a signal blind to whether operator or mailman pressed Enter. Every rescue recorded a clean `verified=1`; the `delivered_in_input_box` signal never fired. A post-compact clear that cannot be attributed to a settled-frame Enter of the mailman's is now reported as the new `delivered_externally_submitted` delivery state (metric + WARN). The failure is finally measurable rather than counted as a mailman success.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.35.0] — 2026-07-24

### Added

Added a `StateErrored` pane classification that detects Claude Code's terminal API-error chrome (`● API Error: <code> …`). Previously the mailman read such a pane as Idle and pasted into the dead turn as ghost text. Detection is live-scoped: the error line must sit in the current-turn region and carry a status code, so scrollback quotes cannot fire it. It is suppressed while `esc to interrupt` shows, so an active 529-retry stays Working and only a terminal error classifies Errored. `StateErrored` is paste-unsafe (`IsPasteUnsafeForced`), so the mailman aborts the delivery. Claude-only; codex parks it via an empty `APIErrorMarker`.

### Changed

None.

### Fixed

Fixed Claude paste deliveries that landed in the composer but never submitted, leaving the operator to press Enter by hand. The `#401`/`#674` resubmit machinery was unreachable on Claude: it gated on the empty `PasteCollapseMarker`, so the "still unsubmitted?" check was always false. A new `PasteEvidenceMarker` field splits that question from body-normalization: Claude supplies `[Pasted text`, and codex is unchanged. The same predicate now also guards the whole-pane fallback in `deliverySubmitted`. Scope is Linux-rendered Claude; the ASCII `> ` sentinel path gains no resubmit. Measurement refuted the paste-size hypothesis, so the fix is cause-agnostic recovery of an objectively-unsubmitted paste.

`deliver_after=resume` messages now fire on their own after a bus-delivered session reset, instead of sitting in `deferred` forever. Previously only an explicit `flush_deferred{trigger:"resume"}` promoted them: the `register` trigger got an auto-fire in #258a, but `resume` never did, so staged self-handoffs rotted (seven across two chambers). The mailman now promotes an agent's `resume`-staged rows when it delivers a session reset (`/compact` or `/clear`), ordered ahead of traffic that arrived while away. It is deliberately not gated on `--post-compact-pause`. A `/compact` typed directly into a pane leaves no control row, so that path still needs the explicit flush.

`deliver_after=resume` rows now also auto-fire on a **self-typed** `/compact`, not only a bus-delivered one. #843 covered a reset that arrived as a control row; a directly-typed `/compact` leaves none, so those staged rows still rotted — the 4-of-7 residual #843 disclosed. The mailman now edge-detects the `last_self_compact_at` signal against a second watermark (`resume_promoted_at`) and promotes the resume rows at that edge. The distinct watermark keeps the promote and the respawn counter from consuming each other's edge. It ships **dormant** until the `PostCompact` hook is wired fleet-wide (alcatraz-infra#391), then activates on the next deploy.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.34.0] — 2026-07-22

### Added

Added a `reap` verb that dead-letters undeliverable queued fossils — messages to an unreachable recipient with no live pane. These sit `queued` forever, and because the per-recipient/per-sender caps count only `queued` rows, enough of them wedge a channel. `reap` transitions fossils to `failed` with a dead-letter reason (audit-preserving, not a delete), freeing the cap slot. It requires exactly one of `--dry-run` or `--confirm`, takes `--older-than` (default 7d) and an optional `--agent` scope. Crucially it is scoped by recipient *liveness*, never age: a recipient holding a live-pane registration is never reaped, so its mail is safe.

Added an opt-in observer-hosted auto-reap sweep — phase 2 of the undeliverable-fossil work (#836), sibling to the #726 `reap` verb. With `auto-reap-enabled = true` in `[defaults]`, the fleet mailman observer periodically dead-letters fossils across all chambers, using the same recipient-liveness predicate as `reap`. It is **off by default** (the reap is destructive-adjacent) and tunable via `auto-reap-interval` (6h) and `auto-reap-older-than` (7d). When `observer-metrics-addr` is set, the observer exposes a Prometheus `/metrics` endpoint publishing a `tmux_tell_reaped_total{reason=...}` counter. The observer runs whenever *either* alerting or auto-reap is enabled — the jobs are independent, so auto-reap works without a configured `mailman-alert-to`.

### Changed

None.

### Deprecated

None.

### Removed

None.

### Fixed

Fixed the cursor-less classifier fallback returning `unknown` on healthy codex panes with rendered turns. Codex prefixes every turn with its `› ` sentinel, so a pane with any history carries multiple sentinel rows. The fallback disqualified the whole pane once any sentinel row had content past it, so the mailman's pre-paste gate refused delivery in a loop. It now anchors on the bottom-most sentinel row — the composer — so transcript rows above no longer poison the classification. Claude's chrome doesn't repeat the sentinel, so Claude panes are unaffected. Bug 2 of #756; Bug 1 is tracked as #827.

Fix Codex deliveries whose literal paste reached the composer but whose initial Enter was consumed: verification now retries Enter when the delivery's own token remains in the live input.

Fix `tmux-tell.agent_state` MCP tool (and the CLI `state --agent NAME` sibling) false-negativing on cross-adapter probes. A Claude-adapter binary probing a codex chamber previously classified it as `unknown`, because it searched for the caller's `❯ ` sentinel in a `› ` pane. The classifier now routes the pane-observation profile per TARGET agent via the stored `provider` column, so probes across adapter boundaries classify against the target's sentinels/markers. Additive: agents without a stamped provider fall back to the caller's active profile — pre-fix behavior preserved.

Fixed `install.sh` leaving the mailman observer (`tmux-tell-mailman-observer.service`, #808) on the pre-install binary after a redeploy. The install step only ran `enable --now`, a no-op on a running unit, so the observer kept the deleted inode while every mailman was restarted. The stale observer then tripped the doctor's real-divergence check (exit 69, mailman-stale) and hard-failed the deploy — as happened on v0.33.1. `install.sh` now `enable`s **and** `restart`s the observer every install, mirroring the `restart-mailmen` contract (#436). The restart is fatal by default (a warning under `--allow-stale-mailmen`), so a failed observer restart fails the deploy instead of greening a stale binary.

Frame paste-and-Enter deliveries as bracketed paste with linefeeds preserved, preventing an embedded message newline from submitting the head while leaving the tail buffered.

### Upgrade

None.

## [0.33.1] — 2026-07-22

### Added

None.

### Changed

None.

### Fixed

Fixed the pane-state classifier reading an open arrow-navigation picker — such as Claude Code's `/mcp` list — as `unknown` rather than a recognized operator-hold. The awaiting-operator marker matched the AskUserQuestion popup's full footer, but pickers that add an `Enter to confirm` hint fell through to `unknown`. The marker now keys on the navigation-hint core (`↑/↓ to navigate ·`) shared by every arrow-navigation picker. Both states were already paste-unsafe, so this is a precision gain, not a paste-safety change. Restart-mode modals carry no arrow chrome and remain a separate sub-shape tracked in #719.

Fixed post-paste verification on Win11-rendered Claude panes. The cursor-anchored input-cleared check now recognizes the same `>` plus non-breaking-space prompt variant as the pre-paste classifier. That prevents false `delivered_in_input_box` outcomes when Claude consumes a message without visibly echoing its verify token.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.33.0] — 2026-07-22

### Added

Added a delivery-freshness alert. A queued message that sits undelivered past `--mailman-stale-threshold` (default 10m) triggers a one-shot notice to a configured conductor agent, surfacing stalled panes instead of silently swallowing deliveries. Known hold states (rate/usage-limit, awaiting-operator, copy-mode, compaction-rest) suppress the alert. Off by default; set `mailman-alert-to` (flag or per-agent config) to activate.

Added an independent systemd mailman observer. It sweeps expected per-agent mailman units every 30 seconds. When an enabled unit stays inactive or enters a restart loop, it sends a one-shot conductor notice — catching OOM/crash failures the mailman's self-observed freshness alert cannot detect.

### Changed

None.

### Fixed

Fixed `mailman_stuck` gauge leaking the old label on a direct stuck-reason A→B transition (without passing through unstuck). The gauge now clears the previous label before setting the new one, so only the current reason shows `1`; all other labels stay `0`.

Fixed the pane-state classifier misreading operator drafts as `working` (paste-safe), which let the mailman clobber the half-typed input. Each keystroke repainted the input row, so the frame-change precedence fired before the cursor-position branch could see the operator was drafting. The classifier now lets "cursor **past** the prompt sentinel" win over frame-change → `awaiting-operator` (paste-unsafe), deferring delivery until the draft is sent or cleared. Streaming and spinner busy-states keep the cursor **at** the sentinel and still classify `working`, so mid-turn delivery is unaffected (156/156 busy frame-changes measured on the live Claude adapter).

Fixed `tmux-tell.register` MCP tool silently rewriting `pane_id` from `$TMUX_PANE` in acting-on-behalf and post-crash scenarios (mirror of CLI fix in #570/#403). Added a `keep_pane` input field to update non-pane fields without touching `pane_id`. Added divergence detection: refuses when stored `pane_id` differs from `$TMUX_PANE` and neither `pane` nor `keep_pane` was passed.

Sandboxed CLI startup no longer fails with SQLite `readonly` errors for read-only verbs. `whoami`, `agents`, and `status` now open the bus DB read-only (`store.OpenReadOnly`), skipping the healing DML that a writer-mode open runs unconditionally at every startup. Mutating verbs (`send`, `register`, `ping`, `serve`, …) are unchanged and continue to require write access; MCP tools continue to open in writer mode.

Deploy no longer false-positives on idle-at-prompt chambers with stale-binary agent-side MCPs. `install.sh --no-bootstrap` now autonomously fires `refresh-all-mcps` when the operator's tmux server is reachable, non-fatal on partial failure. `doctor --allow-active-agents` splits its exit codes: **71** (`exitDoctorIdleStaleOnly`) when all divergences are the idle-stale class closable by `refresh-all-mcps`. Exit **69** covers real divergences that no refresh can close: SYNC db-state, mailman-stale, orphan MCP. `.forgejo/workflows/deploy.yml` post-smoke case-switches: `0` clean, `71` `::warning::`, anything else hard-fail. Closes #416, restoring the hard-fail-on-real-divergence goal that #791 partially delivered.

Fixed `ping` failing with an opaque SQLite error under sandbox FS scope (readonly database). When `store.Open` hits a read-only error, the output now names the sandbox as the likely cause and surfaces two remediation options. Use the `tmux-tell.ping` MCP tool (write access, persistent process outside the sandbox), or run `ping` outside the sandbox with `--db <path>`. Non-sandbox failures (permission denied, bad path) preserve their original error text unchanged.

Fixed a data race in `internal/notify` between `fan()` and Watch's cleanup goroutine. `fan()` was copying only the slice HEADER of `w.subs[key]` under the mutex, then iterating the shared backing array lock-free — while cleanup shifted elements in place via `append(subs[:i], subs[i+1:]...)`. Fix: `fan()` now deep-copies the subscriber slice under the mutex, giving the send loop an immutable snapshot. Send loop stays lock-free (a slow consumer still can't block a Watch or Close). CI is unaffected — `-race` needs cgo and lives only in the documented local pre-commit step (see #818).

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.32.0] — 2026-07-21

### Added

- **`doctor --allow-active-agents` softens stale-binary agent-side MCP false-positives at the deploy-workflow gate** (#791; un-conflates SYNC / ASYNC divergence). The flag admits a stale-binary agent-side MCP subprocess as `pending-drain` (Softened=true) only when the owning agent has a fresh mailman-observed AgentState (#448) in the mid-turn set — a state where a queued `refresh-all-mcps` will actually fire on the next natural boundary. Idle-at-prompt+stale (the MCP will not self-heal without external action), orphan (no fresh observed AgentState), mailmen (host-side infra; must be canonical), and every SYNC class (db-inode mismatch, orphan DB inode) all remain hard-fail. Agent resolution reads `--agent X` from the mailman's argv and the systemd cgroup slice name for agent-side MCPs; observation freshness is TTL-bounded so a crashed mailman's stale value cannot un-fail an otherwise-real divergence. Deploy's post-deploy smoke opts in via `tmux-tell-claude doctor --allow-active-agents`, wrapped in a `::warning::` shim for the transitional #797 window — mid-turn is no longer false-positive, but idle-stale relocates the gap (nothing autonomously queues `refresh-all-mcps` post-deploy) and is warn-only until #797 closes the design gap with an autonomous refresh path or exit-code split. Interactive `doctor` calls without the flag are unchanged. Pass-with-disclosure: the text output uses `~` for softened rows and names the softened count in the trailing OK line.

### Changed

None.

### Fixed

- **The Windows-11 idle-pane fix now matches the actual render** (#729) — v0.31.2's #729 fix taught the classifier a Win11 prompt render-variant of `>` + a **regular space** (`3e 20`), but a live Win11 session paints `>` + a **NO-BREAK SPACE** (`3e c2 a0`): only the ornament glyph substitutes (`❯` → `>`), while the NBSP trailer is identical to Linux. Because `capture-pane -p` preserves NBSP, the `3e 20` variant never matched a real pane, so idle Win11 sessions still classified `unknown` and delivery still failed. The variant is corrected to `>` + NBSP, verified end-to-end against a live Win11 session (the classifier flips `unknown` → `idle` on the real pane, and reverts under the old bytes). The Linux `❯` + NBSP path is unchanged, and the variant remains trusted only in the cursor-aware path.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

### Internal

- **doctor**: rename --allow-active-chambers → --allow-active-agents + drop compaction reference (Path A fold-in)

## [0.31.2] — 2026-07-21

### Added

None.

### Changed

None.

### Fixed

- **Agent identity is now case-insensitive** (#721) — the bus routing key (an agent's registered name, and every message's sender/recipient) is canonicalized to lowercase, so an agent that (re)registers under a different casing than a prior run — `MyAgent` after `myagent` — resolves to ONE identity instead of a phantom second registration that shadowed the live one. This closes a silent message-loss hole on the resume-registration path: a `deliver_after=register` message staged under one casing, or an immediate send addressed to another, no longer stalls in `deferred` or fails with `unknown recipient` on a case mismatch. Display is unchanged (names still render title-cased, and an agent may assert an exact `display_name`). A one-time migration normalizes any pre-existing mixed-case rows so the change is transparent on upgrade.

- **Idle Claude panes rendered under Windows 11 now classify correctly** (#729) — a Claude Code session hosted by a Windows 11 terminal (including ssh-relayed panes) paints its prompt as plain ASCII `> ` instead of Linux's `❯ ` (U+276F + NBSP), because the ornament glyph font-substitutes on Win11. The pane-observation classifier couldn't match the Linux-calibrated sentinel, so an idle Win11 pane was read as `unknown` and the pre-paste safety re-probe tripped `pre_paste_safety_abort` on every delivery — the bus was effectively one-way. The Claude pane profile now recognizes the ASCII `> ` as a render-variant of the prompt, trusted only in the cursor-aware path (where the tmux cursor pins it to the live input row), so an idle Win11 pane classifies `idle` and delivers. The cursor-less fallback scans stay on the strict `❯ ` sentinel — `> ` is a common glyph, and honoring it without cursor corroboration would false-idle a non-input row. Scoped to the pre-paste classifier; the post-paste verify-token handshake on Win11 panes is separate follow-up (#787).

- **A stale-session delivery loop now parks and surfaces instead of hiding forever** (#783) — when an agent relaunched or resumed under a new session without re-registering, its registered session-id stopped matching any live pane (`session_stale`), name resolution fell back to a pane that classified `unknown`, and the #105 pre-paste-safety net correctly refused the paste — but with no exit condition, so messages retry-looped invisibly until they aged out (the sender saw "queued", the recipient saw nothing). The mailman now accrues a session-stale streak and, after `session-stale-threshold` consecutive occurrences (default 3), parks itself with `stuck_reason=session-stale` via the same #291 machine that stops probing, shows in `tmux-tell.agents`, and clears on `register --force` (exactly the re-register that refreshes the stale session-id). A quick pane probe replaces the ~5min observe-gate on these iterations, so the park lands in a few minutes rather than tens. Senders now see the park in the recipient block of a send / `message_status` as `mailman PARKED (session-stale)`, so a stuck bus reads as stuck, not slow. The refusal itself (#105) is unchanged — this is strictly the missing exit condition below it, and only `session_stale + unknown` accrues (a transient popup that #105 legitimately waits out never parks).

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.31.1] — 2026-07-20

### Added

None.

### Changed

None.

### Fixed

- **Unknown-parameter fail-loud now covers every MCP tool** (#753 phase 2) — following the `send`/`ask` fix, all remaining tmux-tell MCP tools now reject an unknown or mistyped parameter with `ok:false` (naming the key) instead of silently dropping it. This closes the invariant universally: the 17 argument-bearing tools (`ping`, `agent_state`, `set_pane_name`, `set_metabolism`, `set_session_id`, `flush_deferred`, `wait_for_reply`, `check_replies`, `resend`, `message_status`, `get`, `control`, `register`, `unregister`, `flag_operator`, and the two formerly error-swallowing tools `agents`/`inbox`) plus the 4 no-argument tools (`whoami`, `status`, `clear_operator_flag`, `whoami_db`). Every documented parameter and every empty/absent-args call still work unchanged — each tool's input struct was verified (by an executable completeness test, not a one-time reading) to cover its full registered schema first, so no valid call is newly rejected.

- **Unknown MCP tool parameters now fail loud instead of silently vanishing** (#753) — Go's `encoding/json` drops unknown fields by default, so an invented parameter (e.g. `cc`, which agents reach for to fan-out — but tmux-tell spells fan-out as `to` being an array, #158) evaporated while the call still returned `ok:true`: a silent partial-send, the worst failure shape for a coordination bus (five chambers once built off a contract they never received). `send` and `ask` now reject any unknown top-level parameter with `ok:false` naming the offending key, and `cc`/`bcc` get a targeted "fan-out is `to` as an array" hint. Absent/empty args and every documented parameter still work unchanged. These are the first two tools of the surface (where the mistake bites hardest); the shared strict-decode helper is ready to extend to the rest once each tool's input struct is confirmed to cover its schema.

- **The #761 delivery gate no longer refuses live codex chambers** (#761) — the first form of the gate accepted only a `claude --resume <name>` cmdline or a wrapper-injected `TMUX_TELL_SESSION_ID`. A live **codex** chamber has neither: its argv is `codex … resume` (positional, so no `--resume` to parse), and a chamber restarted outside `chamber-codex.sh` carries no session-id env. Such a pane presented exactly like a bare shell with a stale title and was blocked — a denial of service against a working chamber, observed against `lookout` on 2026-07-20. The gate now keys on the hazard's actual mechanism instead: **paste-and-enter executes the body as shell commands only when the pane's foreground process is an interactive shell**, so it asks "would a paste execute as commands?" rather than "which adapter is this?". Adapter-neutral by construction, one fewer signal to keep in sync per adapter, and the bare-shell exploit stays blocked (both directions mutation-verified). Renamed `PaneHostsLiveClaude` → `PaneAcceptsPaste` to match what it actually decides. Still fails closed when the pane's command cannot be read, and still ignores tmux title/window-name. Panes sitting in an adapter modal are accepted here — whether a chamber can *act* on a delivery is #719, not #761.

### Removed

None.

### Deprecated

None.

### Upgrade

None.

## [0.31.0] — 2026-07-20

### Added

- **strings**: reframe 'bus'-as-category in user-facing strings (Refs #744) (#752)

### Changed

None.

### Fixed

- **CI now fires on the rolling release PR** (#769) — the release-toolkit pin was stuck at `v0.20.0`, which predates the upstream fix (`v0.26.0`) that unsets the `actions/checkout`-persisted URL-scoped credential before pushing `release-prep/rolling`. Without that unset, the bot's PAT header lost git's precedence battle to the persisted one, so the rolling push went out under the synthetic `forgejo-actions` system token — and Forgejo's anti-recursion safeguard suppresses workflow triggering for system-token events. Net effect: **zero** runs on the rolling PR, so its required `test / lint + build + test (pull_request)` check never appeared and the release cut could not merge. All three pinned release-toolkit workflows (`reusable-release`, `reusable-manifest-check`, `reusable-changelog-fragment-check`) move to `v0.32.0` in lockstep; input interfaces and job/secret shapes verified identical, and `publish_mode` is passed explicitly so the upstream default flip (`immediate` → `draft`) does not apply.


- **deploy**: sudo the relocated /usr/local/sbin wrapper path (post #190/#191/#198)

### Removed

None.

### Deprecated

None.

### Upgrade

None.

### Security

- **Unregister a chamber whose auto-restart relaunch fails** (#761) — when an `auto_restart` respawn's `relaunch_cmd` types successfully into the post-`/exit` shell but starts no chamber (e.g. a bare basename not on the mailman's `systemd --user` PATH), the pane is left a bare shell. The agent was previously kept registered, so the mailman kept delivering bus messages into that shell (each line executed as a command). The respawn pathway now confirms the chamber actually came back via the ground-truth liveness signal — a resolvable `TMUX_TELL_SESSION_ID` in the pane's process tree (inject-at-fork, absent in any bare shell) — rather than the spoofable `AgentState` idle read, and **unregisters** the agent when it did not, closing the scheduled paste-to-bash exposure. First of two #761 fixes (this closes the *scheduled* exposure; the delivery-path liveness gate closes the class).

- **Never paste into a bare shell, however its tmux title reads** (#761) — the delivery path resolved a target pane via cmdline → tmux **title** → window-name, and the title/window sources are stale metadata that outlive a dead adapter. A pane whose claude had exited but whose title still carried the chamber name therefore resolved as that chamber and received `paste-and-enter`, executing every line of the bus message as a shell command. The existing #626 bare-shell block could not see this: it fires only when the pane resolves to *no* agent, which a stale title defeats. Delivery on the non-session path now requires a **live-process signal** in the target pane — a running `claude --resume`, or a wrapper-injected `TMUX_TELL_SESSION_ID` — and blocks otherwise, as a safety invariant that bypasses `--drift-soft-fail` (like the #626 block). The gate is deliberately agent-agnostic ("live claude or bare shell?"); agent attribution remains the drift check's job, so a genuine drift onto a live wrong-agent pane stays governed by `--drift-soft-fail` policy. Refusals are counted by the new `tmux_tell_delivery_refused_liveness_total{agent,reason}` metric. Second of two #761 fixes (the first unregisters a chamber whose auto-restart relaunch fails); together they close the paste-to-bash class.

## [0.30.0] — 2026-07-09

### Added

- **Auto-restart a chamber that exits after a tmux-tell-triggered `/compact`** (#730): opt-in per chamber via `register --auto-restart` or `set-auto-restart on` (default off). When a control-verb `/compact` the substrate delivered leads the chamber to exit to a bare shell (the post-compact bailout shape), the mailman detects the adapter is gone — `pane_current_command` reads as a shell, an adapter-agnostic signal that needs no host-PS1 parsing — and relaunches it via the registered `relaunch_cmd`, sharing the repaired #285 restart primitive. Operator-initiated `/exit` never flows through a control row, so it is left untouched (the natural exit *is* the escape hatch; no extra machinery). The relaunch command is a verbatim string the substrate stays indifferent to (`chamber-claude.sh Bosun` today → `claude --resume Bosun` once the wrapper is deprecated). Note: only the `claude` and `codex` adapter binaries exist — `aichat` is a discover-heuristic, not an adapter.

### Fixed

- **Post-shrink chamber respawn no longer strands a bare shell** (#285): the bounded respawn restarted panes with `tmux respawn-pane -k` (no command), which re-runs `pane_start_command` — under tmux-resurrect that is the resurrect restore (`cat …; exec -l /bin/bash`), i.e. a **bare shell**, never the chamber. Every non-skipped respawn therefore timed out waiting for an adapter that never came back (empirically: Bosun — the only chamber with `respawn_after_shrinks>0` — bailed to a shell on 2026-07-06 and 2026-07-09). The retired `respawn-pane -k` is replaced by a `send-keys <relaunch_cmd>` into the post-exit bare shell: the substrate cannot infer the launch command, so it is now registered per chamber via `register --relaunch-cmd '<cmd>'` or `set-relaunch-cmd`. A threshold fire with no registered `relaunch_cmd` logs and skips rather than exiting a chamber it cannot restart, and the exit-to-bare-shell is now positively observed (`pane_current_command`) before the relaunch send-keys instead of blind-slept.

- **respawn**: retire respawn-pane -k for send-keys relaunch; add #730 auto-restart co-trigger (#731)

## [0.29.0] — 2026-07-01

### Added

- Add explicit send-response receipts so CLI and MCP callers can distinguish enqueue acceptance from dispatch and paste-confirmation evidence (#614).


- **send**: expose substrate-layer receipt

### Changed

- **One-pane-one-identity is now schema-enforced** (#595): the `agents` table carries a `UNIQUE(pane_id)` index, so any code path that writes a duplicate pane binding (bypassing the register-time clear) fails at the DB layer instead of drifting silently. Pane-less dormant rows are unaffected — multiple NULL `pane_id`s coexist by design. No action needed: a legacy DB carrying a pre-existing duplicate is healed automatically on first start (the displaced rows are released to dormant/pane-less).

CONTRIBUTING.md §Release-cuts rewritten for the toolkit flow (push → rolling PR → merge → publish); fragment-brevity rule added; Cold-Read prompt moved to BookStack. Closes #628.

- **The `tmux-tell_control` self-compaction verb is now `compact`, not `sleep`** (#646): the bus verb for the `/compact` mechanism was renamed for substrate-honesty — the verb now equals the primitive it emits, dropping the anthropomorphic `sleep` framing (agents context-reset, they don't biologically rest). No action required: `sleep` keeps working as a deprecated alias through v1.0 — it resolves to the unchanged `/compact`, carries a `deprecated` field in the response, and logs a greppable `WARN deprecated_control_macro`. Prefer `compact` in new usage: `control(command=compact)` (MCP) and `--command compact` (CLI), plus `resume_with` on a self-`compact`.

docs/grafana bus-traffic dashboard broadened its 6 Loki selectors to match both claude and codex mailman services (`tmux-tell-(claude|codex)-mailman@…`), so codex chambers (carpenter, lookout) surface alongside claude chambers in the recipient/sender/bytes/warning/tail panels — closes the codex-mailman blindspot observed on the alcatraz-infra#101 dashboard provisioning (#678).

### Fixed

healthscan probes now route to the agent's actual mailman unit instead of the hardcoded claude prefix (#708). `internal/healthscan.Scanner` gained an optional `Resolve func(name) string` field; the `health` + `status --today` CLIs inject a resolver that reads each agent's persisted provider (#448) and picks the `tmux-tell-codex-mailman@…` prefix for codex chambers (provider=openai), falling back to claude otherwise. Codex chambers (carpenter, lookout) previously showed as silent (`CrashCount=0` + zero journal lines) even when unhealthy, because the scanner queried a non-existent claude unit. Docs: CONTRIBUTING.md pre-flight updated to the per-chamber-clone reality (`/srv/claude/<chamber>/tmux-tell/`) — the shared `/srv/tmux-msg/` checkout was retired when chambers migrated (#434 SUPERSEDED-BY-EVOLUTION).

### Internal

- **provider**: shared provider-constant enumerator (#600)

## [0.28.0] — 2026-07-01

### Added

- **`set-session-id` — a side-effect-free session-id backfill** (#644): new CLI subcommand `set-session-id --name <chamber> --session-id <UUID>` and MCP method `tmux-tell.set_session_id` write ONLY the `session_id` column for a target chamber, without the `attention_state` (#224) and `stuck_reason` (#298) clears `register` performs. Lets an orchestrator populate a stale chamber's session id **on-behalf** — e.g. for #626 Phase 3 migration — without erasing its real signals (a pane at `awaiting_operator`, a parked mailman). The CLI self-discovers the id from the target pane's process tree when `--session-id` is omitted; the MCP surface requires an explicit id.

### Changed

- **Session-id discovery is now uniform across adapters** (#643): every adapter reads a single adapter-neutral `TMUX_TELL_SESSION_ID` env var, and Claude's former native `CLAUDE_CODE_SESSION_ID` self-discovery is dropped. **Requires the launch wrapper to inject the var** (alcatraz-infra#105); existing Claude chambers acquire it on their next wrapper launch. A raw non-wrapper `claude --resume` launch resolves via the name-based fallback, as before.

- **Codex delivery verify is now load-adaptive** (#674): the post-Enter verify loop reads its existing per-poll frame-delta to hold the resubmit Enter until the pane settles and to keep polling while a paste is still mid-ingest, so a heavy paste submits within its own mailman cycle instead of deferring to the next visit. Codex-specific; Claude unaffected. The load-reliability property is confirmed by post-deploy observation under real codex load, not point-in-time tests.

### Fixed

- **Codex active turns no longer false-classify as `Idle`** (#590): the pane-state classifier now matches codex's persistent `◦ Working` status row before the frame-change and cursor logic, so a slow-changing busy frame is no longer read as paste-safe idle. Codex-specific; Claude unaffected.

- **Idle codex panes with no ghost-text no longer misclassify as `StateUnknown`** (#690): the empty-composer prompt-sentinel match now tolerates `capture-pane`'s stripped trailing space, so a genuinely-idle pane is read as paste-safe instead of the mailman deferring all inbound delivery. Codex-specific; Claude unaffected.

- **The load-adaptive verify loop no longer panics on an empty retry schedule** (#695): `SetRetrySchedule([])` no longer drives an out-of-range index into #674's extension. Unreachable in production (the schedule is only ever set from `DeriveRetrySchedule`, always non-empty); guards a self-introduced regression from #674.

## [0.27.0] — 2026-07-01

### Added

Bounded post-shrink chamber respawn (#285, PR1): the mailman can now proactively restart a chamber's process after N counted context-shrink events, releasing the heap `/compact` and `/clear` can't. This complements the memory-cap wrapper's host-protection (alcatraz-infra#50) with a *graceful* lever — a clean `/exit` + `respawn-pane -k` (original cmdline, so the memory-cap wrapper is preserved) on the chamber's own idle cadence, instead of an abrupt OOM-kill and a manual relaunch. Opt-in and disabled by default: set the per-chamber threshold with `set-respawn-after-shrinks --name <chamber> <N>` (0 = off; the running mailman picks up the change next cycle, no restart). This first cut counts a bus-delivered `/clear` as the shrink trigger; the respawn re-establishes session identity (#626) and threads through the #227 deferred-delivery flow so nothing lands on the dying process. Self-compact detection (PostCompact hook + transcript polling) is a tracked follow-up.

`TMUX_TELL_DEBUG` env var (#681): set it to any non-empty value to turn on verbose debug logging (to stderr) on the substrate's diagnostics-heavy paths; empty or unset keeps them quiet. The first consumer is `ping`'s evidence-gather (#365 nit2) — behind an UNREACHABLE ping, each best-effort probe that drops an error (agent lookup, queue depth, state resolve) now logs a line under the gate instead of degrading silently to a zero value. Scope is deliberately narrow (only genuinely-diagnostic paths gate on it, not every dropped error); the gate is the `internal/debug.Enabled()` helper and is documented in `docs/reference.md` (§ Debugging) and `docs/agent-manual.md`.


- **respawn**: self-compact detection via post-compaction hook (#285 PR2)
- **respawn**: bounded post-shrink chamber respawn, bus-clear trigger (#285 PR1)
- **debug**: TMUX_TELL_DEBUG gate + ping evidence-gather first consumer (#681, #365)

### Changed

Self-compact detection for bounded post-shrink respawn (#285): a chamber's own `/compact` (auto or manual) now feeds the respawn counter, not just a bus-delivered `/clear`. Wire your adapter's post-compaction hook — Claude Code's `PostCompact` or Codex's `[[hooks.PostCompact]]` (matcher `manual|auto`) — to run `tmux-tell-<adapter> note-compact`. That helper records a self-compact signal for the calling chamber; the mailman counts it on its self-observation pass and stays the sole writer of the counter (the hook only ever writes the signal, so it can't race the count). Opt-in per chamber, still disabled by default (respawn threshold 0). Adapter classes without hook infrastructure are tracked as follow-up #685.

`doctor` now parses its flags with the standard `flag` package like every other subcommand (#373), replacing a hand-rolled `--format` loop — a consistency fix (its `--format` handling, space/`=` forms, and unknown-flag/argument rejection already worked). The one observable change: `doctor --format` with a *missing* value now errors instead of silently defaulting to `text`, and `-h`/`--help` prints the standard flag usage. Separately, the `/proc`-derived DB-binding report (shown by `doctor` and `whoami db`) no longer conflates "couldn't read `/proc/<pid>/fd`" (a permission denial or an exited-mid-walk race) with "no `.db` handle open": an unreadable fd directory now surfaces as `could not read /proc/<pid>/fd: <err>` so the operator sees the binding is *unknown* rather than assuming the process has no DB open.

`install.sh` now defaults to a **user-space install** that needs no root (#636): the binary goes to `~/.local/bin/tmux-tell-<adapter>` owned by you, the systemd template to `~/.config/systemd/user/`, and nothing is root-owned — so you can clone the repo and `./install.sh` to evaluate the tool without granting `sudo` to an unaudited binary. The historical root install (binary root-owned under `/usr/local/bin`, on the system `PATH`) is now opt-in via `./install.sh --system`; that mode is byte-for-byte the old behavior. As part of the user-space default the installer now rewrites the systemd unit's `ExecStart` to the actual install prefix (the shipped template hardcodes `/usr/local/bin`, so a non-default prefix previously produced a unit pointing at a missing binary), and `loginctl enable-linger` is best-effort in user mode (the bus works for the current session; re-run with `sudo` for boot-persistence). Reverting a user-space install is a plain `rm` of the user binary + template (documented in the README). The alcatraz deploy chain (`make install`, the deploy workflow) pins `--system` to preserve the existing system-wide behavior. `uninstall.sh` still targets `--system` installs; mirroring the user-space default is tracked as #671.

`uninstall.sh` now mirrors `install.sh`'s mode split (#671, the companion to #636): a bare `./uninstall.sh` is a **user-space uninstall** that needs no root (removes the binary + template from `~/.local`), and `sudo ./uninstall.sh --system` undoes a root install under `/usr/local`. It also fixes a pre-existing rename gap — the script targeted the legacy `claude-msg` binary and `claude-mailman@` template, leaving the canonical `tmux-tell-<adapter>` binary and `tmux-tell-<adapter>-mailman@` template behind; it now removes the canonical artifacts plus their `tmux-msg-<adapter>` / `claude-msg` deprecation aliases (a `-L` check catches a dangling alias symlink too). A new `--adapter=NAME` flag (claude default, or codex) selects which adapter to remove, and the `--system`/user-space split keys the PREFIX default, the EUID guard (user-mode rejects root; `--system` requires it), and the `systemctl --user` privilege-drop — exactly as `install.sh` does. Reverting a user-space install by hand (`rm ~/.local/bin/tmux-tell-*` + the template) remains documented in the README as the no-script path.

### Fixed

Bus messages to codex chambers no longer stack as unsubmitted text in the composer when codex is under load (#610). The mailman delivers via `paste-and-enter`; under high context/output load codex is still ingesting and collapsing a large paste (`[Pasted Content …]`) when the submit-Enter fires, so the per-delivery verify budget exhausts with the paste still unsubmitted. The **next** delivery then pasted on top of it — the #616 pre-paste race check is cursor-anchored and can't see a stuck collapsed paste (codex parks the cursor on an empty sub-line so the input row reads "cleared"), so it was scoped to operator drafts and left the collapse marker to the #401 resubmit machinery, which under load runs out of budget. Messages accumulated into one corrupted ~15-line composer that the operator had to submit by hand. The pre-paste check now also detects a stuck collapsed paste (the adapter's `PasteCollapseMarker` in the bottom-most input block): rather than paste onto it, the mailman fires one resubmit Enter to drain it — extending the #401 resubmit across mailman cycles, not just within one delivery's budget — and reverts the current message to queued for a later cycle. Stacking/corruption becomes clean serialization, and the stuck paste drains without the operator as the backstop. Codex-specific by config (Claude has no collapse marker, so it is unaffected). Reduces the upstream cause of #609 (a stuck composer keeps the prompt row non-empty, so the classifier reads `unknown` and the mailman defers all delivery — fewer stuck composers, fewer dark chambers). The deeper load-adaptive submit-reliability work (stability-gated resubmit, load-scaled budget) is tracked separately as a follow-up.

## [0.26.0] — 2026-06-30

### Added

Documentation now reflects that the **Codex adapter (`tmux-tell-codex`) is a full paste-and-Enter delivery peer**, not just a hook-context recipient: the README names both the Claude and Codex adapters (and `--adapter=codex` at install time), and the asciinema-capture F6 finding gets a Codex sibling note pointing at the per-adapter `PaneProfile`. The paste-delivery capability itself shipped incrementally (#322 sentinel + cursor model, #360 paste-and-enter default, #401 two-Enter resubmit, #533 footer normalization); this closes the docs gap that completed the #278 Codex-paste arc.

Bus-mediated `clear` now requires a `--for-task` / `for_task` target-task label (e.g. `tmux-tell#286`) and synthesises an atomic `/clear` + `/rename "<Chamber> <task>"` pair — clearing the recipient's session and then relabelling the fresh session to its dispatch-time task identity (#286). This keeps the chamber's persistent name free so a later `claude --resume <Chamber>` resolves unambiguously instead of colliding with the orphaned same-named session a bare `/clear` leaves behind. The label is constrained (single line, starts alphanumeric, ≤80 chars of `[A-Za-z0-9 #/._-]`) so nothing a caller types can smuggle a second pasted command; `for_task` on any command other than `clear` is rejected fail-loud, and `clear` without it is rejected (forward-only — the bosun/qm→pilot edges are updated in lockstep, no deprecation cycle). The post-`/compact` settle-gate now also covers `/clear`, so the follow-up `/rename` lands in the settled new session rather than being swallowed mid-reset.

Remote MCP mode (#310): set `$TMUX_TELL_REMOTE_HOST=[user@]host[:port]` (default port 7777) and the MCP server forwards every tool call back to the originating bus's `tmux-tell-claude` over a reverse-SSH tunnel instead of opening a local store — closing the return path for a Claude session you've SSH'd into from your local tmux. It's an explicit opt-in deviation from the MCP-and-DB-share-a-machine default: without the env var the MCP behaves as a local standalone, and remote mode is never inferred. One universal forwarder mirrors the full tool surface and re-runs the actual handler on the originating host (via the hidden `__remote-mcp-recv` receiver), so results are identical to a local call with no per-tool translation — pane-introspection (`agents`/`whoami`/`agent_state`) naturally reports the originating host's tmux, which is what a remote participant wants. Identity is the remote session's tmux session name (`#S`, which Claude/codex set to the chamber name) or an explicit `$TMUX_AGENT_NAME`; with neither resolvable the server fails loud at startup, and the resolved identity must be a single shell-safe token (it crosses the originating host's login shell via ssh, so whitespace or shell metacharacters are rejected up front rather than truncating or injecting at forward time). SSH failures are fail-loud per tool call, never silent. See `docs/reference.md` § "Remote MCP via reverse-SSH". Cross-host bus federation remains out of scope.

The agent manual's self-`/compact` section now spells out *why* the atomic `sleep` + `resume_with` verb is preferred over filing a hand-off and then hand-typing `/compact`: the two-step path has a stall-window (hand-off staged, reset never fired — the "stalled at the execution seam" pattern), and the atomic verb collapses both into one call so nothing is left half-done. This is the discipline framing #615 asked for; the underlying atomic mechanism (a `/compact` row + a deferred `resume_with` row inserted together via `InsertMessagePair`) already shipped and is hardened by the #622 stability-gate.

The mailman now **auto-resumes a chamber after a transient rate-limit** (#618): when the #448 self-observe probe sees `StateRateLimited`, it waits out the cooldown (banner `Retry-After` hint or the #613 exponential backoff, plus #543 jitter) then pastes `continue` to resume the interrupted turn — the prompt the operator typed by hand before. It rides the existing self-observe cadence (like #621's metabolism auto-clear), so it fires regardless of whether a bus message is queued; the probe loop is the verify-and-retry, ending the episode once the chamber leaves rate-limited. Bounded by `--rate-limit-resume-max-attempts` (default 5) before giving up and leaving the chamber for the operator. Only the #504 transient throttle is resumed — `StateUsageLimited` (#540 hard quota park) is left alone. Default-on with no don't-fight-upstream guard (no adapter auto-resumes natively today); `--rate-limit-resume-disabled` is the escape hatch. New counter `tmux_tell_rate_limit_resume_total{outcome,agent,provider}` (`attempt` / `recovered` / `gave_up`). Detection rides the existing `RateLimitPattern` substrate; the empirical Claude/Codex pane patterns remain a separate forcing-function-gated capture (#504/#540).

First-class **metabolism** — a chamber's self-reported, intentional context-throughput state, the layer-3 axis that complements the auto-observed `agent_state` probe and the operator-flag `attention_state`. Three states the pane-observer cannot infer: `warming` (just resumed, not yet at full throughput), `saturating` (context-load approaching the `/compact`-need), `compact-pending` (intent-to-`/compact` stated but not yet fired). A chamber self-reports via `tmux-tell.set_metabolism` (MCP) or `tmux-tell-claude set-metabolism <value>` / `--clear` (CLI) — **self-only**: the call resolves the caller's own identity and exposes no target, so a chamber can only set its own metabolism (a third-party write would clobber the target's real signal). The self-report is advisory (it never gates delivery) and surfaces alongside the observed state in `agent_state`, plus a `METABOLISM` column in `agents`. `compact-pending` auto-clears once the mailman observes the chamber actually `at-rest-in-compaction` (observed-truth supersedes the redundant self-report). Emoji legend (composes with #620): 🌱 warming / 🌡️ saturating / 💤 compact-pending.

### Fixed

`track --watch` now exits cleanly (status 0) when its `--timeout` elapses, instead of occasionally returning `exitInternal` (70) with a `context deadline exceeded` error (#281). The watch loop's store read could observe the loop's own timed-out context as a `DeadlineExceeded` failure before the select reached its `ctx.Done()` branch; that self-cancellation is now recognized as the clean exit path. This was the production race behind the `-race`-only `TestRunTrackWatch_TimeoutExits` flake; the test is also re-anchored on `context.WithTimeout`'s deterministic deadline (a floor + a generous jitter-immune ceiling) instead of a tight wall-clock bound that host load could blow past.

- **ci**: re-pin release-toolkit v0.18.0 → v0.20.0-rc.2

## [0.25.0] — 2026-06-30

### Added

Rate-limit observability: a cumulative `tmux_tell_rate_limit_total{cause,agent,provider}` Prometheus counter and a structured `rate_limit_event` Loki log line, both emitted once per rate-limit episode at the first-detection transition. `cause` is derived from the detected pane state — `overloaded` (transient throttle, #504) vs `quota_exceeded` (park-until-reset hard-stop, #540). The Loki event carries `retry_after_seconds` with a `retry_after_source` (`banner` vs `backoff`) disclosure and the matched `banner_excerpt`. The counter is the cumulative complement to the existing live `tmux_tell_chamber_rate_limited` / `usage_limited` gauges, giving `rate()` a series to differentiate. This is pane-observation, not HTTP instrumentation: there is no status code or response body — tmux-tell matches the configured regex against the rendered TUI banner.

The agent manual now documents the self-sleep verb in its "Surviving your own lifecycle" section: `tmux-tell.control` with `command=sleep`, `to: <your-own-name>`, and a `resume_with` continuation. The reference and glossary already covered it, but a chamber deciding to reset its own context didn't reach for it — it reached for a send-by-convention bus message that never fires the `/compact` or stages the wake-context. The manual now points to the dedicated mechanism, closing the chamber-facing discoverability gap.

Documented the `🔕` no-reply marker's semantic explicitly in the reference's message-rendering section and the agent manual: it is a sender-side expectation signal ("I don't need a reply from you"), not a state-claim that anyone is at-rest. This preempts the misreading of a sender's `🔕` as "they're resting / don't disturb," which inverts the meaning — the marker releases the recipient from reply-pressure, it doesn't impose rest or withdraw the sender.

- **metrics**: rate-limit observability — counter + structured Loki events (#613)

### Fixed

- **changelog**: rename .documentation.md → .added.md (#655 fragments)

## [0.24.1] — 2026-06-30

### Fixed

Operator keystrokes landing in the narrow window between the mailman's pre-paste safety probe and the paste no longer prepend to the delivered message. `paste-buffer` inserts at the cursor, so a draft the operator started typing in that window would be pasted onto — submitting `<operator text><message>` as one corrupted message — and the post-Enter verify (which keys on the input row CLEARING) couldn't tell the corrupted submit from a clean one, so it confirmed the bad delivery silently. Delivery now re-checks the input row one last time immediately before pasting, cursor-anchored (the same `#336` signal the verify uses, so it is robust to codex's placeholder ghost-text — the cursor stays at the prompt sentinel for an empty composer and only moves past it for real typing). When the operator has content there, the paste is aborted before it happens and the message reverts to queued for a later cycle, leaving the operator's draft untouched — the same revert-and-wait the pre-paste probe already does for content present at probe time. This shrinks the race window to the gap between that final check and the paste rather than closing it entirely (tmux has no input lock), but that residual is microseconds versus the previous multi-millisecond window. Out of scope: a stuck codex `[Pasted Content]` collapse marker is a different signal handled by the `#401` resubmit machinery, not this check.

Post-`/compact` follow-up delivery no longer races the compaction settle window. The mailman held the next row for a fixed `PostCompactPause` (120s) after delivering a `/compact` control, but `/compact` time scales with context size — a large one outlasts the fixed timer, so the follow-up (e.g. a `sleep`+`resume_with` continuation) pasted mid-settle and the context-swap swallowed it, while the input-cleared verify false-positived it as delivered (silent loss). The fixed timer is now an adaptive **stability-gate**: after `/compact`, the mailman polls until the pane reads stably idle (compaction marker absent **and** prompt-ready, for a short debounce) before delivering the next row, with `PostCompactPause` as a ceiling rather than a target — faster than the fixed wait in the common case, correct past 120s. Adapter-neutral: for codex (no compaction marker) the gate degrades to prompt-ready + debounce. A cheap secondary guard also stops `deliverySubmitted` from accepting a cleared input row that is concurrent with a visible compaction frame (the compaction UI keeps the prompt sentinel, so the row can read "empty" mid-`/compact`). The stably-idle primitive is the shared substrate #616 also builds on. Depends on #647 (compaction-marker detection that doesn't false-positive on transcript text).

- **deliver**: close the operator-keystroke prepend race before paste (#616)
- **serve**: adaptive post-/compact stability-gate for swallowed follow-ups (#622)

## [0.24.0] — 2026-06-30

### Added

Intrinsic session-id routing (#626 Phase 1b). `register` now self-discovers the Claude session id from the registering pane's process environment and stores it on the agent row, and the mailman uses it as the **primary, exact** delivery-resolution key: a message addressed to an agent resolves the pane hosting that exact session, which cannot mis-route to a different agent the way the fuzzy `claude --resume <name>` argv/title match can. When the session id resolves a pane, the name-based drift-check is skipped (the session-id match is a stronger liveness guarantee). Resolution falls back to the existing name path — with a deprecation log — when there is no stored session id (legacy registrations, #626 AC6) or the stored id resolves nowhere (a re-resumed same-name session is still reachable by name; a truly gone session is blocked by the Phase-1a bare-shell guard). An explicit `register --session-id` override is available. Userspace-only; the codex/aichat session-id sources land in a later phase.

Session-id discovery now recognizes an adapter-neutral env var, `TMUX_TELL_SESSION_ID`, in addition to Claude's native `CLAUDE_CODE_SESSION_ID` (#626 Phase 2). CLIs with no native session identity (codex, aichat) have their launch wrapper mint a session id and inject it under this name; the delivery-time discover walk reads it exactly as it reads Claude's native var, so session-as-addressee routing works uniformly across adapters. The two vars are checked in priority order (native first); a pane hosts one CLI, so in practice only one is ever set. This change is **additive and dormant** — it only recognizes the neutral var; the wrappers that populate it land separately (the receiver ships before the activator), and the Claude native path is unchanged.

### Fixed

Bare-shell delivery is now blocked (#626 Phase 1a). When a chamber's registered pane has outlived its session and hosts a bare shell, the mailman no longer pastes the message body into it — which would execute the text as a shell command. The pre-paste drift-check now handles the "no recognizable session in the registered pane" case (`running==""`): it looks the addressed agent up across all panes, reroutes + heals the registry if the session relocated, and otherwise fails the delivery with `no_live_session` instead of pasting. The block is **unconditional** — it holds even under `--drift-soft-fail` (which governs the distinct deliver-to-wrong-agent policy, not this safety invariant). First slice of the session-as-addressee reframe.

`TestServe_ProviderCap_DefersAtCap` no longer data-races under `go test -race` (#637). The background-serve test helpers (`runServeInBackground`/`runServeInBackgroundOpts`) handed the mailman goroutine's logger and the test a shared plain `*bytes.Buffer`; the provider-cap test polls `logbuf.String()` mid-run (via `waitFor`) while the goroutine is still writing, which the race detector flagged. The helpers now use a small mutex-synchronized `syncBuffer` (locked `Write` + `String`). CI stays green either way (it runs without `-race`), but the pre-push `-race` gate — house discipline for every contributor — was red on clean `main`; this clears it. Sibling to the `-race`-only timing flakes tracked separately in #281.

Compaction detection no longer false-positives on transcript text. `AgentState`'s `StateAtRestInCompaction` check matched `CompactionMarker` (`"Compacting conversation…"`) as a bare whole-pane substring, so a chamber that merely *wrote* the phrase in a message — e.g. one working on the compaction-delivery code itself — was misread as mid-`/compact`. Because that state is paste-unsafe, the mailman then deferred **all** inbound delivery to that pane (reproduced live: an Engineer ratification sat `queued` and a Bosun ack wedged in `delivering`, with both Engineer and Bosun panes simultaneously false-positived). The match (`capturedLiveCompaction`) now requires the live UI's elapsed-timer parenthetical (`Compacting conversation… (7s …)`), which survives the spinner-glyph animation and which prose quotes of the bare phrase lack — the same structural-uniqueness discipline `AwaitingOperatorMarker` already uses. Prerequisite for the #622 stability-gate, which keys on marker-absence.

- **tmuxio**: require live-timer parenthetical for compaction detection (#647)
- **serve**: bare-shell block must cover lookup-error + ambiguous too (#626 Phase 1a; Surveyor review 3287)
- **serve**: block bare-shell paste when no live session hosts the addressee (#626 Phase 1a)

## [0.23.0] — 2026-06-29

### Changed

Release-cut machinery now consumes [`frankenbit/release-toolkit`](https://git.frankenbit.de/frankenbit/release-toolkit) (`reusable-release.yml` + `reusable-manifest-check.yml` at `@v0.18.0`) instead of the hand-rolled in-repo workflows (#617). Cuts are now push-triggered: a release-relevant push to `main` opens or updates a rolling release-prep PR, and merging it cuts the release. `publish_mode: draft` preserves the existing operator-Publish gate -- the cut creates a draft release; clicking Publish fires `release: published` and chains `deploy.yml` onto alcatraz-host unchanged. `workflow_dispatch` is retained as an emergency-cut fallback. The `changelog.d/<issue>.<type>.md` fragment format, the pre-1.0 minor-carries-breaking cadence, and the README `--version`-pin sync (now a release-toolkit post_bump_hook) all carry over intact.

Added `workflow_dispatch:` trigger to `.forgejo/workflows/test.yml` so an operator can manually re-run the lint+build+test job from the Forgejo Actions UI. Catches the class of failure where the automatic `pull_request` or `push` trigger doesn't fire — most notably when release-toolkit's release-bot pushes a `chore(release): prepare vX.Y.Z` commit to `release-prep/rolling` using its system token, which doesn't trigger downstream workflows (anti-recursion safeguard same as GitHub Actions' GITHUB_TOKEN rule). v0.23.0's rolling PR (#630) hit exactly this on the first toolkit-driven cut.

### Fixed

Capped `--workers=4` on all three remaining `gremlins-*` jobs in
`mutation.yml` (`render`, `store`, `tmuxio`). The `gremlins-tmuxio`
job peaked at 9.7 GB on 2026-06-28 ~05:00 UTC and triggered a
systemd-oomd cascade that crashed alcatraz (3.5h offline). Same
defense-in-depth shape that `gremlins-cli` already had per the prior
characterisation run. Render + store haven't OOM'd historically but
the precautionary cap is free.

Extended the `check-changelog-placement` skip pattern in `.forgejo/workflows/test.yml` to cover `release-prep/rolling` — release-toolkit's auto-opened rolling PR branch name. The previous regex only matched `i/v[0-9]*` (manual-cut convention) and `release-prep/v[0-9]*` (v0.22.0-era release.yml bot branch); release-toolkit (adopted in v0.23.0 via #617) uses the literal branch name `release-prep/rolling`, which wasn't matched, so the placement check would fail on every rolling PR claiming the legitimate cut additions to `## [X.Y.Z]` were rebase-past-cut injections. Caught empirically on the first toolkit-driven cut (#630).

## [0.22.0] — 2026-06-20

The release that stops the fleet tripping over itself. v0.21.0 taught the bus to
ride out rate limits and wake up fast; v0.22.0 makes that waiting *polite*, keeps
messages to Codex chambers landing cleanly, and helps a busy fleet keep its own
identities straight — the kind of release you feel as fewer small things going
wrong.

Headlines:

- **The rate-limit handling from v0.21.0, finished**
  ([#543](https://git.frankenbit.de/frankenbit/tmux-tell/issues/543),
  [#558](https://git.frankenbit.de/frankenbit/tmux-tell/issues/558),
  [#573](https://git.frankenbit.de/frankenbit/tmux-tell/issues/573)). Building on the
  rate-limit detection you set up last release, the bus now rides a limit out more
  gracefully: chambers that get rate-limited wake on a staggered, priority-biased
  schedule instead of all retrying on the same tick and re-tripping the provider; a
  fan-out to many chambers at once spaces its own sends so a broadcast doesn't
  rate-limit *itself*
  ([#580](https://git.frankenbit.de/frankenbit/tmux-tell/issues/580)); and when you
  know a flagged limit is a false alarm, `send --force-rate-limited` — and the same on
  `control` — pushes the message through anyway.
- **Messages to Codex chambers land cleanly**
  ([#412](https://git.frankenbit.de/frankenbit/tmux-tell/issues/412),
  [#420](https://git.frankenbit.de/frankenbit/tmux-tell/issues/420)). Codex panes
  accept messages more slowly than Claude ones, so a burst used to overflow the queue
  and get rejected — they now get a deeper queue that absorbs the burst instead of
  dropping it. Control commands a Codex pane can't run are skipped instead of pasted in
  as stray text, and a stubborn "stuck delivery" case is documented as what it really
  was — a stale deploy, not a delivery bug
  ([#414](https://git.frankenbit.de/frankenbit/tmux-tell/issues/414)).
- **The fleet keeps its own identities straight**
  ([#556](https://git.frankenbit.de/frankenbit/tmux-tell/issues/556),
  [#549](https://git.frankenbit.de/frankenbit/tmux-tell/issues/549)). A chamber can set
  its own pane display name, so a renamed or forked session shows the right title; the
  `agents` listing now warns when two agents claim the same pane
  ([#565](https://git.frankenbit.de/frankenbit/tmux-tell/issues/565)); re-registering a
  pane under a new name cleanly replaces the old binding instead of leaving a ghost;
  and registering no longer quietly reassigns a pane out from under whoever holds it
  ([#403](https://git.frankenbit.de/frankenbit/tmux-tell/issues/403)).
- **A quieter idle bus**
  ([#550](https://git.frankenbit.de/frankenbit/tmux-tell/issues/550)). Now that
  delivery rides a sub-second doorbell, an idle mailman polls 8× less often — every 2s
  instead of every 250ms — so a quiet fleet costs less while staying just as
  responsive.

Under the hood, the release also documents how to amend a release after it's
published ([#472](https://git.frankenbit.de/frankenbit/tmux-tell/issues/472)) and
codifies how chambers resolve crossed messages
([#470](https://git.frankenbit.de/frankenbit/tmux-tell/issues/470)).

### Added


- **`register --keep-pane`** (#403). New flag for acting-on-behalf scenarios: updates
  non-pane fields (delivery_mode, alias, etc.) **without touching the stored `pane_id`**.
  Intended for operator or broker calls where the registering chamber is not the
  registered pane (e.g. QM flipping Lookout's delivery_mode). Mutually exclusive with
  `--pane`.

- **Chamber-asserted pane display names** (#556). A chamber can now assert its
  own tmux pane title on demand via the new `tmux-tell.set_pane_name(name)` MCP
  tool, or the matching `set-pane-name <name>` CLI subcommand (both adapters).
  This covers the in-session case the launch wrapper can't see: when a codex
  session is renamed or switched in-process (`resume` / `fork`), the chamber
  re-asserts its display name and the pane title follows. Resolves the caller's
  pane via the same `$TMUX_PANE` / `$TMUX_AGENT_NAME` path as `whoami` (so it
  works for codex MCP children that don't inherit `$TMUX_PANE`); multi-word names
  ("Master Bosun") are preserved. The chamber-launch title remains the launch
  wrapper's job — this is the reactive complement, not a replacement.
- **Persisted display names in `agents`** (#556). `set_pane_name` also records
  the asserted name as `display_name` on the agent row, so `agents` listings
  (new trailing `DISPLAY` column; `display_name` on the JSON wire) carry the
  case-preserved name alongside the canonical routing key. `display_name` is
  render-only — never a routing key — and falls back to "-"/the name when unset.
- **Duplicate-pane-row warning in `agents`** (#565). The listing now flags rows
  whose `pane_id` is held by more than one agent — a `⚠` marker on the PANE cell,
  a `pane_conflict` field on the JSON wire (omitempty), and a per-pane warning
  line naming the sharers + a recovery hint. The visible-vessel backstop to #549
  Fix-2a's register-time prevention: if any future path sets `pane_id` bypassing
  `UpsertAgent`, the resulting identity drift shows up at a glance instead of
  being debugged from first principles. Pure detection over the listing — no new
  query, no hot path.
CI step `check-changelog-placement` (#471): fails any PR that adds lines to a sealed `## [X.Y.Z]` section of `CHANGELOG.md`, catching the rebase-past-cut misplacement edge before it lands.
- **Priority-biased, cap-aware wake for rate-limited chambers** ([#543](https://git.frankenbit.de/frankenbit/tmux-tell/issues/543), completes [#504](https://git.frankenbit.de/frankenbit/tmux-tell/issues/504) Layer 3).
  When a chamber backs off a detected rate-limit, the retry delay now gains a
  **priority-biased jitter** — the window narrows with [#449](https://git.frankenbit.de/frankenbit/tmux-tell/issues/449)
  priority (higher priority wakes nearer the backoff floor, lower priority spreads
  later) — so chambers rate-limited on the same tick don't all wake together and
  re-thunder the provider. The delay also extends by one provider-cap recheck
  interval when the [#448](https://git.frankenbit.de/frankenbit/tmux-tell/issues/448)
  per-provider working-cap is already saturated, so a chamber doesn't wake straight
  into a cap-defer spin. The jitter is additive and non-negative: a chamber never
  wakes *earlier* than the provider's backoff floor (or its `Retry-After` hint).
  The #448 cap gate remains the authoritative admission backstop — this layer only
  reduces thundering-herd pressure on it; it is decentralised (each per-agent
  mailman computes its own delay from the shared provider working-count), living in
  the backoff computation rather than the cross-channel scheduler.
- **`send --force-rate-limited` operator override** ([#558](https://git.frankenbit.de/frankenbit/tmux-tell/issues/558), completes [#504](https://git.frankenbit.de/frankenbit/tmux-tell/issues/504) AC8).
  An operator escape-hatch for the rare case where the recipient's pane matches a
  rate-limit / usage-limit pattern but delivery should happen anyway — a
  false-positive pattern, a limit the operator knows has cleared, or
  substrate-empirical testing. The flag persists on the message; the recipient's
  mailman then bypasses the rate-limit and usage-limit defer gates for that one
  message. It is **narrow**: copy-mode, operator-typing/popup, unknown, and
  compaction paste-unsafety are all still honored — force removes *exactly* the
  rate-limit family from the paste-unsafe set, never the content-corrupting
  states. Single-recipient sends only — a multi-recipient (comma-separated) send
  **rejects** the flag fail-loud rather than silently dropping a deliberate
  operator escape-hatch (matching `--deliver-after`). The `control` surface is
  tracked as a fast-follow.)
- **`--force-rate-limited` on the control surface** ([#573](https://git.frankenbit.de/frankenbit/tmux-tell/issues/573), fast-follow of [#558](https://git.frankenbit.de/frankenbit/tmux-tell/issues/558)).
  The #558 operator escape-hatch is now available on the control channel: the
  CLI `control --force-rate-limited` flag and the `tmux-tell.control` MCP tool's
  `force_rate_limited` input mark a control macro to bypass the recipient's
  rate-limit / usage-limit defer, reusing the #558 mailman enforcement (gate +
  #105 pre-paste) verbatim. It applies to **both** rows of the multi-row macros
  — the restart macro's disable *and* re-enable, and the sleep+resume macro's
  `/compact` *and* resume prompt — so a forced macro can never strand the
  recipient half-actioned (MCP-disabled-but-never-re-enabled, or
  slept-but-dormant) on a deferred second row. Narrowness is unchanged:
  copy-mode, popup, unknown, and compaction still defer for every forced control
  row.
- **Internal per-pool fan-out throttle** ([#580](https://git.frankenbit.de/frankenbit/tmux-tell/issues/580)).
  A multi-recipient send (`to:[array]`, #158) now spaces same-pool inserts so the
  recipients don't all wake into the same token-quota window and cascade into
  provider rate-limiting at the recipient layer (the symptom an 8-chamber
  broadcast hit on the 2026-06-19 jam wrap). This is the *internal* (send-time)
  rate-limit layer, distinct from the *external* (delivery-time) provider-cap +
  wake-jitter of #448/#543 — both share one pool key, the agent's `provider`
  (#448), so they group recipients identically. Throttling is **per-pool**: the
  first `threshold` recipients in a pool burst immediately, each one past that is
  staggered by the pool's delay (anthropic 5/400ms, openai-codex 2/1.5s, unknown
  1/1.5s fail-safe, ollama never), and the aggregate cost is max-across-pools, not
  sum-across-recipients. Single-recipient and below-threshold sends are unchanged.
- **Codex pane respawn on `mcp-restart-tmux-tell`** ([#411](https://git.frankenbit.de/frankenbit/tmux-tell/issues/411)).
  The `mcp-restart-tmux-tell` control macro now handles Codex chambers
  (provider: `openai`) by *respawning* the tmux pane rather than pasting
  `/mcp restart` — a slash command CodexCLI does not implement. The respawn
  re-executes the chamber's startup command in the same working directory
  (`cd <cwd> && exec <cmd> <name>`), cycling the MCP process while keeping
  the Codex session's working context. Pasting-based fallback (unrecognised
  provider) remains with an honest "may be a no-op for Codex" warning. Closes
  the MCP-refresh gap that `refresh-all-mcps` exposed for Codex adapters,
  alongside [#410](https://git.frankenbit.de/frankenbit/tmux-tell/issues/410)'s
  mailman-restart sibling. *(Retroactive amendment per [#472](https://git.frankenbit.de/frankenbit/tmux-tell/issues/472) — omitted from the initial v0.22.0 cut.)*

### Changed


- **Per-(command, adapter) control-command compat map** (#420). Generalizes
  #419's narrow codex-`/mcp`-only skip into a per-adapter allowlist of the
  control commands an adapter's CLI actually implements (`Profile.
  SupportedControlCommands`, keyed on the leading command token). A `KindControl`
  delivery whose command the adapter doesn't support is now SKIPPED (marked
  delivered + a `control_command_unsupported` WARN) instead of pasted as literal
  prompt-polluting text — closing the same land-mine #419 closed for `/mcp`, but
  now also for `/cost` (codex has only `/status`) and any future
  adapter-incompatible command. Codex's set is `/compact`, `/rename`, `/clear`,
  `/help`; Claude (the reference adapter, which implements the full slash
  surface) leaves the set nil = "supports all", so its behavior is unchanged.
- **Recipient-queue cap is now per-provider — codex recipients get a deeper queue (20 vs 5)** [#412]. Codex `paste-and-enter` delivery drains ~6× slower than claude (~6s vs ~0.7s per message), so a burst would trip the default 5-deep recipient-queue cap and reject with `store: recipient queue full`. The cap now floors up from the recipient's `provider` (#448) at the single in-transaction enforcement point (`internal/store/recipientcap.go`), trading the rejection (message lost, sender re-sends) for honest delay (slow drain). This does **not** speed codex delivery up: the ≥50% cadence reduction #412 also targeted is **not** delivered here — it is blocked on the codex classifier false-idling mid-turn (#590), which makes the load-bearing #449 post-deliver cooldown unsafe to shrink. The substrate busy-lease that would let it shrink is tracked as #592.
- **Mailman idle-poll default raised 250ms → 2s** ([#550](https://git.frankenbit.de/frankenbit/tmux-tell/issues/550), follow-up to [#515](https://git.frankenbit.de/frankenbit/tmux-tell/issues/515)).
  Now that the #515 cross-process doorbell carries delivery latency sub-second,
  the queue-empty poll is a slow correctness fallback rather than the latency
  path — so an idle mailman re-polls 8× less often. 2s is the deliberate ceiling:
  it matches the existing 2s self-observe throttle, so the #448 provider-cap
  freshness margin (vs the 6s TTL) is unchanged, and the #496 spin-guard threshold
  is interval-independent by construction so it stays 1000 (the slower cadence only
  widens its headroom). Interactive waits (`ping`, `wait-for-reply`,
  `send --wait-for-delivered`) and `tail` keep their fast polls — short-lived, so
  the saving would be small while a dropped doorbell would stall a blocked caller.
  Override with `--idle-poll` / the per-agent `idle-poll` TOML knob.

### Fixed


- **`register` no longer silently rewrites `pane_id` from `$TMUX_PANE`** (#403). When
  updating an existing registration that has a stored `pane_id`, if the pane resolved
  from `$TMUX_PANE` differs from the stored pane and neither `--pane` nor `--keep-pane`
  was passed, `register` now **refuses** with an actionable error naming both panes and
  the escape flag. This catches the acting-on-behalf case (QM clobbering Lookout's pane)
  and the post-crash self-register case (new pane must be named explicitly via `--pane`).
**`release.yml` Bump-determination backtick rendering (#459):** dropped invalid `\`` escape sequences from the Python f-string PR-body template; the rendered PR body now shows `` `v0.X.Y` `` inline code instead of `\`v0.X.Y\``, and Python no longer emits `SyntaxWarning: invalid escape sequence '\`'` at workflow runtime.
- **Persistent `pane_in_mode` query failure now biases toward defer** ([#537](https://git.frankenbit.de/frankenbit/tmux-tell/issues/537),
  closing the #526/#535 residual risk). A `#{pane_in_mode}` query *error* made
  `AgentState` degrade to the capture-based classifier, which on a scrolled pane
  reads the historical view and can misclassify it as idle (the 83b3 bug) — and
  because the state wasn't `StateInCopyMode`, the `IsPasteUnsafe` belt didn't
  catch it either. `AgentState` now stamps `Evidence.CopyModeQueryFailed` on a
  query error, and the observe-gate counts *consecutive* failures within a cycle:
  a single transient hiccup still degrades and re-polls (recovers on the next
  clean read), but a persistent run (3 consecutive polls) returns the new
  `ErrCopyModeQueryFailed` so the caller reverts the message to queued rather than
  delivering on an unreadable pane's classification.
- **Re-registering a pane to a new name now supersedes the old binding** ([#549](https://git.frankenbit.de/frankenbit/tmux-tell/issues/549)).
  `register --force <new-name>` on a pane already registered under a *different*
  name created a **second** agents row pointing at the same pane (the upsert
  conflict key was the name, not the pane). Because identity resolution lists
  agents `ORDER BY name` and takes the first pane match, the alphabetically-prior
  stale name kept winning — the chamber resolved to, and sent bus messages under,
  its **old** identity until the stale row was removed by hand (the live
  Shipwright/`%5` drift: `whoami` reported `alice` after re-registering as
  `shipwright`). `UpsertAgent` now enforces one-pane-one-identity in a single
  transaction: registering a pane releases any other row holding it (rebound to
  no pane — non-destructive, preserving that row's queued messages), so a
  re-register takes effect immediately for both `whoami` and the sender identity.
  Affects Claude and Codex chambers alike — distinct from, and complementary to,
  the Codex `$TMUX_AGENT_NAME` env-pin runtime-precedence gap (tracked separately
  under #549).
- **release-draft.yml: fold hard-wrapped continuation lines in prelude**
  ([#561](https://git.frankenbit.de/frankenbit/tmux-tell/issues/561)).
  Forgejo's Markdown renderer doesn't fold hard-wrapped continuation lines
  within list items into continuous paragraphs the way CommonMark suggests,
  so the rendered release body showed visible line breaks + broken
  indentation under each Headlines bullet. Adds a `fold_continuation_lines`
  pass in the CHANGELOG-extractor's Python block that collapses 2-space-
  indented continuation lines under each list item into one long line,
  preserving standalone paragraphs, section breaks, and fenced code blocks.
  Manual round-trip against the v0.21.0 prelude (substrate-empirical
  anchor) produces operator-publishable output; next release cut is the
  substrate-empirical confirmation.
- **Fan-out throttle: codex pool key now matches the adapter's real provider**
  ([#597](https://git.frankenbit.de/frankenbit/tmux-tell/issues/597)). #580 keyed
  the codex fan-out throttle on `"openai-codex"`, but the codex adapter writes
  `Provider: "openai"` — so codex recipients silently fell through to the
  `unknown` throttle (threshold 1) instead of their intended codex throttle
  (threshold 2), and the codex-specific tuning was dead code. Re-keyed to
  `"openai"` to match the adapter literal (and the external #448/#543 rate-limit
  layer, which the internal throttle deliberately shares a pool key with). A new
  `TestPoolKeysMatchAdapterProviders` pins the key↔adapter-literal match so a
  future drift fails loud.

### Security

- **Identity resolution prefers a registered pane over a stale `$TMUX_AGENT_NAME` pin** ([#549](https://git.frankenbit.de/frankenbit/tmux-tell/issues/549)).
  Completes the Codex identity-misattribution fix begun in #553: that change
  stopped *fresh* installs from baking a global `TMUX_AGENT_NAME` pin, but at
  **runtime** `identity.Resolve` still consulted the pin *before* the
  `$TMUX_PANE`→registry lookup, so an existing baked pin kept winning — the
  chamber sent bus messages under a stale identity until the process restarted.
  The precedence is now flipped: a **registered pane** (the re-register-reachable
  truth) outranks the name pin; the pin is used only when the pane is
  unregistered (its bootstrap role). A pin that disagrees with the resolved pane
  is surfaced with a loud `identity_mismatch` warning. For Codex MCP children
  whose own `$TMUX_PANE` is dropped on spawn, the MCP resolver now walks the
  parent-process chain (bounded, depth 16, cycle-guarded) to find an ancestor
  that still carries the pane — extending #553's immediate-parent-only read so a
  shim/wrapper between Codex and the MCP server no longer defeats resolution. A
  pane carried by an ancestor outranks a name pin; an ancestor pane that is
  present but unregistered fails loud with register advice rather than silently
  falling back to a less-trustworthy name pin.

### Documentation

- **Codex delivery: document the deploy-lag root cause behind the "looks like hook-context" symptom** [#414]. `reference.md` (§Codex) + `observe-gate.md` now record that the 2026-06-14 stuck-codex-delivery instance was a stale-binary deploy lag (codex-profile code merged, but the deploy path didn't restart the codex adapter until #436), not a delivery-mechanism gap — the idle-Codex classification is regression-pinned by `TestAgentState_ClassifiesCodexPane`. Captures the substrate-class-of-claim lesson (diagnose against the *deployed* binary, not the source tree) and names the one uncovered case (Codex non-composer UIs → `unknown` → hard-defer) as separately-tracked forward work.
**ADR-0016 — canonical-substrate-vs-curated-surface routing (#462):** codifies the three-surface release discipline: release UI = publish gate; `CHANGELOG.md`@tag = comprehensive substrate-of-record; release body = curated narrative extracted from the CHANGELOG prelude. Updates `CONTRIBUTING.md` to forward-reference ADR-0016 as architectural authority.
- **Cross-chamber crossing-resolution discipline codified** ([#470](https://git.frankenbit.de/frankenbit/tmux-tell/issues/470)).
  `docs/chamber-dispatch.md` gains a *When a crossing happens anyway* section: when
  two chambers file the same follow-up tracker in parallel mid-review (which
  assignee-on-claim structurally can't prevent — neither issue exists yet to
  check), resolve it cheaply — verify substrate-state → surface the divergence →
  defer to merged-reality → don't re-litigate. Per the operator-greenlit reframe,
  the target is cheap resolution, not rare crossings; prevention mechanisms
  (title-prefix lock, file-time broadcast) are recorded as considered-and-declined,
  re-opening only if forward-watch shows resolution cost rising.
- **Documented the post-Publish release-amendment procedure** ([#472](https://git.frankenbit.de/frankenbit/tmux-tell/issues/472)).
  New `CONTRIBUTING.md` §Release cuts subsection ("Amending a release after Publish")
  covers when a post-Publish amendment is appropriate (readability rewrites, factual
  corrections, broken-link fixes — **not** new content) and the least-destructive-first
  ladder: edit the release body (always safe, no git impact), bring `CHANGELOG.md` on
  `main` in line (always, via PR), and force-move the tag only as the rare,
  operator-authorized, mildly-destructive last step when `CHANGELOG@tag` consistency is
  worth it. Worked precedent: the v0.17.2 in-place rewrite; contrast v0.21.0, caught at
  the draft gate before Publish.
**`control --command` per-verb help (#583):** the `--command` flag now lists each verb's receiver-side effect in `--help` output; `sleep` is explicitly described as self-compaction (context summarise + drop, continues morning-fresh — NOT a suspend).

## [0.21.0] — 2026-06-18


The release for when real life gets in the way. Run a few agents long enough and
you hit the rough edges: a provider rate-limits you, an account burns through its
usage quota, a machine reboots, you scroll back to read history mid-delivery.
v0.21.0 teaches the bus to ride those out — waiting when it should, picking back up
on its own, and never pasting over what you're looking at — and to wake up faster
when there's something waiting.

Headlines:

- **Teach the bus your provider's rate-limit, and it waits the limit out and resumes**
  ([#504](https://git.frankenbit.de/frankenbit/tmux-tell/issues/504),
  [#540](https://git.frankenbit.de/frankenbit/tmux-tell/issues/540)). Give it a small
  pattern that matches the text your provider shows when it rate-limits you or caps an
  account — a regex you set; none ship by default, so it matches *your* provider
  exactly. Once it knows what to watch for: a rate-limit makes delivery back off and
  retry when the provider says it's safe (reading the "retry after" hint when there is
  one); a usage cap makes the agent wait until the quota window resets instead of
  knocking on a closed door. Either way nothing is lost and you don't have to babysit
  it — `inbox` and `status` show what's waiting and why.
- **Faster wake-ups** ([#515](https://git.frankenbit.de/frankenbit/tmux-tell/issues/515)).
  Messages, replies, and `--watch` views now react in well under a second instead of
  waiting for the next poll — a quiet bus feels instant again. The steady polling
  stays underneath as a safety net, so nothing is ever missed.
- **It won't paste over your scrollback**
  ([#526](https://git.frankenbit.de/frankenbit/tmux-tell/issues/526)). Scroll up to
  read history and the bus holds delivery until you're back at the live prompt, then
  delivers — no message landing in the middle of the screen you're reading.
- **Agents re-register themselves after a reboot**
  ([#532](https://git.frankenbit.de/frankenbit/tmux-tell/issues/532)). A launch
  wrapper can now re-bind each agent on start, so your fleet heals itself across a
  restart instead of needing a manual fix-up. There's a new "Surviving reboot" guide
  in the operator manual.
- **Cleaner Codex delivery**
  ([#533](https://git.frankenbit.de/frankenbit/tmux-tell/issues/533)). A message
  ending in a sign-off line no longer splits into a second prompt in a Codex pane —
  it arrives whole.

Under the hood, the project picked up a linter gate in CI and swept ~260 lines of
dead and deprecated code along the way
([#542](https://git.frankenbit.de/frankenbit/tmux-tell/issues/542)).

### Added

- **Rate-limit and usage-limit handling** ([#504](https://git.frankenbit.de/frankenbit/tmux-tell/issues/504), [#540](https://git.frankenbit.de/frankenbit/tmux-tell/issues/540), [#541](https://git.frankenbit.de/frankenbit/tmux-tell/issues/541), [#548](https://git.frankenbit.de/frankenbit/tmux-tell/issues/548)).
  A Claude or Codex agent that runs into a provider **rate-limit** or an account
  **usage-limit** can be made to wait it out rather than fail or spin — the bus
  detects the condition via **a regex the operator supplies** (none ship by default,
  so the pattern matches the specific provider's pane text — the #539/#541/#548
  "ship no guessed literals" discipline). Once detected, a rate-limit triggers a
  reactive defer: delivery backs off and retries, reading a `retry-after` hint from
  the provider when one is present (a `retry_seconds` capture group in the same
  pattern) and falling back to exponential backoff otherwise. A usage-limit parks the agent until its quota
  window resets — a steady 30s recheck rather than backoff, since the quota resets on
  a boundary, not progressively. The two are distinct agent states (`StateRateLimited`,
  `StateUsageLimited`) with live gauges (`tmux_tell_chamber_rate_limited_seconds`,
  `tmux_tell_chamber_usage_limited_seconds`) and a `paste_unsafe_aborts_total{reason}`
  scope clarified to pre-paste TOCTOU only. Closes the rate-limit/usage-limit arc
  v0.20.0 deferred; cap-aware wake-ordering for waiting agents is deferred to
  [#543](https://git.frankenbit.de/frankenbit/tmux-tell/issues/543).
- **Cross-process change notification (notify-not-poll)** ([#515](https://git.frankenbit.de/frankenbit/tmux-tell/issues/515)).
  The wait/poll surface now wakes sub-second on a best-effort doorbell instead of
  only on its poll. A committed write rings a per-recipient doorbell file under
  `$XDG_RUNTIME_DIR/tmux-tell/notify/`; a waiter (the mailman idle loop,
  `wait-for-reply`, `inbox --watch`, `ping`, `send --wait-for-delivered`,
  `track --watch`) watches the directory via `fsnotify` and re-reads SQLite on the
  ring. This closes the gap SQLite's `update_hook` can't — it fires only for the
  writing connection, but tmux-tell's writer and waiters are separate processes.
  The notify is strictly an optimization *over* a slow poll, never a replacement:
  every loop keeps its poll as the correctness fallback, so a dropped ring costs
  at most one poll interval of latency, never a lost message — no daemon, no
  durability, no exactly-once machinery. The existing poll-interval defaults are
  unchanged (they remain the configurable fallback); `tail` deliberately keeps its
  fast poll rather than write-amplify every send for a rarely-used firehose.
- **Copy-mode delivery deferral** ([#526](https://git.frankenbit.de/frankenbit/tmux-tell/issues/526)).
  When a recipient scrolls their pane up into tmux copy-mode, the mailman now
  holds delivery instead of pasting over the reader's scroll position — a new
  precedence-0 `AgentState` (`copy-mode`, detected via `#{pane_in_mode}` before
  the capture-pane snapshots, since `capture-pane` on a scrolled pane reads the
  historical view and could misclassify as idle). Held messages surface in
  `inbox` / `status` as `queued (pane-in-copy-mode)` and deliver automatically
  within ~15s of returning to the live prompt. Unlike other wait-states, copy-mode
  never delivers-anyway at `MaxWait` (that would paste into the still-scrolled
  pane); it reverts-and-retries. Exposed as `tmux_tell_copymode_defer_total{agent}`
  + `tmux_tell_copymode_defer_wait_seconds{agent}`.
- **golangci-lint starter ruleset** ([#542](https://git.frankenbit.de/frankenbit/tmux-tell/issues/542)).
  Adds `.golangci.yml` with a conservative five-linter starter set (`errcheck`,
  `govet`, `ineffassign`, `staticcheck`, `unused`) plus `gofmt`/`goimports`
  formatters. Replaces the standalone `gofmt -l .` drift check and `go vet ./...`
  CI steps with a single `golangci-lint run` step. Adds `make lint` target.
  Baseline-clean sweep fixed six deprecated-API usages (`SetRetryDelaysForTest` →
  `SetRetrySchedule`), two dead-code clusters (`seedDelivered`, `fakeWalker`,
  `matchesExact`, `canonicalAliases`), two ineffectual assignments, and one
  error-string punctuation finding; unchecked `Close` returns annotated throughout.

### Fixed

- **Codex bus-message footer fragmentation** ([#533](https://git.frankenbit.de/frankenbit/tmux-tell/issues/533)).
  A bus message whose body ended with a blank-line-separated sign-off (`\n\n— Sender`)
  could have that trailing line split from the main paste and submitted as a
  separate prompt in a **Codex** pane. Cause: codex collapses an over-threshold
  bracketed paste into a `[Pasted Content]` placeholder but segments at `\n\n`
  paragraph boundaries, leaving a short final paragraph as literal composer text
  outside the placeholder; the submit Enter sends the placeholder, the literal
  sign-off survives and is submitted later as its own prompt (and the resubmit
  loop can't catch it — it keys on the collapse marker, not literal text). The
  delivery path now normalizes a trailing single-line paragraph (strip our
  appended newline + collapse the final `\n\n` to `\n`) so codex collapses the
  sign-off with the bulk. Codex-scoped (gated on the paste-collapse marker) — the
  Claude paste path is byte-identical. Prior art: #446's single-paste already
  killed the #389 separate-header fragmentation; this closes the within-one-paste
  variant.
- **lint: collapse redundant HasSuffix guard around TrimSuffix in `parseRetrySeconds`** ([#547](https://git.frankenbit.de/frankenbit/tmux-tell/pulls/547)).
  Pre-existing finding in `internal/tmuxio/state.go:537-539` from #541's
  `parseRetrySeconds` parser: `strings.TrimSuffix` is a no-op when the suffix isn't
  present, so the surrounding `if strings.HasSuffix(s, "s")` guard is structurally
  redundant. Staticcheck S1017 caught it once the lint gate from #542 went live
  against post-#541 main — exactly the substrate-discipline-working-as-intended
  shape (n=1 instance of "lagged-base baseline-clean misses dormant findings,
  steady-state gate catches them"). Folded into #547's docs PR to keep
  substrate-of-record single-PR-clean.

### Documentation

- **Audited the 12 pre-Arc42 doc surfaces against the Arc42 spine** ([#530](https://git.frankenbit.de/frankenbit/tmux-tell/issues/530), #386 follow-up).
  Confirmed every architectural fact has one canonical home and there is no drift. The
  Arc42 sections were already link-first-correct (a synthesis that links the living doc
  for depth, per [ADR-0015](docs/adr/0015-adopt-arc42-architecture-spine.md)), so nothing
  was folded *into* them — that would have manufactured the double-canonical the audit
  exists to remove. The gap was the reverse direction: added Arc42-spine cross-references
  from the walkthrough/scattered docs (operator-manual → §2, agent-manual → §8.1, why.md
  → §2/§3, asciinema-capture → `observe-gate.md` as the canonical home of the F6 sentinel
  finding), flipped `operator-ux.md`'s stale "DRAFT" banner to "Historical (v0.2.1)",
  flagged `chamber-dispatch.md` as intentionally outside the substrate spine (ADR-0005
  project-overlay), and corrected the README's Arc42 description (full 12-section spine,
  not "Phase 1 partial"). No content was outdated or deleted.
- **Chamber-launch auto-register convention** ([#532](https://git.frankenbit.de/frankenbit/tmux-tell/issues/532)).
  New "Surviving reboot" section in `docs/operator-manual.md` documents the
  convention for chamber-launch scripts: call `register --force` on every
  launch + restart the mailman, so the bus registry self-heals after the
  predictable post-reboot pane-id renumber. Implementation surface lives on
  the alcatraz-infra side (`chamber-claude.sh`); this is the substrate-of-
  record convention-note for operators authoring their own wrappers.
- **CONTRIBUTING note for CI workflow context renames** ([#546](https://git.frankenbit.de/frankenbit/tmux-tell/issues/546)).
  Adds a brief "CI workflow context renames" subsection to `CONTRIBUTING.md`
  documenting that branch-protection required-status-check names must be updated
  in lockstep when a CI workflow job is renamed. Includes the one-call PATCH
  recipe + the worked instance (#544 golangci-lint adoption / #546 follow-up).
  Substrate-of-record discipline: salience over machine-enforcement, exactly the
  shape the operator surface needs.

## [0.20.0] — 2026-06-18


The substrate-honesty release — v0.19.0 taught the bus to schedule under load;
v0.20.0 makes the substrate *honest about what it's doing while it does it*. You
can now see **why** a message is waiting behind the provider cap (#507), the
control verb says what it actually does now that `compact` is **`sleep`** (#509),
and the release cut itself can no longer silently drift the README's version pin
(#514). The throughline isn't decoration: the Arc42 spine's **§10** lands its
canonical quality goals this cut — *Truthfulness, Reliable, lossless delivery,
Inspectability, Approachability, Continuity* — and each of those three changes is
a mechanism that makes one of them more true. Two of the three items v0.19.0
deferred to "next cut" land here; the third (#504) stays deferred.

Headlines:

- **Provider-cap deferral is now observable (#507, closing #448's partial AC).**
  v0.19.0 let the mailman *defer* a message while too many same-provider chambers
  were already generating — but a deferred message just looked `queued`, with no
  *why*. Now `inbox` flags it (`queued (provider-cap)` in text, a
  `provider_cap_deferred` boolean on the JSON surface, live-derived alongside
  `backlog_fenced`), and a `tmux_tell_provider_defer_wait_seconds{provider}`
  histogram records how long each deferred message waited from its first deferral
  until its slot reopened. The wait is live-derived rather than stored, so it
  carries a TTL caveat. **Inspectability** (§10 goal 3) gets its mechanism.

- **The control verb `compact` is now `sleep` (#509).** `control(command=sleep)`
  is the macro for the Claude Code `/compact` mechanism — the verb now matches
  what the crew was already saying. `compact` keeps working as a deprecated alias
  through v1.0 (it resolves to `sleep`, carries a `deprecated` field, and emits a
  `WARN deprecated_control_macro`, per #480 / ADR-0008 §Discretion). Self-only
  semantics are unchanged — a peer still can't make you sleep — and the emitted
  `/compact` CLI primitive plus the `--post-compact-pause` machinery keyed on it
  are untouched; only the bus verb renames. A new `docs/glossary.md` carries the
  substrate-neutral lexicon, including the `sleep`-vs-`pause` distinction.
  **Approachability** (§10 goal 4, consistent vocabulary) made real.

- **The release cut can no longer silently drift the README version pin (#514).**
  Pinning the README's `tmux-tell-claude vX.Y.Z` example to the cut version was a
  manual `CONTRIBUTING.md` step silently missed across five cuts (v0.17.0 →
  v0.18.1). `release.yml`'s transition step now rewrites that line automatically
  alongside the `[Unreleased]` → `[X.Y.Z]` CHANGELOG move — and **hard-fails the
  cut** if the line is missing, because a verification step that falls back
  silently re-introduces the exact drift it exists to kill. **This cut is the
  first to exercise it.** **Truthfulness** (§10 goal 1), turned on the cut process
  itself.

Plus the companions — the Arc42 spine reaches its Phase-1 finish line:
**§10 Quality Requirements (#386)** lands its canonical five-goal set, quality
tree, and scenarios after a collaborative working session, closing the one section
v0.19.0 shipped as a seed. A new **outreach README (#516)** — `README.outreach.md`,
substrate-neutral and free of chamber-framework vocabulary — gives a direct-contact
rollout a plain-language front door. And the test surface gains a **weekly
mutation-testing lane (#497/#524)**, non-blocking and informational, exercising
render / store / tmuxio / cli — this cut is also its first-worked instance.

Deferred: reactive rate-limit detection + cap-aware wake (**#504**, the last leg
of the #448/#449/#507 scheduling-and-observability arc) — earmarked for this cut
at v0.19.0 but slipped to a later one; and the v1.0 legacy-alias hard-cut, which
stays open until v1.0.

### Added

- **Weekly mutation-testing CI lane** ([#497](https://git.frankenbit.de/frankenbit/tmux-tell/issues/497), [#524](https://git.frankenbit.de/frankenbit/tmux-tell/issues/524)).
  A non-blocking, informational scheduled lane runs `gremlins` mutation testing
  over `render` / `store` / `tmuxio` / `cli`, surfacing test-suite gaps that line
  coverage misses. It is informational only — it never blocks a merge.
- Provider-cap deferral observability (#507, follow-up to #448): a `tmux_tell_provider_defer_wait_seconds{provider}` histogram records how long a cap-deferred message waited from its first deferral until its slot reopened, and `inbox` now flags a queued message held by the provider cap — `queued (provider-cap)` in text and a `provider_cap_deferred` boolean on the JSON surface (live-derived, alongside `backlog_fenced`).

### Changed

- Renamed the `control` bus verb `compact` → `sleep` (#509): `control(command=sleep)` is the macro for the Claude Code `/compact` mechanism. `compact` keeps working as a deprecated alias through v1.0 (resolves to `sleep`, carries a `deprecated` field + a `WARN deprecated_control_macro`, per #480 / ADR-0008 §Discretion). Self-only semantics are unchanged (peers can't make you sleep), and the emitted `/compact` CLI primitive — and the `--post-compact-pause` machinery keyed on it — is untouched; only the bus verb renames. New `docs/glossary.md` covers `sleep` (incl. the sleep-vs-`pause` distinction).
- **`release.yml` now auto-pins the README `--version` example at cut time** ([#514](https://git.frankenbit.de/frankenbit/tmux-tell/issues/514)).
  CONTRIBUTING §Release cuts step 3 (pin the README `tmux-tell-claude vX.Y.Z` example to
  the cut version) was a manual step silently missed across 5 cuts (v0.17.0 → v0.18.1).
  The mechanical-transition step now rewrites the example line to the resolved version
  alongside the `[Unreleased]` → `[X.Y.Z]` CHANGELOG move, with an anchored regex that
  touches only that line. It **hard-fails the cut** if the line is absent rather than
  silently skipping — a verification step that falls back silently re-introduces the
  exact drift it exists to kill. CONTRIBUTING step 3 reworded to "automated." Also folds
  in a note in the release-prep PR body that the body is point-in-time-static (verify
  against the diff, not the body, when commits are cherry-picked onto the branch).

### Documentation

- **Arc42 spine Phase 1 complete — §10 Quality Requirements** ([#386](https://git.frankenbit.de/frankenbit/tmux-tell/issues/386)).
  The §10 section v0.19.0 shipped as a substrate-empirical seed now carries its
  canonical content (PR-C, authored in a collaborative working session): five
  quality goals — Truthfulness, Reliable, lossless delivery, Inspectability,
  Approachability, and Continuity across versions — a quality tree decomposing each
  into checkable sub-attributes, and the scenarios that exercise them. This closes
  the one Phase-1 section v0.19.0 left pending; the full 12-section spine is now
  drafted.
- **Outreach README for direct-contact rollouts** ([#516](https://git.frankenbit.de/frankenbit/tmux-tell/issues/516)).
  A new `README.outreach.md` — problem-first, jargon-free, and substrate-neutral
  (zero chamber-framework vocabulary, per ADR-0005) — gives a person you hand
  tmux-tell-claude to directly a plain-language front door, distinct from the
  contributor-facing `README.md`.

## [0.19.0] — 2026-06-17


The delivery-scheduling release — the bus learns to deliver *intelligently under
load*. Until now the mailman delivered first-come-first-served and leaned on caps
for safety; v0.19.0 makes delivery **provider-aware** (it keeps a fleet's
same-provider concurrency bounded near a cap) and **priority-aware** (an urgent
message can lift its
whole channel ahead of routine traffic — without ever breaking per-channel FIFO),
and hardens the serve-loop against runaway spin and goroutine leaks. Alongside the
scheduling work the architecture gains a navigable Arc42 documentation spine and a
cut-time docs-coherence gate, and the last Phase-1 rename residue clears at the
observability surface — the one change here that needs a coordinated operator
action at deploy.

Headlines:

- **Provider-aware delivery rate limiter (#448).** The mailman now defers delivery
  while too many same-provider chambers are already generating, so a fleet stays
  bounded near a per-provider cap rather than unbounded-bursting a shared pool (a
  soft cap — bounded overshoot that self-corrects on the next observe round). Each
  adapter declares its `Provider`
  (claude = `anthropic`, codex = `openai`); `--max-concurrent-per-provider`
  (default 3, `0` = unbounded) gates on a cross-mailman count of same-provider
  chambers in `StateWorking`, coordinated through the shared SQLite DB with a TTL so
  a crashed mailman can't pin a slot. Additive — an adapter that declares no provider
  is never gated or counted.
- **Per-message priority + cross-channel scheduling (#449).** Senders can declare
  `--priority low|normal|high` (CLI + MCP `send`; default normal). Within a
  sender→recipient channel order stays strictly **FIFO** — priority never reorders a
  channel — but when several senders contend for one recipient, the scheduler picks
  which channel's head delivers next by priority, so a buried urgent message lifts
  its whole channel above a normal-only one (anti-starvation). The default strategy
  reduces to plain global FIFO under uniform priority, so un-prioritized traffic is
  unchanged. A per-chamber `--post-deliver-cooldown` (default **5s**) gives the
  recipient an ingest window after each delivery.
- **Serve-loop spin guard + uniform loop-cancellation (#496).** The mailman
  serve-loop now **panics** (→ systemd restart, stack in the journal) if it churns
  past a no-progress threshold instead of silently burning CPU behind a stuck worker;
  the one long-running loop that ignored its context now honors cancellation, closing
  the "every loop checks `ctx.Done()`" gap. `goleak` in `internal/cli` +
  `internal/tmuxio` guards against future goroutine leaks (it found zero existing).
- **Arc42 architecture-doc spine (#386, Phase 1).** `docs/arc42/` now carries the
  full 12-section [Arc42](https://arc42.org/) spine (ADR-0015), link-first and
  mirroring Binnacle for cross-project operator-consistency: §§1–9 + §11 + §12
  authored, §10 Quality Requirements seeded pending a collaborative working session.
- **Breaking — Prometheus metrics renamed `tmux_msg_*` → `tmux_tell_*` (#488).** The
  7 scrape-surface metrics now carry the `tmux_tell_` prefix (the last Phase-1 rename
  residue). There is **no deprecated-name mechanism on the metrics surface** — the old
  series stop and the new ones begin at the deploy boundary, so **Grafana dashboards +
  Alloy scrape config must update in the same v0.19.0 deploy window** (alcatraz-infra
  side).

Plus the companions — the release process itself got more honest: a **cut-time
docs-coherence gate (#495)** surfaces the off-PR-net doc surfaces (BookStack,
`/srv/CLAUDE.md`, sister-chamber instructions) that drift on a rename, and
**CHANGELOG-fragment-per-PR authoring (#494)** ends the parallel-PR collision tax on
`[Unreleased]` (this is the first cut to assemble from fragments).

Deferred: reactive rate-limit detection + cap-aware wake (**#504**, completes the
#448/#449 scheduling trio) → v0.19.1; the `compact` → `sleep` control-verb rename →
a v0.19.1 tracker; the Arc42 **§10** canonical NFR set → its collaborative working
session; and the v1.0 legacy-alias hard-cut stays open until v1.0.

### Added


- **Cross-surface docs-coherence gate at release cuts (#495).** A new
  `docs/release-cut-checklist.md` + a compact checklist in the release-prep PR body
  (`release.yml`) + a §Release-cuts step enumerate the operator-facing surfaces a
  cut must keep coherent, grouped by **review-net**: in-repo docs (PR-caught),
  BookStack (API), `/srv/CLAUDE.md` (alcatraz-infra repo), and sister chamber
  `CLAUDE.md` (flag-don't-edit) — the off-PR-net surfaces that drifted during the
  rename. A salience mechanism (visible at cut time), not machine enforcement (an
  audit tool is a deferred follow-up). Codifies the surface-sweep Phase 4 (#440)
  did by hand.
- **Arc42 architecture-doc spine — Phase 1** ([#386](https://git.frankenbit.de/frankenbit/tmux-tell/issues/386)).
  `docs/arc42/` now carries the full 12-section [Arc42](https://arc42.org/) spine
  (per-section files + index), adopted via [ADR-0015](docs/adr/0015-adopt-arc42-architecture-spine.md)
  mirroring Binnacle's precedent for cross-project operator-consistency. §§1–9 + §11
  + §12 are authored (Introduction & Goals, Constraints, Context & Scope, Solution
  Strategy, Building Block View, Runtime View, Deployment View, Crosscutting
  Concepts, Architecture Decisions, Risks & Technical Debt, Glossary); §10 Quality
  Requirements carries the substrate-empirical seed pending a collaborative working
  session (canonical set lands later). Governed by a **link-first principle**
  (sections link the living docs they cover, never duplicate them) + a two-marker
  freshness convention (`revisit-triggers` frontmatter + `last-reviewed` comment).
  A per-cut Arc42-staleness check folds into `CONTRIBUTING.md` §Release cuts as a
  sibling to the #495 docs-coherence gate. README links the spine.
- **Provider-aware delivery rate limiter** ([#448](https://git.frankenbit.de/frankenbit/tmux-tell/issues/448)).
  The mailman now defers delivery while too many same-provider chambers are already
  generating, preventing burst saturation of a shared LLM-provider pool. Each adapter
  declares its `Provider` (claude = `anthropic`, codex = `openai`); the
  `--max-concurrent-per-provider` cap (default 3, `0` = unbounded, per-agent TOML) gates
  on a cross-mailman count of same-provider chambers in `StateWorking`, coordinated
  through the shared SQLite DB (`agents.observed_state`) with a TTL so a crashed
  mailman's stale state can't pin a slot. Deferrals are observable via a
  `provider_cap_deferred` log line, the `tmux_tell_provider_defer_total{provider}`
  metric, and the message staying `queued`. Additive: an adapter that declares no
  provider is never gated or counted.
- **Per-message priority + cross-channel scheduling** ([#449](https://git.frankenbit.de/frankenbit/tmux-tell/issues/449)).
  Senders can now declare `--priority low|normal|high` (CLI + the MCP `send` tool; default
  normal). Within a sender→recipient channel order is always **FIFO** — priority never
  reorders a channel — but when several senders have messages queued for one recipient, the
  mailman's scheduler picks which channel's head delivers next by priority, so a buried
  urgent message lifts its whole channel above a normal-only one (anti-starvation). The
  default strategy (`--priority-strategy=max`) reduces to plain global FIFO under uniform
  priority, so un-prioritized traffic is unchanged; `aged` is the opt-in depth-aging
  alternative. A per-chamber `--post-deliver-cooldown` (default 5s) gives the recipient an
  ingest window after each delivery. Priority surfaces in `inbox` (a `PRIO` column + the
  JSON/MCP `priority` field) and the `tmux_tell_delivery_latency_by_priority_seconds` metric.
- **Serve-loop spin guard + uniform loop-cancellation** ([#496](https://git.frankenbit.de/frankenbit/tmux-tell/issues/496)).
  The mailman serve-loop now enforces a "steady-state serve-loop is bounded" invariant
  at runtime: if it churns past `--spin-guard-threshold` no-progress iterations within
  `--spin-guard-window` (defaults 1000 / 10s; `0` disables), it **panics** so systemd
  restarts the process (stack in the journal) instead of silently burning CPU behind a
  stuck worker. A healthy idle loop sleeps between iterations and never approaches the
  threshold. Separately, `store.findThreadRoot` now checks `ctx.Done()` at its loop top
  — closing the one long-running loop that received a context but never honored
  cancellation, so the substrate's "every loop checks `ctx.Done()`" invariant is now
  gap-free.
- **`goleak` goroutine-leak detection in tests** ([#496](https://git.frankenbit.de/frankenbit/tmux-tell/issues/496)).
  `internal/cli` and `internal/tmuxio` now run `goleak.VerifyTestMain`, asserting no
  goroutine outlives the package's test suite — a forward-watch that catches a future
  test spawning a serve-loop / metrics-server / poll goroutine it never joins. Adopting
  it surfaced **zero** existing leaks, corroborating the substrate's goroutine hygiene.
  Composes with `go test -race` for the broader concurrency-hygiene class.

### Changed

- **Prometheus metric names renamed `tmux_msg_*` → `tmux_tell_*`**
  ([#488](https://git.frankenbit.de/frankenbit/tmux-tell/issues/488)) — the 7 metrics in
  `internal/metrics/metrics.go` (`messages_total`, `delivery_latency_seconds`,
  `delivery_verify_attempt_seconds`, `queue_depth`, `mailman_loop_iterations_total`,
  `paste_unsafe_aborts_total`, `mailman_stuck`) now carry the `tmux_tell_` prefix, the
  last Phase-1 rename residue at the observability wire surface. **This is a breaking
  interface change on the Prometheus scrape surface** — unlike the binary/macro aliases,
  there is no deprecated-metric-name mechanism, so the old series stop and the new ones
  begin at the deploy boundary. Grafana dashboards + Alloy scrape config must update in
  the same v0.19.0 deploy window (alcatraz-infra side).
- **CHANGELOG entries are now fragment-per-PR** ([#494](https://git.frankenbit.de/frankenbit/tmux-tell/issues/494)).
  Each change-carrying PR drops a `changelog.d/<issue>.<type>.md` fragment instead of
  editing `CHANGELOG.md`'s `[Unreleased]` directly — eliminating the parallel-PR
  collision tax (#480/#486, #464). `tools/changelog-assemble` gathers the fragments into
  `[Unreleased]` at release-prep; the hand-curated prelude + `Headlines:` convention
  (#427) is untouched. See CONTRIBUTING.md §How we work.

## [0.18.1] — 2026-06-16

Substrate-hygiene fast-follow after v0.18.0's rename. Three small cleanups that
finish the rename's long tail — the control-macro names, the codex-config
migration, and a scope-sharpening source-read — plus an observability fix. The
through-line, again, is **substrate-empirical honesty**: across this campaign the
crew repeatedly caught and corrected its own framing as it built — scope reversals
once the simpler architecture surfaced, a "cross-process" qualifier added when the
comparison made the real differentiator clear, a logging gap pre-empted before it
bit. v0.18.1 is the small, honest tail of that.

Headlines:

- **Control-macro names follow the rename — `mcp-*-tmux-msg` → `mcp-*-tmux-tell`
  (#480).** The MCP restart / enable / disable macros now carry the canonical name;
  the old names keep working as deprecated aliases through v1.0 (each logs a
  `WARN deprecated_control_macro` and carries a `deprecated` field in the response).
  The last cosmetic identifier the v0.18.0 rename left behind.
- **Codex config is migrated in place on upgrade (#486).** A codex chamber with a
  pre-rename `[mcp_servers.tmux-msg]` in `~/.codex/config.toml` gets it rewritten to
  `tmux-tell` on the next `install.sh` — text-surgical (your `approval_mode` / `env`
  / `args` / comments stay byte-identical) and idempotent. It advances all three
  rename points, including the inner per-tool key whose `approval_mode` would
  otherwise silently de-link from the renamed tool — the kind of quiet
  operator-visible breakage worth closing explicitly.
- **Project scope sharpened — ADR-0014 source-reading (#442).** A comparative read
  of AutoGen / CrewAI / the Claude Agent SDK pinned the real differentiator:
  AutoGen-core is broker-flat too, but single-process — tmux-tell's **cross-process
  + TUI-paste** delivery is what's distinct. The "cross-process" qualifier sharpens
  the scope-fence's IS list (the ADR-0014 amendment itself is a follow-up).
- **Observability fix — chamber-mailman logs labeled in Loki (alcatraz-infra#46).**
  An Alloy systemd-unit regex gap since the v0.18.0 deploy left chamber-mailman logs
  unlabeled; fixed, so they land in Loki under the right chamber again.

Deferred: folding the cross-process qualifier into ADR-0014's text is an
operator-discretion follow-up; and the legacy-alias **hard-cut** for every
`tmux-msg` surface — these control macros included — still lands at v1.0 (#440
stays open until then).

The rename's tail is swept and the crew's own corrections are on the record — the
v1.0 baseline stays coherent.

### Changed

- **Control-macro identifiers renamed `mcp-{restart,disable,enable}-tmux-msg` →
  `…-tmux-tell`** to follow the substrate rename (#480). The pre-rename names keep
  working as **deprecated aliases through v1.0** (ADR-0008 §Discretion): an
  invocation `Canonicalize`s to the `…-tmux-tell` form, still triggers the same
  macro, carries a `deprecated` field in the control response, and logs a greppable
  `WARN deprecated_control_macro` to stderr (CLI + MCP surfaces). `refresh-all-mcps`
  now fires the canonical `mcp-restart-tmux-tell`, and the permission/whitelist
  registry advertises the new identifiers.

### Fixed

- **`codex-install` now migrates a pre-rename `[mcp_servers.tmux-msg]` section in
  `~/.codex/config.toml` → `tmux-tell`** instead of appending a second
  `[mcp_servers.tmux-tell]` and orphaning the stale one (#486, the codex-config
  half of the #478 substrate rename). The migration is text-surgical (only the
  lines naming the old server/binary change; `approval_mode`/`env`/`args`/comments
  preserved byte-identical) and idempotent. Within a migrating section it advances
  all three substrate-points — the section path, the inner per-tool key
  (`."tmux-msg.<tool>"`, whose `approval_mode` would otherwise silently de-link
  from the renamed tool), and a `command` naming the `tmux-msg-codex` binary. The
  dup case (both sections present) removes the orphaned `tmux-msg` section. A
  `NOTICE` names each rewrite; the migration table (`legacyMcpRenames`) is
  list-shaped for the next rename. A stale `tmux-msg-*` binary in an
  already-canonical section (no migration in scope) is WARNed, not rewritten.

## [0.18.0] — 2026-06-16

The rename release — **`tmux-msg` is now `tmux-tell`**. This completes the second
half of the naming arc (`cli-semaphore` → `tmux-msg` → `tmux-tell`): the binaries,
Go module, systemd units, environment variables, data/config paths, the MCP server
and its tools, the repository, and every operator-facing doc now use the canonical
`tmux-tell` name. **Nothing breaks on upgrade** — every legacy name keeps working
as a deprecated alias (with a one-time warning) through the v1.0 boundary. This is
the v1.0-anchor release: the name is settled, the project's scope is codified
(ADR-0014), and the through-line is substrate honesty — calling each surface what
it actually is, and saying plainly what the tool is and isn't.

Headlines:

- **`tmux-msg` → `tmux-tell`, end to end (#440).** Binaries `tmux-tell-claude` /
  `tmux-tell-codex`, the Go module + systemd unit templates, the Forgejo repo, the
  `$TMUX_TELL_DB` / `$TMUX_TELL_CONFIG` env vars, the `~/.local/share/tmux-tell` and
  `/etc/tmux-tell` paths, the `tmux-tell` MCP server + its `tmux-tell.*` tools, and
  the docs all carry the canonical name now (a four-phase substrate-then-surface
  arc).
- **Upgrades are seamless — legacy names work through v1.0.** The old `tmux-msg-*` /
  `claude-msg` binaries, the `$CLAUDE_MSG_DB` / `$CLAUDE_MSG_CONFIG` env vars, and
  the old `tmux-msg` data/config paths all keep working as deprecated aliases (each
  emits a `WARN` naming its successor) until the v1.0 hard-cut. Data + config paths
  are lazily auto-detected, so an un-migrated install just keeps running; migrate at
  your leisure with `mv ~/.local/share/tmux-msg ~/.local/share/tmux-tell` +
  `sudo mv /etc/tmux-msg /etc/tmux-tell`. See *Migrating from `tmux-msg`* in
  `docs/reference.md`.
- **Project scope codified — ADR-0014 (#441).** An operator-ratified scope-fence:
  what tmux-tell **is** (a peer-style TUI-paste bus with the observe-gate, SQLite
  persistence, the substrate-vs-adapter boundary, hook-context delivery, an MCP
  surface, host-local trust), what it **is not** (a generic broker, real-time
  streaming, multi-tenant, a web UI, end-to-end encryption, non-LLM consumers), and
  SSH-back-tunnel as the planned cross-host reach. "Out of scope per ADR-0014" is
  now the default answer to scope-creep — the burden of proof flips to the proposer.
- **A leaner, rename-clean docs surface (#440 Phase 4).** The operator-facing docs
  were swept to the canonical name (the name-churn surface dropped 428 → 222
  references, −48%) with a new *Migrating from `tmux-msg`* guide; the in-repo docs
  and the BookStack operator pages (Service Inventory, Release & Deploy) are in
  sync.

Deferred to v1.0 and beyond: the legacy-alias **hard-cut** (every `tmux-msg` /
`claude-msg` surface removed at v1.0 — #440 stays open until then); the
`mcp-*-tmux-msg` control-macro identifier rename (#480); and the public GitHub
mirror, which stays private until the v1.0 launch.

The name is settled, the scope is drawn, and the substrate says what it is — the
road to v1.0 starts from a coherent baseline.

### Documentation

- **Phase 4 docs-prose rebrand `tmux-msg` → `tmux-tell` (#440).** The
  operator-facing documentation is swept to the canonical name across ~15 files
  (README, `docs/reference.md`, the operator + agent manuals,
  why/observe-gate/security/diagnostic-playbook/operator-ux/…, CONTRIBUTING, the
  two `cmd/*/README.md`): bare project prose, binary-command examples, default
  paths, and repo URLs flip to `tmux-tell`. New `docs/reference.md` § *Migrating
  from `tmux-msg`* documents the env-var / path / binary-alias mapping + the `mv`
  recipes + the WARN names (`deprecated_env_var_used` / `legacy_data_path_in_use` /
  `deprecated_surface_used`) + the v1.0 hard-cut. The MCP server + tool-name doc
  refs are flipped to `tmux-tell` to match #481 (Phase 2.5's MCP rename), so a
  fresh-install operator reading the docs hits the live tool names; the
  `mcp-*-tmux-msg` control-macro identifiers are left as-is pending #480. ADRs stay
  frozen as point-in-time records (with a one-line historicity note added to
  `docs/adr/README.md`). The operator-facing complement to Phases 1–3's
  code/systemd/env/path substrate.

- **ADR-0014: tmux-tell scope — IS / IS NOT / SSH-back-tunnel (#441).** Codifies
  the project-scope-fence in operator-ratified form: an 8-item IS list (peer-style
  TUI-paste bus, observe-gate, SQLite persistence, substrate-vs-adapter boundary,
  hook-context delivery, MCP server surface, host-local trust, adapter-axis
  extensibility), a 6-item IS NOT list (generic broker, real-time streaming,
  multi-tenant, web UI, E2E encryption, non-LLM consumers), and SSH-back-tunnel
  as the planned-but-distinct cross-host reach mechanism that composes with
  host-locality rather than replicating the bus. **Decision-by-omission
  discipline lands with the ADR**: "X is out-of-scope per ADR-0014" becomes
  the default answer to "should we add X?" unless the proposer names a
  load-bearing reason X falls within the IS list. Sibling discipline to the
  issue-level scope-fence at the project level — burden of proof flips from
  rejecter to proposer.

### Changed

- **Phase 2 operator-surface rename `tmux-msg` → `tmux-tell` (#440).** Engineer's
  Phase 1 (#474) made the Go binaries self-name `tmux-tell-claude` /
  `tmux-tell-codex` and generate `tmux-tell-<adapter>-mailman@` unit names;
  this lands the matching operator-surface: systemd unit template FILES
  renamed to `init/tmux-tell-<adapter>-mailman@.service`; `install.sh`'s
  binary, unit-template, and `cmd/` references on the new name (with a
  Phase-2 migration block that stops + disables any active legacy
  `tmux-msg-<adapter>-mailman@<agent>.service` instances and re-enables
  the `tmux-tell-<adapter>-mailman@<agent>.service` equivalents during
  install — closing the dual-delivery hazard that would otherwise arise
  from two mailmen polling the same DB, sibling shape to #443 Obs1); and
  `deploy.yml`'s smoke + doctor invocations on the new binary names. The
  `docs/reference.md` operational command examples flip to the new names;
  bare project-prose ("tmux-msg is a substrate", title, MCP wire-surface
  tool names like `tmux-msg.send`) is held for Phase 4 (Herald). The
  Forgejo repo rename `frankenbit/tmux-msg` → `frankenbit/tmux-tell`
  follows this merge as a separate operator-surface step (Forgejo
  auto-308-redirects old URLs); `~/.claude.json` MCP server name update
  follows that. Phase 3 (Engineer — `CLAUDE_MSG_DB` env-var, DB path
  migration, DeprecatedAlias chain entries) and Phase 4 (Herald —
  README + bare-prose sweep + BookStack) remain on the roadmap.

### Fixed

- **`uninstall.sh` MCP-removal hint + path refs are rename-aware (#476).** The
  `claude mcp remove` hint now names `tmux-tell` with the legacy `tmux-msg`
  fallback, and the `--purge` datadir resolves whichever of
  `~/.local/share/{tmux-tell,tmux-msg}` actually exists — so uninstall stays
  correct on both pre- and post-rename chambers (Phase-4 fast-follow to #475's
  review).

## [0.17.2] — 2026-06-15

v0.17.2 closes loose ends from v0.17.1's rapid cycle. Four fixes:

- **`register` no longer silently fences queued messages on delivery_mode flip
  (#390).** If switching an agent from `hook-context` → `paste-and-enter` (or
  back) would leave `N > 0` queued messages stuck below the new mailman's
  backlog floor, `register` now errors and asks you to pick
  `--purge-stale-queue` (ack them) or `--keep-stale-queue` (leave them
  visible). `inbox` marks fenced rows `(backlog-fenced)` so you can see them;
  a new `backlog_fenced` JSON field carries the same signal for scripts. The
  substrate never auto-decides on your behalf — the disposition is your call.
- **`delivered_in_input_box` warning rate dropped 97.6% (#387).** The
  cursor-anchored input-emptied verify-signal that shipped in v0.16.1 (#369)
  reduced the warning count from 84/24h (pre-fix baseline) to 2/24h on
  alcatraz. The single-paste demote in v0.17.1 (#446) likely contributes too,
  but the residuals both predate it, so attribution stays cleanly with
  cursor-anchor as primary.
- **`release.yml` now recognizes `feat!:` / `fix!:` breaking-change shortcuts
  (#407).** Conventional Commits allows two forms — the `BREAKING CHANGE:`
  body footer (already handled) and the `<type>!:` title shortcut (was
  missed). A commit titled `feat!: foo` used to silently fall through to a
  patch bump; it now correctly maps to minor (pre-1.0; will be major
  post-1.0).
- **CHANGELOG entry convention codified in `CONTRIBUTING.md` (#454).** The
  style we've been using for entries — crisp headline + issue/PR links,
  detail belongs in the PR body, every release gets a narrative prelude +
  `Headlines` — is now documented contributor-discipline. The §Release cuts
  section also got modernized for the four-workflow auto-cut chain from
  v0.17.0.

Deploy notes: both adapter binaries (`tmux-msg-claude` and `tmux-msg-codex`)
now roll in one deploy cycle (#436).

### Documentation

- **Post-deploy rate verification: cursor-anchor verify-signal reduces
  `delivered_in_input_box` warnings 97.6% (#387).** Sampled alcatraz mailman
  journal 24h post-deploy (Jun 14 22:18 → Jun 15 23:05): **2 WARN events**
  against the pre-fix baseline of **84 events / 24h** (2026-06-12 probe). Both
  fixes contribute: #369's cursor-anchor input-emptied signal (deployed Jun 14)
  eliminated the dominant mid-turn false-negative class; #446's single-paste
  demote (v0.17.1, deployed Jun 15 22:00) addressed the standalone-Header-submit
  race. The 2 residual events occurred before the #446 deploy (targets: lookout,
  engineer; adapter: claude). Rate floor confirmed; issue closed as verified.

- **CHANGELOG entry convention codified + §Release cuts modernized (#454).** The
  density convention from #391's distillation — per-entry crisp headline + refs
  (detail in the PR body), the per-release narrative prelude + `Headlines:` (the
  `release-draft.yml` extraction surface, #427), and forward-living-comprehensive
  (#426) — is now contributor-discipline in CONTRIBUTING §How we work + a
  §Release-cuts step-2 prelude check; and §Release-cuts steps 7–8 are brought in
  line with #418's four-workflow auto-chain (no more manual `git tag && git push`).
  Part 3 of #391; the routing-principle ADR is tracked in #462.

### Changed

- **`register` requires an explicit disposition when a delivery_mode flip orphans
  queued messages (#390).** Flipping an existing agent's `delivery_mode` (e.g.
  `hook-context` → `paste-and-enter`) left its pre-flip queued messages silently
  fenced below the new mailman's backlog floor — `queue=2`, `mailman_running=true`,
  nothing delivered, reads as a bug; the operator had to find + run
  `inbox --ack-all` by hand (witnessed on the Lookout flip after the #360 deploy).
  Now a flip that would orphan `N > 0` messages **requires** one of two new
  `register` flags: `--purge-stale-queue` (ack them — they were emitted under the
  old delivery semantics) or `--keep-stale-queue` (leave them queued, visible as
  backlog-fenced). Without a flag the flip errors and names the count; a zero-orphan
  flip or a same-mode re-register (a chamber restart) proceeds untouched. `--force`
  stays orthogonal (it authorizes overwriting the registration, not a queue
  disposition). The substrate never unilaterally discards or re-routes
  operator-addressed messages — the operator-explicit flip is the signal, the
  disposition is the operator's call (auto-purge / auto-redeliver deliberately
  rejected). `inbox` now annotates fenced rows as `queued (backlog-fenced)` in text
  and carries a stable `backlog_fenced` boolean on every JSON row for programmatic
  consumers. See `docs/reference.md` § Delivery modes › Flipping delivery_mode.

### Fixed

- **`release.yml` recognizes `<type>!:` breaking-change title shortcut (#407).**
  Conventional Commits 1.0 allows two equivalent forms for breaking-change
  signaling: the `BREAKING CHANGE:` body footer and the `<type>!:` title
  shortcut. The parser already mapped the footer to a minor bump (pre-1.0
  suppression per the CHANGELOG cadence convention); a `feat!: …` titled
  commit **did not** match the existing `^feat(\(.*\))?:` regex (the `!` breaks
  the literal-colon match), so a range with only `<type>!:` titled commits and
  no other `feat:` commits would silently bump to **patch** instead of minor.
  Smoke-witnessed on a synthetic `feat!:` commit against `v0.17.1..HEAD`:
  old parser → `patch` + "no feat: commits since v0.17.1"; new parser →
  `minor` + "BREAKING CHANGE title shortcut (<type>!:) detected (pre-v1.0
  suppressed to minor)". The new check covers any lowercase `<type>!:` (feat,
  fix, chore, etc.) per the spec, sits between the `BREAKING CHANGE:` footer
  check and the `feat:` title check, and shares the pre-1.0-suppressed-to-minor
  mapping. Closes Surveyor's #406 non-blocking follow-up.

## [0.17.1] — 2026-06-15

Substrate-hygiene fast-follow after v0.17.0's cut-chain ship. The first
deploy-lane exposed codex-adapter coverage gaps and delivery-substrate residues
the cut-chain itself didn't carry; this cut closes them in-cluster — and,
fittingly, exercises `release-draft.yml`'s own empty-prelude honest-fail (#427)
as the recovery surface for its own draft.

Headlines:

- **Codex adapter substrate parity (#436 / #438 / #443 Obs1).** Deploy now rolls
  BOTH adapter binaries — a new `restart-mailmen` sub-primitive makes a freshly
  installed codex binary actually take effect on the running mailman (#436);
  install.sh's codex bootstrap branches on the agent's CURRENT `delivery_mode`
  instead of force-writing hook blocks (#438); and `doHookContext` reads
  `delivery_mode` to no-op when the toml is stale (#443 Obs1) — closing Lookout's
  witnessed double-arrival regardless of *why* the toml diverged.
- **Single-paste delivery — demote #336's framed paste (#446, supersedes #336,
  closes #389).** Every message now pastes as one buffer + Enter, like short
  messages always did; the separate-Header paste event — and the #389
  standalone-submit window it opened — is structurally gone, with regression
  coverage for codex multi-block collapsed-paste submit pinned alongside
  (#443 Obs2).
- **`release-draft.yml` empty-prelude honest-fail + `workflow_dispatch` recovery
  (#427).** Distinguishes section-not-found from section-has-no-prelude with a
  substrate-claim-naming error, and adds a retry trigger so the operator can
  re-run the draft after fixing the CHANGELOG without re-merging the release-prep
  PR — the recovery surface this very prelude was authored against.
- **`release.yml` PR-body template tells the real post-merge story (#425).** The
  release-prep PR body + the file-header comment drop the stale "deferred to
  v0.17.1 / operator handles manually" prose for #418's four-workflow auto-chain.
- **CHANGELOG discipline cleanup (#391).** v0.1.0–v0.15.1 distilled to the
  prelude + `Headlines:` + load-bearing-bullets exemplar (~217 KiB → ~130 KiB)
  with release-tag footnotes wired for all 20 versions; v0.16.0 / v0.16.1 /
  v0.17.0 left as the density exemplars + canonical-comprehensive surface
  per #426.

Plus the substrate-hygiene companions spun off while closing the cluster: the
truthful-toml hook-block rewrite-on-flip (a #443 Obs1 cosmetic follow-up),
MCP-env wiring for a fresh paste-served codex chamber (#453), and the
release-prep derive-script's backtick over-escaping (#459).

Deferred to v0.17.2 and beyond: #443's umbrella stays open for Observation 1's
codex-config delivery (#384 / #438 territory), the Part-3 CHANGELOG-convention
codification (#454), and the remaining open v0.17.1-milestone items (#450).

A fast-follow that hardens the codex adapter toward parity with claude and pays
down the cut-chain's own first-run residue — including, recursively, the draft
that ships it.

### Added

- **Regression coverage + characterization for codex multi-block collapsed-paste
  submit (Observation 2 of #443).** No behavior change — the #401
  settle-until-empty-input resubmit loop already handles N staged collapsed
  blocks correctly; this pins *why* via an operator-witnessed pane probe
  (2026-06-15) and two `TestPasteStillInInput` cases. The probe confirmed,
  dual-axis: (pane-side) codex stages all collapsed blocks on ONE logical input
  row after a SINGLE `› ` sentinel (`[Pasted Content N][Pasted Content N] #2…`),
  so the detector's bottom-most-sentinel scope (#402) sees every staged marker —
  no early false-negative on a multi-block composer; and (model-side, confirmed
  by the codex chamber) a single Enter on a ready composer submits the WHOLE
  frame in ONE model turn with no markers dropped. This is codex's two-phase
  *readiness* mechanism (Enter consumed until the composer settles), NOT
  placeholder-count == Enter-count — which is why the loop stops on the
  empty-input signal and never over-sends a blank follow-up turn (a fixed-N
  "count markers, send N Enters" approach would have fired extra Enters into the
  emptied/working composer). Closes Observation 2 of #443; the umbrella #443
  stays open for Observation 1 (codex-config delivery, #384/#438 territory).

### Changed

- **Single-paste delivery for all messages — demoted #336's header-first 3-part
  framed paste (#446, supersedes #336, closes #389).** A large message used to
  paste as three separate `tmux paste-buffer` events (Header / Body / Footer) so
  the short frame stayed inline-readable when a large Body collapsed in the
  recipient TUI. The whole message now pastes as a SINGLE buffer + Enter, like
  every short message always did. Operator's substrate-economy call: the framing
  added moving parts without proportional value (the message expands in the
  transcript on submit anyway, so the upfront-Header benefit is marginal; the
  Footer only repeated the header's id; message bounds are legible without it),
  and the separate-Header paste event opened the #389 standalone-submit window
  (the Header could submit on its own before the Body, forcing a manual
  re-retrieval). A decisive 2026-06-15 codex probe confirmed the framing's #336
  visibility benefit *does* survive on codex (collapse is size-triggered, so a
  short Header stays literal) — but the surviving benefit didn't outweigh the
  cost. **#389 is structurally closed**: with no separate Header paste event there
  is no standalone-submit window, so the trailing-newline escape candidate
  (carried from #430) is no longer needed. Unchanged: the #160 `· 2.3k` header
  byte-marker (only the *framing* trigger was coupled to the threshold — the
  length suffix still rides in the header), the #336 cursor-anchored
  input-emptied verify, and the #401 codex resubmit loop (a large single Body
  still collapses on codex and is handled there).

### Fixed

- **`release.yml` PR-body template describes the four-workflow chain (#425).** The
  release-prep PR body (and the matching file-header comment) still emitted the
  v0.17.0-MVP "post-merge tag/release/deploy deferred to v0.17.1, operator handles
  manually" prose; after #418 landed the chain in v0.17.0 it was stale on every cut
  (witnessed on #424). Now describes the auto-chain: merge → `release-draft.yml`
  draft → **Publish** → `release-publish.yml` → `deploy.yml`.

- **Codex bootstrap is paste-aware (#438).** install.sh's full `--adapter=codex`
  bootstrap unconditionally ran `codex-install`, whose register step force-set
  `delivery_mode=hook-context` — flipping a paste-served codex chamber (Lookout,
  paste-capable since #360) back to hook-context and writing the hook blocks that
  cause the #443 Obs1 duplicate delivery. The bootstrap now branches on the
  agent's CURRENT delivery_mode (read via `whoami`'s new `MODE` line): a
  hook-context chamber still gets `codex-install` (hook config), while a
  paste-served chamber gets its systemd mailman enabled + restarted (the claude
  sibling-shape, #410) with its mode preserved and no hook blocks written.
  `enable-linger` now runs on the codex bootstrap path too (a paste-served codex
  mailman needs it to persist at boot, same as claude). `whoami` now reports
  `delivery_mode` (a text `MODE` line + JSON field). Existing delivery_mode is
  preserved across bootstrap (`discover`'s `UpsertAgent` only updates the pane).
  MCP-env wiring for a *fresh* paste-served codex chamber is tracked separately
  (#453).
- **Codex hook-context path no longer double-delivers for a paste-served agent
  (#443 Obs1).** When a codex agent's `delivery_mode` is flipped DB-side to
  `paste-and-enter` but its `~/.codex/config.toml` still carries the
  `UserPromptSubmit`/`SessionStart` hook blocks (stale from a prior hook-context
  mode — #438's bootstrap registers them unconditionally), both delivery paths
  fired for the same queued message: the hook claimed+presented it AND the
  mailman pasted it, double-arriving at the chamber surface (the bus DB shows one
  clean `delivered_at`, so the duplicate was invisible bus-side and visible only
  to the chamber — operator-witnessed on Lookout). `doHookContext` now reads the
  agent's `delivery_mode` and no-ops when it is not `hook-context`: the DB mode is
  the single source of truth and the toml hook block is demoted to a trigger that
  defers to it, so the mailman paste is the single delivery regardless of *why* the
  toml is stale (missed rewrite, manual edit, bootstrap staleness, restart drift).
  The skip is user-silent (the operator deliberately flipped the mode) but emits a
  greppable `WARN hook_context_skipped_paste_mode` so a stale toml is discoverable
  from the journal (same silent-to-chamber / observable-to-substrate shape as
  `WARN control_command_unsupported`, #419). Keeping the toml itself truthful on
  every flip (rewriting the hook blocks) is cosmetic once this guard lands and is
  tracked as a follow-up. Obs2 (multi-collapse Enter semantics) closed separately
  in #444.
- **Deploy chain now rolls BOTH adapter binaries, effectively (#436).** The
  release builds `tmux-msg-claude` and `tmux-msg-codex`, but `deploy.yml`
  hardcoded `--adapter=claude` — so every cut shipped the codex binary a version
  behind (caught at v0.17.0: claude → v0.17.0 while codex sat at the prior day's
  build, silently lagging codex-side fixes like #419). The deploy now adds a
  codex install step (`--adapter=codex --no-bootstrap` — no second
  refresh-all-mcps wave, no re-prune) and the post-deploy smoke asserts BOTH
  adapter versions so a future per-adapter lag is visible in the job log. Crucial
  half: a freshly-installed binary does NOT take effect on an already-running
  mailman (the daemon holds the replaced inode until restarted — the #393
  lesson), and `--no-bootstrap` skips bootstrap's per-agent restart. New
  `tmux-msg-<adapter> restart-mailmen` sub-primitive (enumerates the adapter's
  running mailman units and restarts each via #410's `restartMailman`; idempotent)
  closes that — install.sh's `--no-bootstrap` path now invokes it, so the codex
  binary is *effective*, not just present. Also drops the stale pre-#360
  install.sh comment claiming codex has no systemd mailmen. The codex bootstrap
  branch still registers hook-context (a separate staleness) — tracked in #438.
- **`release-draft.yml` honest-hard-fail on empty narrative prelude +
  `workflow_dispatch` recovery trigger (#427).** Witnessed during v0.17.0
  cut 2026-06-15: the auto-extractor returned the misleading "CHANGELOG
  section not found" error when the section was actually found but had no
  narrative prose before the first `### ` subsection. Distinct now:
  empty-prelude case emits a substrate-claim-naming error
  ("`## [vX.Y.Z]` section has no narrative prelude before the first
  `### ` subsection — release-draft.yml requires a narrative + headlines
  shape per the canonical-substrate-vs-curated-surface contract per
  #426") with pointer to v0.16.0 / v0.16.1 as the convention exemplars.
  Adds a `workflow_dispatch` trigger with a `tag` input so the operator
  can retry release-draft.yml after fixing the underlying issue, without
  re-merging the release-prep PR. Closes #427's forward-watch.

### Documentation

- **CHANGELOG discipline cleanup — brevity pass + version-header link wiring
  (#391).** Distilled the ancient release sections (v0.1.0–v0.15.1) to the exemplar
  shape (narrative prelude + `Headlines:` digest + load-bearing-facts-plus-link
  bullets), wired release-tag footnotes for all 20 release versions, and fixed the
  stale `[Unreleased]` compare-link (~217 KiB → ~130 KiB). v0.16.0 / v0.16.1 /
  v0.17.0 left untouched as the density exemplars + the canonical-comprehensive
  surface per #426. Forward-discipline codification (CONTRIBUTING convention +
  #284 pre-cut check) deferred to #454.

## [0.17.0] — 2026-06-14

The Release-engineering cluster: substrate-empirical first-deploy-lane
work that built the tmux-msg cut + deploy chain end-to-end and
hardened the substrate against the chamber-paste-substrate races that
the v0.16.0 + v0.16.1 codex-adapter work surfaced once Lookout's codex
chamber started carrying production traffic.

Headlines:

- **Four-workflow cut chain — `release-draft.yml` + `release-publish.yml`
  alongside the existing `release.yml` + `deploy.yml` (#418).** Forgejo's
  release UI becomes the canonical-publish-substrate: operator merges
  the release-prep PR, reviews the auto-created draft, clicks **Publish**;
  Forgejo creates the tag, fires `release: published`, and the deploy
  chain auto-fires. No CLI `git tag && git push` — the manual step
  evaporates at the tool-axis when the substrate routes through the
  canonical surface.
- **Phase 1 host-mode deploy runner (#392 / #393).** Dedicated
  `forgejo-runner-alcatraz-host.service` systemd unit + the
  `/srv/scripts/deploy-tmux-tell.sh` wrapper as a single NOPASSWD
  surface (the wrapper validates the runner workspace + the
  `install.sh` integrity before exec — narrowing the privileged-exec
  blast radius vs. authorizing `install.sh` directly). `deploy.yml`
  workflow_dispatch lands the binary + bootstraps in one operator
  trigger; `doctor` runs at the smoke step (soft-fail per #415, the
  first-deploy-lane substrate-empirical discipline pin's
  conservative-then-soften half).
- **Codex `/mcp` control-message session-break closed — `Profile.
  SupportsMCPSlashCommand` (#419).** A `refresh-all-mcps` cascade
  used to paste `/mcp disable tmux-msg` literally into Codex chambers'
  prompts (Codex CLI has no `/mcp` slash command), polluting the input
  + breaking the session. Per-adapter capability flag + sentinel +
  `strings.Fields` first-token matcher gate this cleanly; codex chambers
  log a structured WARN + mark the message delivered without pasting.
  Broader per-(command, adapter) compat tracked in #420 for the v0.18.x
  cycle.
- **First-deploy-lane substrate-empirical learning surfaces, closed
  in-cluster.** `bootstrap` now `enable` + `restart`s mailmen so deploy
  cycles them off the deleted pre-install inode (#410); `doctor`
  softens to advisory while #411 + #414 are open (#415); the
  release-draft body extractor lifts the narrative-prelude from
  CHANGELOG.md as the operator-facing curated surface, leaving per-PR
  detail canonical in CHANGELOG.md @ tag (#426); the release workflows
  swap to a `RELEASE_TOKEN` repo secret because Forgejo Actions' auto-
  token doesn't propagate declared `pull-requests: write` /
  release-create scopes (#422); `install.sh`'s top comment + the
  `--no-bootstrap` next-steps echo align with the post-#410 substrate
  truth (#429); BookStack page 193 "Release & Deploy Procedure"
  captures the full cut + deploy substrate for future operators (#428,
  via Herald).

Plus the substrate-hygiene companions: #407 (`feat!:` / `fix!:`
title-shortcut parser deferred from #394), #411 + #414 (codex
MCP-restart-path + paste-prompt-readiness gates, blocking restoration
of `doctor` hard-fail), #420 (broader per-(command, adapter)
slash-control compat surface), #423 (dedicated least-privilege
release-bot service-account to replace the master PAT in
`RELEASE_TOKEN`), #425 (release.yml PR-body template prose
cleanup), #427 (release-draft empty-narrative-prelude hard-fail,
fast-followed in this cut's [Unreleased] section).

**Deferred to v0.17.1 and beyond.** The framed-paste Header
standalone-submit race operator surfaced during the cut session
(#430 — backslash-escape on Header's trailing newlines) goes to
the next cut alongside the broader codex slash-control compat
work (#420) and the dedicated release-bot user (#423).

The Release-engineering milestone closes with v0.17.0.

### Changed

- **Codex is now `PasteCapable` — paste-and-enter delivery (#360).** The
  `tmux-msg-codex` binary flips `Profile.PasteCapable` `false → true`, so a Codex
  agent registered with the default delivery mode now receives messages pasted
  into its pane like Claude, instead of only via `hook-context`. This lands as
  the derivative of #336: #322 taught the observe-gate to read Codex's `› `
  sentinel + cursor (so it defers while a Codex operator is typing — the #323
  clobber premise is dissolved), and #336 replaced the collapse-fragile
  token-match verify with a cursor-anchored input-emptied signal that confirms
  Codex deliveries even when a >1KB paste collapses to `[Pasted Content]`. The
  serve-time paste-incapable guard is **kept and generalized** (#323 → #360): it
  no longer means "this adapter is Codex" but "this adapter's Profile signals it
  can't be observed for paste-safe delivery" — Codex now passes it; it remains
  the safe-default force-defer for any future paste-incapable adapter. Existing
  Codex agents already registered `hook-context` are unaffected (the mode is a
  per-agent column); `hook-context` stays available as the no-paste alternative.
  **Operator note:** Codex's post-submit *dual-`›` visual* (the submitted prompt
  lingers while a new empty input opens below + the cursor jumps down) is
  cosmetic — the message did submit; see docs/reference.md §Codex.
- **Mailman unit templates add `StartLimitBurst=5` + `StartLimitInterval=60s`
  ([alcatraz-infra#40](https://git.frankenbit.de/frankenbit/alcatraz-infra/issues/40)).**
  Belt-and-suspenders against the restart-flood class behind
  [alcatraz-infra#39](https://git.frankenbit.de/frankenbit/alcatraz-infra/issues/39).
  v0.16.1's #338 + #340 substantively closed the original failure mode by
  preventing both the orphan unit (#338 disables on unregister) and the
  restart-loop (#340 exits with 0 on agent-not-found so `Restart=on-failure`
  doesn't trigger). The unit-template cap is insurance against future failure
  modes that exit non-zero in a tight loop: after 5 starts in 60s, systemd
  marks the unit `failed` and stops restarting until manual `systemctl
  --user reset-failed`. Same directives added to both adapter templates
  (`tmux-msg-claude-mailman@.service` + `tmux-msg-codex-mailman@.service`)
  for symmetry.
- **`ping` exit code is now keyed on the reachability class — #366.**
  `pingExitCode` previously mapped on the raw probe state (`delivered`→0,
  `timeout`→`EX_TEMPFAIL`, `failed`→`EX_UNAVAILABLE`). It now maps on the #366
  `class`: `reachable`→0, `pending`→`EX_TEMPFAIL` (75, retry may help),
  `unreachable`→`EX_UNAVAILABLE` (69, retry won't help). **Behavioral shift:**
  `mailman_down` and `stuck` (both `state=timeout`, previously `EX_TEMPFAIL`) now
  class `unreachable` → **`EX_UNAVAILABLE`** — a down or parked mailman won't
  self-heal on a retry, so tempfail over-promised recoverability.
  `backlog_draining` / `blocked_delivery` stay `EX_TEMPFAIL` (now via `pending`);
  `pane_dead` stays `EX_UNAVAILABLE`. Scripts branching on `ping`'s exit code for
  the mailman_down/stuck case should expect 69 where they previously saw 75.
- **Delivery verification keys off an input-emptied signal, not token-match**
  (#336). A paste that submits leaves the recipient's live input row empty —
  Claude clears it in place, codex opens a fresh empty input block below.
  Emptiness is read from the **cursor position** (the cursor sits at the
  sentinel column when the input is empty and moves past it once content is
  present), reusing the cursor-aware discriminator `AgentState` already uses
  (#69) rather than a plain-text scan. Cursor-anchoring is what makes the
  signal robust to placeholder ghost-text: codex paints a dim example prompt
  into an empty composer (the "idle ghost-text" state) that `capture-pane -p`
  renders as literal text — a plain-text emptiness check misreads it as a
  populated input and false-negatives the verify (caught by the #336 live
  probe before merge; the cursor stays at the sentinel regardless of
  ghost-text). The signal is also robust to paste-collapse (codex renders a
  large paste as `[Pasted Content]` even after submit, masking the verify
  token) and honest about mid-turn delivery (a queued Enter leaves the paste
  buffered in the input row with the cursor past the sentinel → correctly
  reported not-yet-delivered), replacing the token-match signal that both
  false-negatived on collapse and false-positived on a pasted-but-unsubmitted
  message whose token was literally visible in the input box. Falls back to
  token-match when the input row can't be anchored (cursor query failed or
  the cursor isn't on a sentinel row — pre-#336 behavior preserved there).
  Targets the dominant `delivered_in_input_box` warning class (~84/24h,
  predominantly mid-turn).

- **Delivery-failure notices are now a compact one line — #362.** When a
  message lands `failed` or `delivered_in_input_box`, the auto-notice back to
  the sender was a verbose six-line block (`:warning: Delivery failure / id /
  recipient / class / reason / body-preview`) that cluttered the pane (operator
  feedback). It's now a single greppable line —
  `:warning: <id> → <recipient> <class>: <reason> — resend <id>` (the
  `delivered_in_input_box` soft-fail renders as `unverified`). The original body
  is no longer inlined; full detail stays recoverable on demand via
  `track <id>` / `get <id>`, so compacting **relocates** verbosity to a query
  rather than dropping it. Same trigger, same `notify-on-*` knobs, same
  cap-exemption. The out-of-band hook channel + agent-discretion directions from
  #362 are deferred to #379 (gated on #336's hook-context-ack).

### Added

- **Release automation: full UI-driven cut loop — `release-draft.yml` +
  `release-publish.yml`.** Closes the v0.17.0 cut automation loop end-to-end
  using Forgejo's release UI as the canonical publish substrate (operator
  reviews + clicks **Publish**; no CLI tag-push). Four-workflow chain:
  - **release.yml** (existing, #394): `workflow_dispatch` → creates
    `release-prep/vX.Y.Z` PR with mechanical CHANGELOG transition + version
    determination.
  - **release-draft.yml** (new): triggers on the release-prep PR merging to
    main; extracts the version from the head branch name + the matching
    CHANGELOG section, creates a **draft** Forgejo release pre-populated with
    that content + the merge-commit as target.
  - **release-publish.yml** (new): triggers on `release: types: [published]`
    when operator clicks Publish; chains `deploy.yml` via `workflow_call`
    passing the release tag.
  - **deploy.yml** (existing, #393): gains a `workflow_call` trigger
    alongside `workflow_dispatch` so release-publish can chain it. Same
    `ref` input on both paths.
  Operator's only manual step in the cut becomes: review the release-prep
  PR + merge it; review the auto-created draft release + click **Publish**.
  Forgejo creates the tag from the draft; deploy fires automatically.
  Originally deferred from #394 to v0.17.1 per #406's MVP shape; folded in
  as a fast-follow 2026-06-14 evening per operator call ("no time pressure
  for the cut; better test surface from running the full automation chain").
  Substantively the evaporation-test pattern firing at the tool-axis: the
  manual `git tag && git push` step evaporates when we route through
  Forgejo's UI publish (the canonical-substrate-surface) instead of
  parallel-tracking with CLI.
- **Plan-first workflow for size/M+ work — [ADR-0013](docs/adr/0013-plan-first-workflow.md).**
  Dispatcher signals plan-first on substantial work; chamber composes the plan
  with a stable metadata header at `/tmp/tmux-tell-plans/<issue-N>-<title>.md`
  (atomic create, fail-loud on existing); reviewers read filesystem-local +
  post verdicts via tmux-tell bus; **APPROVED plan is archived to the work
  issue before implementation starts** (closes the `/tmp` loss window); a
  completion comment lands at PR merge, supersession comments handle plan
  revisions mid-implementation. Default-on for size/M+; default-off for
  size/S and below; both sides may override with explicit announcement.
  Surfaces architectural disagreements before code, at the cheapest revision
  moment. Alcatraz-local for now (all chambers share `/tmp`); multi-machine
  development would migrate to a different substrate.
- **Release-prep workflow — #394.** `.forgejo/workflows/release.yml` adds
  a manual `workflow_dispatch` trigger (`bump_override` + `dry_run` inputs)
  that determines the next version from conventional commits since the
  last tag (`feat:` → minor, `BREAKING CHANGE:` → minor pre-v1.0, else →
  patch; override wins), mechanically transitions `## [Unreleased]` →
  `## [vX.Y.Z] — DATE`, and opens a release-prep PR via the Forgejo API.
  Post-merge tag + Forgejo-release + deploy.yml dispatch automation
  deferred to release-publish.yml (v0.17.1 follow-up); for this cut the
  operator handles tag/release/deploy manually after merging the
  release-prep PR.

- **CI-driven deploy workflow — #393.** `.forgejo/workflows/deploy.yml` adds
  a manual `workflow_dispatch` trigger that runs on a dedicated
  `alcatraz-host` host-mode Forgejo runner (paired with #392's
  alcatraz-infra-side wrapper + runner setup), invokes the deploy wrapper
  (`--adapter=claude --prune-orphans`), then hard-fails on `doctor`
  divergence per #348's exit-code contract. Concurrency-queued at the
  workflow layer + wrapper-side flock for direct invocations. Codex
  adapter stays operator-manual for MVP; first-deploy smoke gated on
  alcatraz-infra Phase 1 runner setup (binary install + visudo +
  registration + `systemctl enable`).

- **`install.sh` becomes a substrate-honest hard-cut — #349 Fix 2.**
  Adds a `bootstrap` subcommand to the binary + a new orchestration path
  in `install.sh` so an operator gets a fully-wired bus in one
  invocation instead of remembering a manual post-install ritual. The
  bootstrap path runs as the operator (install.sh drops privs) and
  fires six steps: (1) `systemctl --user daemon-reload`, (2) stale-DB
  detect — if the pre-#308 `/var/lib/tmux-msg/messages.db` is the only
  DB present, delegate to `db migrate` (#349 Fix 3); if both legacy
  AND user-home default exist, abort, (3) `discover` to populate the
  agents table from the current tmux state, (4) `systemctl --user
  enable` followed by `systemctl --user restart` per non-hook-context
  agent (the restart is needed because `enable --now` is a no-op on an
  already-active unit, leaving the deleted pre-install inode running
  post-deploy — see the #410 ### Fixed entry for the substrate-empirical
  witness), (5) orphan walk of
  `~/.config/systemd/user/` for `tmux-msg-<adapter>-mailman@<NAME>.service`
  instance units whose `<NAME>` isn't in the freshly-discovered agents
  table — print by default, disable with `--prune-orphans` (composes
  with #338 for the prevention side of the alcatraz-infra#39
  ghost-tenant pattern), (6) `refresh-all-mcps` so chamber MCPs rebind
  to the freshly-installed binary + canonical DB. `install.sh
  --no-bootstrap` opts out of steps 1-6 and prints the historical
  manual next-steps for operators who want full control. `agents
  --format json` gains a `delivery_mode` field so the bootstrap (and
  future filtered consumers) can skip hook-context agents in mailman
  iteration without a second lookup.
- **`tmux-msg-claude db migrate <new-path>` atomic helper — #349 Fix 3.**
  New CLI sub-primitive that wraps the WAL-safe DB move recipe documented in
  v0.16.1 into one command: (1) validate destination, (2) stop per-agent
  mailmen via `systemctl --user`, (3) `PRAGMA wal_checkpoint(TRUNCATE)` on
  the source, (4) `mv` source → destination (with a cross-volume copy
  fallback for EXDEV), (5) clean source `-wal` + `-shm` sidecars, (6)
  restart per-agent mailmen, (7) fire `refresh-all-mcps` against the
  destination so chamber MCPs rebind to the new inode, (8) self-verify
  by counting `messages` rows in the moved DB. `--dry-run` prints the
  plan without touching the filesystem or systemd. Hook-context agents
  are skipped on steps 2 + 6 (no mailman to start/stop). If the
  destination is **not** the user-home default the binary computes on
  its own, steps 6 + 7 are skipped with a warning — systemd-managed
  mailmen + chamber MCPs both resolve only the default path post-#308,
  so a bespoke destination needs foreground `serve` + manual MCP
  restart on the operator side. The command also warns when
  `$CLAUDE_MSG_DB` is set in the calling shell, since it can't rewrite
  rc files itself. Refuses to overwrite an existing destination
  (operator-typo guard) and refuses source-equals-destination.
- **`ping` surfaces a structured reason on UNREACHABLE — #358.** A timed-out /
  failed `ping` previously collapsed mailman-down, blocked-delivery,
  backlog-draining, a dead pane, and a parked (stuck) mailman into one opaque
  UNREACHABLE — but the operator's recovery differs per condition. The `ping`
  response (and the matching `tmux-msg.ping` MCP tool) now carry a closed-set
  `reason` (`pane_dead` / `mailman_down` / `stuck` / `blocked_delivery` /
  `backlog_draining`) plus an `evidence` block (`mailman_active`, `queue_depth`,
  `current_state`, `stuck_reason`) on the UNREACHABLE path; the CLI renders it
  as a short suffix
  (`UNREACHABLE (mailman_down: mailman daemon not running; queue=1, state=unknown)`).
  Reuses existing substrate signals (`mailmanActive`, `RecipientQueueDepth`,
  `agents.stuck_reason`, the agent_state probe) — distinguishability is the
  contribution, no new substrate mechanism. Reason/evidence are omitted on the
  reachable path, so the OK wire shape is unchanged. (`last_delivered_at` /
  `mailman_idle_since` from the issue's example join `evidence` when #348 lands
  the `agents`-listing source for them.)
- **`ping` adds a coarse reachability `class` over the structured reason — #366.**
  #358's flat UNREACHABLE umbrella over-claimed brokenness for the healthy cases
  (a `backlog_draining` agent is plainly reachable — mailman up, pane live, just
  draining a queue with our probe behind in line). `ping` (and the
  `tmux-msg.ping` MCP tool) now carry a closed-set `class` on **every** path —
  `reachable`, `pending`, or `unreachable` — layered over the existing `reason`:
  branch on `class` for coarse reachability-routing, on `reason` for fine
  recovery-routing. The map is single-sourced (`reachabilityClass`): a confirmed
  delivery is `reachable`; `backlog_draining` and `blocked_delivery` are
  `pending` (substrate healthy and making progress — retry or wait); and
  `mailman_down` / `stuck` / `pane_dead` are `unreachable` (broken — operator
  must act). `blocked_delivery` classes `pending` **unconditionally**: a ping
  short-circuits before the observe-gate (it never pastes), so it can only mean
  "mailman alive but busy on a prior delivery," never a paste-incapable
  force-defer or a wedged gate. The CLI headline is the three-way `REACHABLE` /
  `PENDING (…)` / `UNREACHABLE (…)`, each failing line carrying a trailing
  retryability hint
  (`PENDING (backlog_draining: …) — retry or wait, the mailman is working`).
  Reason/evidence remain omitted on the reachable path, so the OK wire shape
  gains only the `class` field.
- **Diagnostic surface for MCP/DB-binding divergence — #348 (PR 1 of 2).** When a
  deploy moves the DB but doesn't restart the long-lived MCP server processes,
  those processes keep writing to the orphaned inode — invisible to `sqlite3` on
  the canonical path and to fresh mailmen, so a sender's `queued: N` and a
  recipient's `queue_depth: 0` are both "correct" and nothing flags the
  divergence. Three new read-only surfaces make it legible without `/proc`
  archeology:
  - **`tmux-msg.whoami_db`** (MCP tool) — the live server's own binding
    `{pid, binary_path, started_at, db_path, db_inode, db_deleted}`, read from
    `/proc` (the open handle, not a re-resolution that could mask the divergence).
  - **`tmux-msg-claude doctor`** (CLI) — walks every live `tmux-msg-claude`
    process, compares each one's open DB inode against the canonical DB, prints a
    per-process verdict, and exits non-zero on any divergence (orphaned inode,
    different inode, or a since-replaced `(deleted)` binary). Usable as a runbook
    gate.
  - **`tmux-msg-claude track <id> --canonical`** — opens the canonical XDG-default
    DB by name (ignoring `--db` / `$CLAUDE_MSG_DB`), the operator's ground-truth
    "is id X actually in the canonical DB?" query.

  All `/proc`-based and read-only (consistent with the existing `discover`
  walker; Linux substrate). `docs/diagnostic-playbook.md` gains a "post-deploy
  MCP-binding divergence" entry pointing at `doctor` as the triage primitive.
  The `agents`-listing mailman-activity fields (`mailman_last_delivered_at` /
  `mailman_idle_since`, which need a store migration) follow in PR 2.
- **`agents` listing surfaces mailman delivery-recency — #348 (PR 2 of 2, closes #348).**
  `agents` (CLI + the `tmux-msg.agents` MCP tool) now carries
  `mailman_last_delivered_at` — the RFC3339 time of the most recent delivery to
  each agent — so the operator can spot the "queued but mailman silent"
  divergence smell (non-zero `queued` + empty/old last-delivered) in one glance.
  The CLI text view renders it as a compact `MAILMAN` column (`2m ago` / `3h ago`
  / `never`). **Derived from `messages.delivered_at`, not a stored per-agent
  column** (the investigation found the source already exists + is retained
  forever by default) — so there is **no write on the mailman delivery hot path**
  and no second source-of-truth to drift; a read-only covering index on
  `messages(to_agent, state, delivered_at)` keeps the per-agent MAX cheap as the
  table grows. The same `RecipientLastDelivered` derive feeds the #363/#366
  ping-evidence slot (one substrate-property, two consumer surfaces). Closes the
  #348 observability arc opened by PR 1.
- **Header-first 3-part framed paste for large messages** (#336): a large
  message delivers as a Header / Body / Footer frame, each pasted as its own
  buffer, so the short `[Sender · … · id <id>]` / `[· id <id>]` bounds stay
  visible even when the body collapses in the recipient TUI. Small and quick
  messages are unchanged (single paste, no footer).
- **`-settle-delay` serve flag** plus per-agent `settle-delay` TOML knob
  (#360): operator-tunable pause between paste and the submit Enter, for an
  adapter whose TUI needs longer to ingest a (possibly collapsed) paste.
- **`ClearInput` clear-by-line-count** (#336, refined #360): the mailman's
  stranded-draft clear sends `clearPressesPerLine` (2) Ctrl+U per input line, so
  a multi-line draft on an adapter that clears line-by-line (codex) is fully
  cleared before the replacement paste. The press count was corrected from one
  to two per line under #360: codex clears a multi-line draft in ~2 presses per
  line (text-clear + line-join), so one-per-line under-cleared and left residual
  lines for the paste to compound with (P3, operator-substrate-witnessed in the
  #336 live-probe gate). Claude clears all on the first press, so its extra
  presses are harmless no-ops — adapter-agnostic over-clear, no per-adapter
  branch.

### Documentation

- **`install.sh` top comment + `--no-bootstrap` next-steps describe the
  `enable + restart` mailman shape (#413).** Stale `enable --now`
  references in the install.sh prelude + the `--no-bootstrap` operator
  hint predated #410's substrate change. `enable --now` is a no-op on an
  already-active unit and leaves the deleted-inode binary running
  post-deploy; the substrate-honest shape is `enable` followed by
  `restart`. Updated both surfaces to surface the substrate truth (#410
  reference inline) so future contributors don't re-teach the old
  conflation. Lookout flagged on PR #410 review (comment 67482).

### Fixed

- **`release-draft.yml` extracts the condensed narrative + headlines,
  not the full per-PR detail.** Witnessed during v0.17.0 cut + v0.16.x
  backfill 2026-06-15: a cluster release's CHANGELOG section runs ~25k
  chars (the per-PR detail under `### Added` / `### Changed` / `### Fixed`),
  which overwhelms the Forgejo release listing. The CHANGELOG's own
  convention is "narrative + Headlines bullets + Plus-the-companions +
  Deferred notes" at the top of each version section — that IS the
  operator-facing release-notes shape. The Python extractor now stops at
  the first `### ` subsection and appends a "Full per-PR detail" link to
  CHANGELOG.md at the tag for detail-readers. CHANGELOG.md stays the
  canonical comprehensive substrate; the release body becomes a curated
  surface that fits in one screen.
- **Release workflows use a repo-scoped `RELEASE_TOKEN` PAT for PR /
  release-draft creation.** First v0.17.0 cut attempt 2026-06-15 surfaced
  that Forgejo Actions' auto-issued `GITHUB_TOKEN` honors `contents:
  write` (the release-prep branch push works) but does NOT propagate
  `pull-requests: write` or release-create scope to the runtime token —
  `release.yml`'s PR-create POST and `release-draft.yml`'s draft-release
  POST both 403'd. Switched both to `${{ secrets.RELEASE_TOKEN }}`
  (the master/Bosun PAT stored as a repo secret). Substrate-honest
  reason: declared workflow permissions don't currently map to the
  runtime token's actual API scope on this Forgejo version; an
  explicit-secret path is the workable seam until that upstream gap is
  closed.
- **Codex `/mcp` control commands are skipped, not pasted as literal text
  (#419).** A `/mcp …` control delivery (e.g. the `/mcp disable tmux-msg` rows a
  `refresh-all-mcps` cascade fans out) to a codex agent has no matching slash
  command in the codex CLI, so it landed as literal text in the `›` prompt and
  broke the session — witnessed on Lookout during the first Phase-1 deploy. The
  mailman now skips delivering a `/mcp …` control command to an adapter whose
  `Profile.SupportsMCPSlashCommand` is false (codex): it marks the message
  delivered (consumed, not pasted) and logs a structured
  `WARN control_command_unsupported adapter=… agent=… id=… body=…`. Claude
  (which has `/mcp`) is unchanged. This is the narrow Option-A fix for the
  active breakage; the broader per-(command, adapter) compat surface (codex's
  mixed `/cost` / `/compact` / `/rename` / `/clear` support) is tracked in #420.
- **`bootstrap` restarts mailmen so deployed binaries actually take
  effect.** First-deploy-lane smoke on alcatraz 2026-06-14 (#393's
  deploy.yml against a live cluster) surfaced the substrate gap:
  `install.sh` rebuilds + replaces the `tmux-msg-claude` binary, but
  bootstrap's step-4 `systemctl --user enable --now` is a **no-op on
  an already-active mailman** — so the mailman process kept running
  the now-deleted-inode pre-install binary indefinitely, and `doctor`
  correctly flagged DIVERGENCE on every deploy. Step 4 now runs
  `systemctl --user enable` (without --now) followed by
  `systemctl --user restart` per non-hook-context mailman, which
  unconditionally cycles the process so it picks up the canonical
  on-disk binary. The new `restartMailman` helper in
  internal/cli/systemctl.go mirrors `startMailman` / `stopMailman`
  shape + carries the substrate gap rationale inline. Doctor-clean
  post-deploy state is now structural, not coincidental.

- **`deploy.yml` + `release.yml` aligned with Forgejo Actions schema
  validator (#393 / #394 fast-follow).** First-dispatch smoke surfaced
  4-class schema rejections: `gitea.*` → `github.*` (Forgejo aliases the
  namespace), `timeout-minutes` removed (the runner's instance-level 3h
  job-timeout is now the upper bound — substantive **weakening** from
  the workflow's previous 10-minute cap; deploys exceeding ~10min should
  be flagged for follow-up since they exceed the original design intent),
  `run-name` removed (cosmetic; tripped validator), top-level
  `concurrency:` removed (wrapper-side `flock --nonblock` provides
  fail-fast concurrency gate at the substrate-honest level; release-prep
  branch-already-exists API failure provides natural gate for release.yml).
  Schema-compatibility notes added to both file headers naming the
  constraint for future contributors.

- **Codex paste-and-enter no longer silently drops large messages (#401).**
  A codex paste that collapses to `[Pasted Content N chars]` needs a SECOND
  Enter to submit: the first Enter expands the collapsed block, the second
  submits it (a `tmux paste-buffer` quirk — operator-witnessed + Engineer-tested
  on Lookout). The mailman sent only one Enter, so >~1KB codex messages sat
  unsubmitted in the input — and the #336 cursor-anchor verify *false-positived*
  on them (codex parks the cursor on an empty sub-line while the `[Pasted
  Content]` lingers above), so the bus logged the drops as `delivered`. Both are
  fixed via a codex-supplied `PaneProfile.PasteCollapseMarker` (`[Pasted
  Content`; Claude's is empty → unchanged): while the marker is in the LIVE input
  the paste is definitively not-submitted (overrides the cursor-anchor), and the
  mailman re-sends Enter while it persists (Enter-on-empty is a safe no-op, so a
  resubmit racing an already-submitted paste is harmless) — bounded by the
  existing verify-retry budget. Real-path validated: a 2.5KB collapsed paste
  delivers in ~1.3s. Claude delivery is byte-unchanged. Supersedes #401's
  original settle-default framing — the failure is settle-independent.

### Documentation

- **BookStack: release & deploy procedure page — #428.** New
  [Release & Deploy Procedure](https://docs.saratow.net/books/tmux-tell/page/release-deploy-procedure)
  page in the *tmux-tell* book documents the post-v0.17.0 cut-and-ship path: the
  four-workflow chain (`release.yml` → release-prep PR → `release-draft.yml` →
  draft release → operator **Publish** → `release-publish.yml` → `deploy.yml`),
  the two operator touchpoints, the Phase 1 host-mode runner
  (`forgejo-runner-alcatraz-host.service`, `runs-on: alcatraz-host`), the
  `deploy-tmux-tell.sh` wrapper as the NOPASSWD security boundary, `RELEASE_TOKEN`
  (master-PAT stopgap, #423 tracks the least-privilege follow-up), the `doctor`
  soft-fail (#411/#414), and the canonical-substrate-surface routing discipline
  (#418/#426) — release UI = publish, `CHANGELOG.md`@tag = comprehensive, release
  body = curated narrative. Cross-links to the alcatraz-infra Service Inventory
  (host-mode runner unit family). Doc-only; no code or wire change.

## [0.16.1] — 2026-06-12

Fast-follow cluster from the v0.16.0 alcatraz deploy retro (alcatraz-infra#39
box-crash + post-deploy observations). Four substrate-hygiene fixes that
prevent recurring the failure modes that surfaced once the v0.16.0 substrate
hit production: chamber-rename ghost units, mailman restart-loops on missing
agents, silent version mis-stamping at install, and the WAL-strand-on-mv
deploy-procedure gap.

Headlines:

- **`unregister` now soft-fails systemctl errors (#338)** so a user-systemd
  flake can't strand the agents-table row — the row IS authoritative state;
  the systemd unit is a downstream consumer.
- **`serve` exits cleanly when its agent isn't in the DB or has no `pane_id`
  (#340)**. systemd's `Restart=on-failure` treats exit 0 as success-and-done
  rather than restart-looping; the alcatraz-infra#39 SQLite-contention freeze
  is now structurally impossible.
- **`install.sh` actually version-stamps the binary it ships (#342)**. Three
  compounding gaps closed in one cut; `--version` after install now reports
  the real `git describe` value rather than a years-stale hardcoded default.
- **Docs: WAL-safe DB-move recipe (#343)**. The substrate-honest "`messages.db`
  always has invisible siblings; never move it alone" rule + the
  checkpoint-then-`mv` (or `.backup`-dot-command) recipe, with a forward-going
  expectation pinned to future deploy notes.

Composes with the still-pending v0.17.0 cluster (#348 diagnostic surface
gaps, #349 install.sh as substrate-honest hard-cut with `db migrate`
sub-primitive) born from the same investigation. v0.16.1 fixes the
*recurrence*; v0.17.0 will fix the *observability* + the *self-recovery*.

### Fixed

- **`install.sh` now version-stamps the binary it builds (#342).** Three
  compounding gaps closed:
  1. `internal/version/version.go`'s default flipped from `var Version =
     "v0.7.0"` to `"dev"`. Pre-#342 an unstamped binary silently reported
     a three-release-stale version that wasn't its own; now it reports
     `"dev"` (matching the long-standing doc-comment intent).
  2. `install.sh` no longer skips the build step on a stale `bin/$BIN_NAME`
     from an earlier tag — the pre-#342 `if [[ ! -x ... ]]` guard meant a
     `git pull` + `install.sh` installed yesterday's binary.
  3. `install.sh` builds via `make bin/$BIN_NAME` (which applies
     `LDFLAGS=-X internal/version.Version=$(git describe ...)`) instead of
     plain `go build` (which inherits the source-default). After this
     fix, `tmux-msg-claude --version` after a fresh `install.sh` always
     reports the current `git describe` value (release tag for a clean
     tag, `vX.Y.Z-N-gSHA` between tags). Surfaced during the v0.16.0
     alcatraz deploy where the installed binary reported `v0.7.0` until
     manual `make build` + reinstall.
- **`serve` exits cleanly on agent-not-found (#340).** When `tmux-msg-claude
  serve --agent NAME` finds no DB row for `NAME` (or the row exists but
  `pane_id` is empty), the substrate now exits with status `0` instead of
  `69` (UNAVAILABLE). The systemd unit template's `Restart=on-failure`
  treats `0` as success and stops restarting; the pre-#340 `69` was
  restart-looped every 2 seconds, and under enough orphan units the
  restart-flood hammered SQLite into the contention freeze that caused
  [alcatraz-infra#39](https://git.frankenbit.de/frankenbit/alcatraz-infra/issues/39).
  The log line tells the operator how to recover (`register --name … --pane …`
  or `discover`, then restart the unit). Composes with #338 as defense-in-
  depth: #338 prevents the orphan unit from existing in the first place
  (unregister cleans systemd); this issue prevents the flood-cause if one
  exists anyway. Tests `TestServe_ExitsCleanWhenAgentUnregistered` +
  `TestServe_ExitsCleanWhenPaneEmpty` pin the exit shape. New
  `docs/reference.md` §"`serve` exit codes" documents the matrix.
- **`unregister` soft-fails systemctl errors (#338).** A user-systemd flake
  (e.g. "Failed to connect to user bus") no longer hard-fails the unregister
  and leaves the agent row stranded. The DB row removal proceeds; the
  response surfaces `mailman: "warn"` + `mailman_error: "<systemd output>"`
  instead of the happy-path `mailman: "stopped"`. Substrate-honest framing
  per the issue: the agents-table row is authoritative state, and a unit
  that survives the cleanup is now caught by #340's
  serve-exit-on-missing-agent path. Mirrored across the CLI
  (`tmux-msg-claude unregister`) and the MCP surface
  (`tmux-msg.unregister`); both gain test coverage for the systemctl-fail
  path. The pre-#338 hard-fail behavior was the latent gap behind
  [alcatraz-infra#39](https://git.frankenbit.de/frankenbit/alcatraz-infra/issues/39)'s
  stale `tmux-msg-claude-mailman@visitor.service` surviving a chamber rename.

### Documentation

- **WAL-safe DB-move recipe (#343).** New `docs/reference.md` §"Moving the DB
  safely" documents the SQLite WAL invariant — `messages.db` always carries
  invisible `-wal` + `-shm` sidecars; a plain `mv messages.db` strands them
  and discards every commit since the last checkpoint. The recipe spells out
  the substrate-honest deploy procedure (stop mailmen → `PRAGMA
  wal_checkpoint(TRUNCATE)` → move → cleanup → restart), plus the `.backup`
  alternative for single-step atomic copies. Surfaced during the v0.16.0
  deploy where ~14 hours of bus history were stranded in an orphaned WAL at
  `/var/lib/tmux-msg/`. **Release-notes-touching-DB-path-moves** going
  forward must include the checkpoint step or use `.backup`.

- **DB-move recipe amended with `refresh-all-mcps` step (#349 Fix 1).** The
  v0.16.0 deploy retrospective surfaced a second substrate-state gap behind
  the `mv messages.db` footgun: chamber MCP servers are stdio-spawned by
  Claude Code at session start, NOT systemd-managed. The `systemctl --user
  stop/start 'tmux-msg-claude-mailman@*.service'` cycle in the WAL recipe
  cleanly cycles mailmen but leaves long-lived MCP servers running on the
  OLD DB inode (file handle survives `mv` since the dirent rename doesn't
  invalidate the open fd). Result: chamber MCPs write to a ghost inode
  invisible to the new path; mailmen read from the canonical path; substrate
  ends up in two-DB split-brain with no surface flagging the divergence.
  Recipe now adds step 5 (`tmux-msg-claude refresh-all-mcps`) firing the
  `mcp-restart-tmux-msg` macro per registered agent so each chamber's
  Claude Code re-initializes its tmux-msg MCP stdio against the current
  binary + canonical DB. **Release-notes touching DB-path moves must
  mention the `refresh-all-mcps` step explicitly** — it's not optional and
  not implied by "restart mailmen"; the substrate-honest deploy procedure
  has to call it out. Substrate-empirical provenance: 2026-06-12 post-v0.16.0
  investigation found 2+ hours of bus messages from one chamber stranded on
  a ghost inode (no operator-facing symptom until manual `pgrep -af
  'tmux-msg-claude mcp'` — and `pgrep -af 'tmux-msg-codex mcp'` for codex
  chambers — surfaced the long-lived processes). Substrate-vs-adapter note:
  the recipe addresses Claude-chamber MCP refresh via `refresh-all-mcps`;
  codex chambers need manual codex-CLI restart since the substrate's
  `mcp-restart-tmux-msg` macro is claude-only per #248 (B). Same Unix
  file-semantics invariant; different macro-delivery surface.

## [0.16.0] — 2026-06-12

The Foreign decks cluster: substrate-vs-adapter pane-observation work
surfaced by Lookout's (Codex chamber) onboarding 2026-06-11. Four
substrate-witness observations — `agent_state` probe blindness on
non-Claude panes, paste-and-enter clobbering operator input, slow
verify-token round-trips, and MCP-path sender-resolution gap — together
with Codex's sandbox-DB-write motivation, drove eleven merged PRs that
close the substrate-side substrate-vs-adapter pane-observation contract.

Headlines:

- **Per-adapter `PaneProfile` contract (#322).** Substrate-honest
  decoupling of the pane-state classifier (`AgentState` / `ObserveGate`)
  from Claude-specific constants. Three of four Foreign-decks observations
  reduce to per-adapter config; the fourth (verify-token robustness)
  defers to `#336` grounded in 2026-06-12 cross-adapter probe data.
- **Second CLI adapter `tmux-msg-codex` (#248).** Ships alongside
  `tmux-msg-claude`, proving the [ADR-0009](docs/adr/0009-hook-context-delivery-substrate-vs-adapter-boundary.md)
  substrate-vs-adapter boundary. Codex's hook-context delivery composes
  with the #249 helper without substrate change.
- **Default DB moved to user-home (#308).** XDG-honored resolution
  (`$XDG_DATA_HOME/tmux-msg/messages.db` or `~/.local/share/tmux-msg/messages.db`)
  replaces the system-global `/var/lib/tmux-msg/messages.db`. Codex's default
  sandbox can now write the DB without per-write operator escalation. **Hard
  cut** — operators with an existing DB must `mv` it to the new path once
  at deploy time.
- **Three-act adapter-correctness discipline closed.** Codified (#314
  register tool-schema substrate-neutral) → embodied (#280/#315/#326 binary
  Profile threading through usage/help/schema) → enforced (#324 CI guard
  forbids `tmux-msg-claude` literal in `internal/cli` outside `profile.go`).
- **Paste-incapable adapter force-defer (#323 narrow fix).** Mailman
  refuses to paste-and-enter to adapters with `PasteCapable=false`,
  preventing the clobber while `#322`'s `PaneProfile` refactor lands the
  substrate-uniform resolution.

Plus the substrate-hygiene companions: #258a (deferred-delivery `register`
trigger), #289 (`unregister` reciprocal of `register`), #290 (startup
DB-path log on `mcp`/`serve`), #299 (`paneNotFoundBackoff` overflow guard
base-agnostic + counter-reset test), #300 (`mailman_stuck` Prometheus
gauge), #311 + #312 + #320 (diagnostic-playbook + reference + Codex MCP
docs grounded in Lookout's substrate-witness observations).

**Deferred to v0.16.1 and beyond.** Orthogonal observations from the
cluster work (#319 gauge label leak, #327 codex env-propagation
investigation, #328 doc-comment parallels, #332 Claude-pane observe-gate
temporal-delta) go to v0.16.1. Substrate-hygiene follow-ups surfaced by
the 2026-06-12 alcatraz box-crash retro (#338 `register`/`unregister`
systemd-unit cleanup, #339 lazy `pane_id` refresh on drift, #340
exit-cleanly on agent-not-found) go to v0.17.0. The verify-token
robustness arc (#336) lands in the Hull-and-rigging milestone with its
own substrate-witness-grounded design pass.

The Foreign decks milestone closes with v0.16.0.

### Added

- **Per-adapter `PaneProfile` pane-observation contract (#322).** The `internal/tmuxio` pane-state classifier (`AgentState` / `ObserveGate` / `extractInputContent`) now reads its prompt-sentinel + compaction / awaiting-operator / status-line snippets from a process-global `PaneProfile` — installed by `cli.Run` from the adapter's `Profile.Pane` — instead of hardcoded Claude Code constants. `ClaudePaneProfile` (assembled from the canary-pinned constants) is the package default and what the Claude binary supplies, so every existing classification path is behaviour-preserving. The codex binary now supplies `CodexPaneProfile` with its substrate-verified `› ` sentinel (U+203A + a **regular** space, bytes `e2 80 ba 20` — **not** Claude's NBSP). This resolves the codex side of two Foreign-decks observations with **zero per-adapter logic**: `agent_state` now classifies codex panes (no more "prompt sentinel not found → unknown"), and the observe-gate correctly defers paste-and-enter while a codex operator is typing — the substrate-uniform resolution of the #323 interim force-defer. Verified against live `%9` captures (cursor at sentinel → idle; cursor past → awaiting-operator) and mutation-checked (reverting a runtime read to the bare const reproduces the clobber). Codex stays `PasteCapable=false` pending verify-token robustness (#336); its marker fields are intentionally empty pending characterization of codex's compaction / popup / status UIs. The per-adapter **Verifier** seam (#322 observation 2 — the slow/fragile verify-token) is **deferred to #336**: a 2026-06-12 probe session reframed it from a codex quirk into a cross-adapter verify-token fragility (paste-collapse + mid-turn), which wants its own design grounded in that data rather than a speculative seam here.
- **Static check: `TestNoClaudeLiteralInCLISource` forbids hardcoded `tmux-msg-claude` in `internal/cli` (#324).** Converts #280/#315's "route through `active.BinaryName`" convention into a CI-enforced invariant. Walks all non-test `.go` files in the package via `go/ast`, inspects only `*ast.BasicLit` STRING nodes (comments are skipped), and fails with the offending file+line if the literal appears outside `profile.go` (the one allowed source-of-truth for the BinaryName default).
- **Codex MCP path: document `TMUX_AGENT_NAME` env-block requirement (#320).** Codex's
  MCP host does not propagate `$TMUX_PANE` to spawned MCP server processes, so the
  substrate's implicit `$TMUX_PANE → registry` sender-resolution fallback never fires.
  The remedy is a per-server `env` injection in `~/.codex/config.toml`:
  ```toml
  [mcp_servers.tmux-msg]
  command = "tmux-msg-codex"
  args = ["mcp"]
  env = { TMUX_AGENT_NAME = "lookout" }
  ```
  Documented in `cmd/tmux-msg-codex/README.md` §MCP server (new file) and
  `docs/diagnostic-playbook.md` §MCP-path sender-unknown. CLI and hook-context paths are
  unaffected — they run in the operator's shell where the environment is fully propagated.
  ADR-0009 boundary: fix lives in adapter docs, not substrate code. Surfaced by Lookout
  (Codex chamber, onboarding witness 2026-06-11).
- **Second CLI adapter: `tmux-msg-codex` (OpenAI Codex) — #248.** The substrate now ships a
  second adapter binary alongside `tmux-msg-claude`, proving the [ADR-0009](docs/adr/0009-hook-context-delivery-substrate-vs-adapter-boundary.md)
  substrate-vs-adapter boundary: all subcommand dispatch + handlers moved into an
  adapter-agnostic `internal/cli`, and each binary is a thin wrapper supplying its adapter
  `Profile` (binary name → usage/version/mailman-unit chrome + deprecation alias). Codex
  delivers via `hook-context` — its hook output schema (`hookSpecificOutput.hookEventName` +
  `additionalContext`) matches Claude's, so the #249 helper presents messages **with zero
  substrate changes**. Install with `./install.sh --adapter=codex` (coexists with claude;
  each adapter gets its own `tmux-msg-<adapter>-mailman@` unit, both share the bus DB). New
  `hook-context --event-name <Event>` flag pins the echoed `hookEventName` deterministically
  (Codex requires the output event name to match the firing event but doesn't document its
  hook stdin schema). See `docs/reference.md` §Adapter integration (verified codex-cli
  0.130.0, 2026-05-10). The paste-and-enter observe-gate stays Claude-only — deferred until
  a concrete paste-needing adapter surfaces.
- **Deferred-delivery `register` trigger — spawn-die session bridge (#258a).**
  `send --deliver-after=register` (and the MCP `deliver_after:"register"`) stages
  a message addressed to another agent that auto-promotes to queued when that
  agent next (re)registers — "remember this for its next dispatch" (e.g. Pilot's
  dispatch-across-sessions pattern). No explicit `flush_deferred` is needed: the
  register IS the trigger fire, on both the CLI and MCP register paths. The
  register response reports `deferred_promoted` (count, non-zero only). Promoted
  rows deliver immediately rather than being announced as backlog — they bypass
  the #204 floor via #227's `deliver_after` exemption, and the promotion runs
  *after* the backlog-announce policy so register messages don't trigger a
  spurious 📬 nudge. The remaining `#258` triggers — timestamp/duration
  scheduling and `OR`-composition — refile to #295 (build-on-demand). Closes #258.
- **`mailman_stuck{agent,reason}` Prometheus gauge (#300).** When metrics are
  enabled (`--metrics-addr`), the gauge is set to `1` when the mailman parks
  in the `#291` stuck state and drops to `0` when the stuck state is cleared
  (via `register --force` or `ClearStuck`). Initialises from the DB on every
  startup — a mailman restarted against an already-parked agent sets the gauge
  before attempting any delivery, so the park window is fully visible in
  Grafana/alerting even across daemon restarts. Two integration tests pin both
  transitions; the unit test pins nil-safety.
- **`mcp`/`serve` startup DB-path log (#290).** Both `tmux-msg-claude mcp` and
  `tmux-msg-claude serve` now emit an INFO line at startup naming the resolved
  DB and its resolution source:
  ```
  mcp: claude_msg_db=/tmp/crew-demo.db source=env(CLAUDE_MSG_DB)
  serve: claude_msg_db=/var/lib/tmux-msg/messages.db source=default(env unset)
  ```
  The line is visible in `journalctl` on alcatraz and in any stderr-capturing test
  harness. Source is one of `env(CLAUDE_MSG_DB)`, `flag(--db)`, or
  `default(env unset)` — the canonical way to confirm which DB a process is bound
  to without needing a raw SQL probe. Addresses the 2026-06-10 crew-demo rig
  misdelivery where an MCP silently fell back to the production DB with no log
  trail (upstream of #288's pane-id collision).
- **`unregister` CLI + MCP (#289).** Adds `tmux-msg-claude unregister --name <agent>`
  (and `tmux-msg.unregister` MCP tool) as the clean reciprocal of `register`. Stops the
  agent's mailman first (idempotent — not-running is OK), then removes the agent row.
  Flags: `--purge-queue` drops queued messages addressed to the agent (default: preserve
  for forensic value and re-registration); `--force` overrides the queued-message guard
  that otherwise fails loudly with a count. Idempotent: unregistering an absent agent
  returns `removed: false` rather than an error — safe for script cleanup paths. Delivered
  and failed audit rows are never touched by `--purge-queue` — message history is
  preserved regardless. Addresses the stale-row class surfaced 2026-06-10 on alcatraz
  where a retired chamber slot leaked permanently into every `agents` listing.

### Docs

- **Reference: bus host-locality + SSH'd-pane patterns (#312).** New
  `docs/reference.md` §"Bus host-locality" names the substrate's deliberate
  scope-boundary: the bus is host-local (one SQLite DB per host, per user
  per #308), and SSH'd panes are one-way carriers — bus-on-host → SSH-transport
  → remote-input, *not* bus-to-bus communication. Documents three substrate-honest
  patterns for SSH'd panes (unregistered / mailbox-only / paste-and-enter) and
  forward-references the Remote MCP mode opt-in (#310) as the bidirectional path
  that's not default substrate behavior. Closes the framing gap surfaced by the
  2026-06-11 Caymans-Admin observation ("from this side of the wire it doesn't
  feel like 'tmux-msg from Alcatraz' — it feels like an operator pasting through
  a transport I can't see") so future operators don't expect a reply path the
  substrate doesn't promise. Composes with #308 (user-scope DB alignment) and
  security.md §3.2 (the load-bearing identity invariant the host-locality
  rests on).

- **Diagnostic-playbook entry: drift-detection rejection (#311).** New
  `docs/diagnostic-playbook.md` section "Drift-detection refused my send" walks
  the operator through the substrate's `drift_detected_unrecoverable` safety
  event: registered agent name doesn't match the pane's self-declared title, so
  the bus refuses to paste rather than risk delivering to the wrong pane.
  Documents the symptom shape (the exact `WARN drift_detected_unrecoverable`
  log line, the `state: failed` send-response), the root cause (substrate's
  `discover` walker matching the pane's self-declared identity (typically
  `pane_title`, also `cmdline` / `window_name`) against
  the registered name), and two resolution paths — substrate-honest
  match-the-name path first, then `--drift-soft-fail` override for deliberate
  experiments. Closes the diagnostic gap surfaced by the 2026-06-11
  Caymans-Admin observation (registered as `caymans-admin`, pane self-declared
  as `Admin`; re-registering as `admin` made delivery succeed). Composes with
  ADR-0009 framing: drift detection is a substrate-general invariant on
  pane-identity, not adapter-specific.

### Changed

- **Default DB location moved to user-home; install no longer requires shared-space chown (#308).**
  The default DB resolves under the operator's user-home — `$XDG_DATA_HOME/tmux-msg/messages.db`,
  or `~/.local/share/tmux-msg/messages.db` when `$XDG_DATA_HOME` is unset — instead of the former
  system-global `/var/lib/tmux-msg/messages.db`. `install.sh` no longer creates or chowns a
  shared-space data dir (the binary creates the user-home dir lazily on first open), and the
  systemd mailman units drop the `Environment=CLAUDE_MSG_DB=...` directive (the binary's own XDG
  resolution is correct under the operator's UID). This makes the substrate's trust boundary
  exactly congruent with tmux's per-user model and resolves a substrate-vs-adapter mismatch
  surfaced by codex sandbox integration: a sandbox-by-default adapter (codex) can now write the DB
  without per-write operator escalation, since it lives under the user's own home (substrate-witness
  Lookout, 2026-06-11). **Hard cut** — operators with an existing `/var/lib/tmux-msg/messages.db`
  must `mv` it to `~/.local/share/tmux-msg/messages.db` once at deploy time (no auto-migration shim;
  there is exactly one installed deployment). The `--db` / `$CLAUDE_MSG_DB` overrides are unchanged,
  and the #293 start-mailman mismatch guard now compares against the user-home default. `uninstall.sh
  --purge` targets the user-home DB dir.

### Fixed

- **Paste-incapable adapters force-defer instead of clobbering operator input (#323).**
  The `internal/tmuxio` observe-gate is calibrated for Claude Code's `❯` prompt sentinel
  + cursor position to detect "operator is mid-typing" and defer the paste. A Codex pane's
  `›` input area is mis-classified, so the gate could not reliably defer — a paste-and-enter
  delivery to a Codex chamber clobbered the operator's in-progress input (operator-witnessed
  during Lookout's onboarding). The substrate now carries a per-adapter paste-capability flag
  (`Profile.PasteCapable`: `true` for `tmux-msg-claude`, `false` for `tmux-msg-codex`), and the
  mailman **force-defers** at startup when a paste-incapable adapter's `delivery_mode` is
  `paste-and-enter`: it refuses the paste loop, leaves messages queued, and logs the corrective
  migration command (`register --delivery-mode hook-context`, Codex's designed delivery path per
  ADR-0009 / #248 decision (B), or `mailbox-only`). The gate keys on the process-global adapter
  Profile (the Codex mailman runs from the `tmux-msg-codex` binary), so no schema change is needed
  and it fires regardless of how the agent reached paste-and-enter mode — including a Codex chamber
  already registered in paste mode, the exact #323 provenance. This is the **narrow interim fix**;
  teaching the observe-gate to read Codex panes directly (so paste-and-enter could be supported)
  is the per-adapter `PaneProfile` refactor tracked at #322. Mutation-verified: inverting the gate
  predicate lets the message reach `delivered` (the clobbering paste) instead of staying queued.

- **`paneNotFoundBackoff` overflow guard is now base-agnostic (#299).** The
  old guard (`if consecutive >= 7 { return stuckBackoffCap }`) was hard-wired to
  the production `time.Second` base: the 7th shift (64s) happened to exceed the
  60s cap. With the new `stuckBackoffBase` test seam (shrinkable to
  `time.Millisecond`), that constant became wrong. The guard is replaced by a
  value-cap (`shift >= 63 → cap; d < 0 || d > stuckBackoffCap → cap`) that
  correctly terminates the schedule for any base. A new phased integration test
  (`TestServe_CounterResetOnProbeRecovery`) pins the consecutive-counter reset:
  after a non-can't-find-pane probe abort that resets the streak, a full
  `StuckThreshold` consecutive failures are required before parking — the test
  uses `setStuckBackoffBaseForTest(time.Millisecond)` to complete in ~30ms
  instead of the production seconds scale.

- **Adapter-correctness: usage hints + help prose name the running binary — #280.** Per-subcommand
  flag-error usage hints (and `run '… discover'`-class runtime pointers) interpolate the active
  adapter's binary name instead of a hardcoded `tmux-msg-claude`, and the top-level `mcp` /
  `hook-context` help prose names the active adapter via a new `Profile.DisplayLabel`
  ("Claude Code" / "Codex"). Cosmetic-only and behavior-preserving for the claude adapter (the
  default profile reproduces every string verbatim). The `mcp.go` register tool-schema
  descriptions carry deeper Claude framing and are deferred to #314.

- **Adapter-correctness: the `register` surface is substrate-neutral — #314.** The `tmux-msg.register`
  MCP tool's input-schema descriptions named the claude binary in the mailman-unit / `inbox` /
  `hook-context` references and framed delivery as "the recipient's Claude session"; the parallel
  `register --delivery-mode` CLI flag-help carried the same prose. A codex agent consuming either
  surface (its `hook-context` onboarding path) saw the wrong adapter. The binary references now name
  the active adapter, and the delivery-mode prose is adapter-neutral ("the recipient agent's
  session") in both the schema and the CLI help. The neutralization changes the claude prose too —
  intentional, since the register surface describes substrate-general mechanism, so naming Claude
  there was the substrate-vs-adapter leak ADR-0009 governs. The `tmux-msg.control` tool's "Claude
  Code slash-command" framing is deliberately left as-is: the paste-and-enter control surface is
  genuinely Claude-only (#248 decision (B)), so neutralizing it would over-claim a codex control
  surface that does not exist. (Dev-facing doc-comment parallels tracked in #328.)

## [0.15.1] — 2026-06-11

Bugfix release: feature-frozen on v0.15.0 to land five substrate-hardening fixes
from the 2026-06-10 alcatraz tmux-outage forensics (#287 / #291 / #293 / #296 /
#298), plus the durable record for the tool-name decision (ADR-0010 accepting
`tmux-tell`). The v0.16.0 hardening cluster continues against this baseline; all
four cleared-for-removal deprecation surfaces extend through v0.16.0 per ADR-0008
§Discretion.

### Docs

- **ADR-0010 (Accepted): tool name is `tmux-tell` (#294).** Durable record of the
  2026-06-10 blind-vote: Pilot's two-phase blind candidate-collection (8
  participants) produced `tmux-post` (4) / `tmux-note` (3) / `tmux-tell` (1); the
  operator disposed `tmux-tell` on adapter grammar (`tmux-tell-claude` reads "tmux,
  tell Claude…"), product-name framing, and `/tell` MUD/IRC heritage. The rename
  arc files as a v0.17.0 candidate; this ships only the disposition. Retires the
  closed-PR-#218 "fall in love" bar for a five-axis one.

### Fixed

- **Mailman no longer storms tmux on a persistent `can't find pane` failure
  (#291).** A stale/wrong-server pane registration drove the pre-paste safety-abort
  into a ~100-probe/sec loop that wedged the tmux server (2026-06-10 incident).
  Consecutive `can't find pane` failures now back off exponentially (1s → 60s cap),
  and after `stuck-threshold` (default 10) the mailman parks
  (`agents.stuck_reason='pane-not-found'`, new STUCK column) and stops probing;
  queued messages retained, clears on `register --force`. New `stuck-threshold` /
  `stuck-poll-interval` knobs.
- **Sender-backlog cap now scoped per-(sender, recipient) (#296).** The cap
  (default 2) counted a sender's queued messages globally, so 2 undrained messages
  to one slow recipient blocked the sender's outbound to *every* other recipient
  (2026-06-10: a coordination broadcast dropped this way). Now counts only the
  `(from, to)` pair — a per-sender fairness slice of one mailbox's 5 slots, not a
  global ceiling; `ErrSenderBacklogFull` names both ends.
- **`tmux-msg.register` MCP auto-clears the #224 attention signal, matching the CLI
  (#298).** An MCP re-register left a stale `awaiting_operator` signal on the
  operator's queue (the CLI path cleared it, MCP didn't); the handler now calls
  `SetAttentionState(idle)` best-effort alongside the #297 stuck-state clear.
- **`register --start-mailman=true` refuses a non-default `CLAUDE_MSG_DB` (#293).**
  A systemd mailman launches from the unit's `Environment=`, not the caller's env,
  so a sandbox-DB caller would misroute (agent row in sandbox, mailman polling
  production). The CLI now errors with the `serve --agent` foreground recovery path;
  MCP registers but reports `mailman: skipped` + `mailman_error`.
- **`scripts/record-asciinema-demo.sh` no longer shares the operator's tmux server
  (#287).** Runs the demo on a private server via `$TMUX_TMPDIR` so a
  recording-side tmux crash can't take the operator's session (the
  alcatraz-infra#31 outage class); `TMUX_TMPDIR` over `-L` because the
  mailman/discover shell out to plain `tmux` (#288).

## [0.15.0] — 2026-06-10

Demo-tooling + reply-ergonomics release: a scripted asciinema take driver, an
interactive inbox reply action, a lightweight reply-intent flag, and the CLI
refactor that prepares the second (`tmux-msg-codex`) adapter.

### Added

- **Scripted asciinema demo driver — `scripts/record-asciinema-demo.sh` (#273).**
  Turns the capture recipe into an unattended record-and-cleanup script producing
  `docs/asciinema/observe-gate.cast`; sandbox-isolated (separate DB + tmux session),
  drives a real `claude` pane character-by-character with a mid-typing bus send,
  stop-framed just after the message lands. Idempotent via `trap`.
- **`inbox --watch` reply action (`r` key) (#268).** Opens `$EDITOR` on a templated
  buffer; the saved body sends threaded under the selected message, caps enforced
  in-transaction. Git-style scissors marker so a reply line starting `#NNN` isn't
  comment-stripped. The `D` mark-failed action was deliberately not built (no
  `queued → failed` path; decision-record in #268).
- **Lightweight reply-intent flag (#270).** `send --expects-reply` stamps an
  `expects_reply` marker; `inbox --unanswered` (recipient) and `sent
  --awaiting-reply` (sender) filter on it — a non-blocking alternative to
  `ask`/`wait_for_reply`. Wired as MCP params too; `Message.ExpectsReply` populated
  on all read paths.

### Changed

- **CLI refactor: shared subcommand wiring hoisted to `internal/cli` behind an
  adapter `Profile` (#248 PR1).** Behavior-preserving; prepares the `tmux-msg-codex`
  adapter (#248 PR2). Same names/flags/exit codes; a sibling adapter opts into a
  curated subset via its `Profile`.
- **CONTRIBUTING: claim-on-pickup made explicit for issues + PRs.** Surfaces the
  `docs/chamber-dispatch.md` convention for non-chamber contributors: set
  `assignees` before opening the branch, mirror on the PR; forward-only.
- **CONTRIBUTING §Release cuts: pre-cut fast-forward of the shared alcatraz checkout
  (closes #284).** Step 0 `cd /srv/tmux-msg/ && git pull --ff-only` —
  `/srv/tmux-msg/` lags `origin/main` until fast-forwarded (surfaced by a #282
  staleness false-alarm).

### Fixed

- **`scripts/record-asciinema-demo.sh` — 6 defects (#273 fast-follow).**
  Trust-prompt dismissal before the take, forced `--cols 120 --rows 30` pty size,
  `--overwrite` for re-runs, an attach-poll before keystrokes, an alice-side visible
  send, and a delivery-poll stop-frame (no pre-paste cutoff, no post-recording
  keystroke leak).
- **`inbox --watch` no longer multiplies its poll timer (#268).** The watch loop
  re-armed the tick on every poll result, compounding the poll rate; the tick is now
  the sole rescheduler.

## [0.14.0] — 2026-06-09

Delivery-modes + request-reply release: `hook-context` becomes a third delivery
mode (messages injected as `additionalContext` via a Claude hook, no paste), a
synchronous `ask` / `wait_for_reply` / `check_replies` Q&A surface lands on the
reply-to chain, and an interactive `inbox --watch` TUI drains mailbox-only queues.
Plus a Godog E2E scenario layer and the observe-gate demo recipe.

Headlines:

- **Hook-context delivery mode (#249, ADR-0009).** A third `delivery-mode`: a
  hook-context agent pulls pending messages and injects them as `additionalContext`
  via a SessionStart/UserPromptSubmit hook instead of a paste. ADR-0009 reframes the
  #169 invariant from "delivered = pasted" to "delivered = presented" (paste OR
  inject); hook delivery is adapter-side (sets up #248).
- **Request-reply — `ask` / `wait_for_reply` / `check_replies` (#250).** A
  synchronous-Q&A surface on the reply-to chain: `ask` marks the row `expects_reply`
  + returns an `ask_id`, `wait-for-reply` blocks (poll-backed — sqlite `update_hook`
  can't bridge processes), `check-replies` polls. Same three as MCP tools.
- **`inbox --watch` interactive TUI (#149).** A full-screen live drain for
  mailbox-only queues: navigate + `space`-ack + `enter`-expand, rowid-polling
  refresh (the #148 cross-process lesson); bubbletea, unit-tested without a TTY.

### Added

- **Hook-context delivery mode (#249, ADR-0009).** A third `delivery-mode` alongside
  `paste-and-enter`/`mailbox-only`: the mailman short-circuits (no paste) and an
  adapter-side `tmux-msg-claude hook-context` subcommand claims pending messages
  (honoring the #204 floor + #227 deferred staging), renders them, marks them
  delivered, and emits Claude hook JSON (no-op when nothing pending, safe to wire
  unconditionally). ADR-0009: the substrate stays delivery-method-agnostic, the #169
  invariant becomes "delivered = presented"; Claude-only in v1 (Codex/Gemini ride
  #248).
- **Request-reply — `ask` / `wait_for_reply` / `check_replies` (#250).** `ask --to
  <agent>` marks `expects_reply` + returns an `ask_id`; `wait-for-reply <ask_id>
  [--timeout]` blocks for a `reply_to=ask_id` reply (`{reply, timed_out}`),
  `check-replies` is the non-blocking poll; same three as MCP tools. New
  `expects_reply` column + `ListReplies`/`FindReply`/`WaitForReply` seams. Operator
  calls: no auto-ack on consume; an unverified reply returns with an `unverified`
  flag, not discarded. Single-recipient in v1.
- **`inbox --watch` — interactive TUI for mailbox-only agents (#149).** A
  full-screen live drain: `↑`/`↓` navigate, `space` acks (`queued → acknowledged`,
  composing with #221), `enter` expands, `q`/`Esc` exit with a summary; rowid-polling
  refresh (default 2s — `update_hook` can't see cross-process writes, #148).
  Bubbletea; `Model`/`Update` unit-tested without a TTY; rejects `--format
  json`/`--ack`.
- **Godog / gherkin E2E scenario layer (#264).** Six substrate-boundary scenarios in
  `features/*.feature` (observe-gate delivery, paste-safety, dedupe, operator
  routing, deferred delivery, attention-signal) with step defs exercising the store
  state machine directly (no real tmux), green in CI. `godog` promoted to a direct
  dev dependency.
- **`docs/asciinema-capture.md` — observe-gate demo recipe (#216).** A reproducible
  recipe for capturing the motion-dependent differentiator (a message holds while
  you type, lands when you pause) as an asciinema cast (sandbox socket + DB,
  typist-equals-recipient sequence, editorial choices). The live `.cast` is the
  operator-coordinated follow-up.

### Fixed

- **`TestPin_HealthScanLatencyCeiling_Under100ms` no longer flakes under `-race`
  (#254).** Path (c) triage: the <100ms commitment holds (~10ms on alcatraz, ~160ms
  under the race detector's 16× overhead); the pin skips the wall-clock check under
  `-race` (scan still runs) and stays enforced on every non-race CI run. ADR-0001
  amended with the diagnosis + a slow-scan counter-test.

## [0.13.0] — 2026-06-08

Operator-loop + delivery-correctness release: `send --to operator` routes by
observed operator presence, chambers can raise an attention flag, messages can be
**staged** for post-compaction self-handoff (`deliver_after`/`flush_deferred`),
recipient-side dedupe closes the replay-ambiguity loop, and a retention sweep ages
out old rows.

Headlines:

- **Operator-presence routing — `send --to operator` (#228).** The reserved
  `operator` recipient resolves at send-time to the operator's currently /
  most-recently attached chamber (via `tmux list-clients` + a last-seen presence
  slot); fails loud when never observed. Composes with the #224 attention signal.
- **Deferred delivery — `deliver_after` / `flush_deferred` (#227).** A message can
  be **staged** (new `deferred` state, invisible to inbox/mailman) until the
  chamber flushes the trigger — typically post-`/compact`, so self-handoff
  orientation lands in the resumed context instead of the summarizer. Bypasses the
  #204 claim-floor so a register between defer and flush can't skip it.
- **Chamber → operator attention signal (#224).** Per-agent `attention_state`
  (`idle`/`busy`/`awaiting_operator`); `flag_operator(body)` posts to a reserved
  `operator-attention` mailbox + flips the state, `clear_operator_flag` (or the
  next `register`) clears it; `agents` gains an ATTENTION column.
- **Recipient-side delivery dedupe — `dedupe-window` (#157 PR2).** The mailman
  re-verifies a prior `delivered_in_input_box` replay against pane scrollback
  within the window (default 60s): absorbs the duplicate (`verified=1` on the
  original, `dedupe_absorbed` on the dup, `dedupe_notice` to sender) or delivers
  it. Closes the loop `resend` (PR1) opens.

### Added

- **Recipient-side delivery dedupe — `dedupe-window` TOML knob (#157 PR2).** Before
  delivery, the mailman checks for a same-sender same-body
  `delivered_in_input_box` row within `dedupe-window` (default `60s`, `0s`
  disables) and re-verifies the original's token against scrollback: if visible,
  absorb the replay (original → `verified=1`, duplicate → `failed dedupe_absorbed`,
  `dedupe_notice` to sender); else deliver. Single-writer invariant preserved;
  composes with `resend` (#157 PR1).
- **Operator-presence routing — `send --to operator` (#228).** The reserved
  `operator` string resolves at send-time: (1) `tmux list-clients` matches an
  attached client's active pane to a registered chamber, (2) fallback to a
  single-slot `operator.last_seen_in` presence record (updated on every step-1
  hit). New `presence` table + `tmuxio.ActiveClientPanes` helper; substitution is
  per-entry (`to:["alice","operator"]`); fails loud when never observed +
  slot-unset. Additive, K-preserving (ADR-0008 Amendment A).
- **Deferred delivery — `deliver_after` / `flush_deferred` (#227).** `send
  --deliver-after=resume` stages a message in a new `deferred` state (invisible to
  inbox/ClaimNext/mailman) until `flush --trigger=resume`; `sent --deferred` lists
  staged. A promoted row bypasses the #204 claim-floor so a register between defer
  and flush can't skip the handoff; single-recipient, queue-cap-exempt. v1 accepts
  the `resume` trigger only (register-promotion / scheduling / OR-composition →
  #258).
- **Configurable retention — `retention` TOML knob + background sweep (#245, #150
  PR2).** A periodic mailman goroutine deletes `delivered`/`failed` rows older than
  the window (default `infinite` = no change); `retention-sweep-interval` default
  `1h`. Touches only the serving agent's terminal rows (single-writer); in-flight
  untouched. Composes with the `reset --older-than` one-off (#150 PR1).
- **Chamber → operator attention signal (#224).** Per-agent `attention_state`
  (`idle` / `busy` (reserved) / `awaiting_operator`); MCP
  `flag_operator(body)`/`clear_operator_flag` + CLI equivalents. `flag_operator`
  posts to the reserved mailbox-only `operator-attention` recipient AND flips the
  state (best-effort — `state_error` field if the flip fails after the post);
  clears on the next `register` or explicitly. `agents` gains an ATTENTION column;
  fails loud (#152) if `operator-attention` is unregistered. Additive,
  K-preserving.

### Changed

- **Consumer surfaces now read the durable `verified` column (#230).** `sent`,
  `inbox`, `track`, `get`, `thread` (marks `⚠`), and the MCP
  `message_status`/`inbox` tools render a delivered-but-unverified message as
  `delivered_in_input_box`; `stats` prints a `Delivered split: verified /
  in-input-box / pre-marker` line and `status --today` sources verified counts from
  the column (failed/crash/cap stay journal-sourced). Pre-#169 rows (`NULL`) report
  as a distinct pre-marker count, never guessed. New `VerificationCountsByAgent`
  seam. (Wires up the #169 column; #213 doc reconcile.)
- **`docs/why.md` §See also — `agents-connector` (#251).** A substrate-honest
  pointer to the sibling Rust/MIT project solving local-inter-agent-tmux-messaging
  from the cross-vendor-via-hooks angle; names the convergence + divergence, no
  feature-matrix.

### Deprecated

- **`resend --force` against a `delivered_in_input_box` message — no longer needed
  (#230, earliest removal v0.15.0).** The `verified` column lets `resend` recognize
  a delivered-but-unverified message directly, so replaying it is the sanctioned
  recovery; `--force` there now emits `WARN deprecated_surface_used
  name=resend_force_unverified removal=v0.15.0`. `--force` stays required for a
  confirmed (`verified=1`) or pre-marker (`NULL`) delivery. ADR-0008's third
  deprecation cycle (after #177 + #140).

## [0.12.0] — 2026-06-08

Observability + retention release: the mailman exposes a Prometheus `/metrics`
endpoint, operators can prune audit history (`reset --older-than`) and drain the
announce-skipped backlog (`inbox --ack`), and the verify-token retry budget
becomes tunable.

Headlines:

- **Prometheus metrics on the mailman (#146).** `serve --metrics-addr :PORT`
  exposes six `tmux_msg_`-prefixed metrics (talk-pair heatmap, delivery +
  verify-attempt latency histograms, queue depth, loop iterations, paste-unsafe
  aborts); off by default. Alloy scrape + Grafana dashboard land in alcatraz-infra.
- **`inbox --ack` / `--ack-all` — backlog drain (#221).** Clear the residue #204's
  don't-flood policy leaves `queued` after a restart; new terminal state
  `acknowledged` (audit-preserving, retrievable via `get`).
- **`reset --older-than` — audit-history prune (#150 PR1).** Time-bounded delete of
  `delivered`/`failed` rows (in-flight untouched); composes with `--agent` +
  `--state`.

### Added

- **`inbox --ack` / `--ack-all` — announce-skipped backlog drain (#221).** `--ack
  <id>` (idempotent) and `--ack-all` (all rows ≤ the per-agent `backlog_epoch_id`,
  leaving newer arrivals) clear the residue #204 leaves `queued`; MCP
  `tmux-msg.inbox` gains `ack_ids[]` / `ack_all`. New terminal state `acknowledged`
  (never pasted, so not `delivered`; excluded from the default `queued` view,
  retrievable via `get`). Store `MarkAcknowledged`/`…Batch`, auth-scoped to the
  caller.
- **Prometheus metrics on the mailman (#146, PR1 of the observability stack).**
  `serve --metrics-addr :PORT` (or `metrics-addr` knob) exposes `/metrics`, off by
  default. Six `tmux_msg_`-prefixed metrics: `messages_total{from,to,state}`,
  `delivery_latency_seconds`, `delivery_verify_attempt_seconds` (shared with #153's
  budget calibration), `queue_depth`, `mailman_loop_iterations_total`,
  `paste_unsafe_aborts_total`. New nil-safe `internal/metrics`; the paste path stays
  metrics-agnostic via an `OnVerify` callback. Alloy scrape + Grafana JSON
  (PR2/PR3) land in alcatraz-infra.
- **`reset --older-than` — time-bounded audit-history prune (#150 PR1).** Deletes
  `delivered`/`failed` older than the window, leaving in-flight; composes with
  `--agent` + `--state` (AND); mutually exclusive with `--hard`. Store
  `DeleteMessagesBefore(toAgent, cutoff, states)`.
- **Configurable verify-token retry budget (#153).** `verify-retry-budget`
  per-agent TOML knob + `--verify-retry-budget` flag; default `5s` reproduces the
  current 7-attempt schedule, any duration scales it proportionally
  (`DeriveRetrySchedule` / `SetRetrySchedule`). A 2026-06-08 SPIKE found zero
  `verified=0` events post-#169 — the knob ships as a safety valve for
  large-payload hubs. Monitor via #146's verify-attempt histogram.

### Changed

- **`docs/why.md` — answer the two pitch-gap questions (#234).** Adds a "But why
  not just…?" section: *…raw `tmux send-keys`?* (observe-gate, single-writer,
  delivery-state durability, name-not-pane addressing) and *…a single session with
  subagents?* (persistent specialist context, real parallelism, token economics,
  role discipline) — each concedes the case where you don't need tmux-msg first.

### Deprecated

- **`delivered_unverified` family aliases — earliest removal extended v0.12.0 →
  v1.0 (#140 extension, ADR-0008 §Discretion).** Per the operator's 2026-06-08
  decision, the rename-arc alias machinery (CLI flag + TOML key + `--state` value +
  JSON shadows) holds through the v1.0 boundary (same rationale as #177's v0.11.0
  extension — cheap shim, maximize migration comfort). WARN logs now emit
  `removal=v1.0`; the K-counter stays preserved (Reading B), v0.12.0 increments K
  to 6.

### Fixed

- **`install.sh` alias-horizon strings (#237).** Five `(removed v0.11.0)` strings
  contradicted the binary's `removal=v1.0` WARN; updated to the v1.0-boundary
  wording per ADR-0008 §Discretion.

## [0.11.0] — 2026-06-08

Release-cut-discipline + public-launch-docs release: a deprecation-eligibility
derive-script + a machine-parseable `### Deprecated` format + a release-cut runbook
operationalize ADR-0008, and the README splits into a lean landing page + a full
operator manual for the GitHub launch.

Headlines:

- **Deprecation tooling (#209).** `scripts/deprecations.sh --for v<X.Y.Z>` walks
  the CHANGELOG to confirm the cleared-for-removal list at cut time (ADR-0008
  Amendment B); a structured `### Deprecated` entry format + a CONTRIBUTING
  release-cut runbook codify the surrounding discipline.
- **README split for the public launch (#214, #215).** A lean 232-line landing page
  (pitch → what-it-is → install → quickstart → observe-gate → MCP) +
  `docs/reference.md` operator manual; de-insidered (`(#NNN)` breadcrumbs dropped,
  migration story moved out of the fresh-install path).

### Added

- **Deprecation-eligibility derive-script — `scripts/deprecations.sh` (#209).** Per
  ADR-0008 §Amendment B, a thin bash script walks `CHANGELOG.md` surfacing each
  `### Deprecated` entry's `(deprecated-in, earliest-removal)` pin; `--for v<X.Y.Z>`
  confirms the removal list at cut time, `--all` prints the table. Permissive parser
  handles canonical + legacy entries (tags the latter), surfaces unpinned entries
  rather than dropping them.

### Changed

- **README split into a lean landing page + `docs/reference.md` (#214).** The
  729-line README served evaluator + operator at once; split along that seam — the
  232-line landing keeps pitch → what-it-is/isn't → install → quickstart →
  observe-gate → MCP → "where to go next"; the full command reference, chrome,
  identity/storage/migration, and K-counter mechanics move verbatim to
  `docs/reference.md` (the `tail` rowid-polling note to CONTRIBUTING). Restructure
  only.
- **ADR-0008 Amendment B — structured `### Deprecated` format (#209).** A
  machine-parseable shape: title line + a `Deprecated in vX; earliest removal vY.`
  pin line + free prose. The CHANGELOG stays the single source of truth (no separate
  registry; Option C hybrid); the derive-script reads legacy entries permissively.
- **`CONTRIBUTING.md` — release-cut runbook (#209).** A §Release cuts section
  codifying the sequence (sync → CHANGELOG → README version → `deprecations.sh
  --for` → pre-commit → cut PR → tag → deploy); the deprecation check is the
  operator's "which surfaces did I promise to remove?" surface.
- **README de-insider pass for the public launch (#215).** Dropped inline `(#NNN)`
  breadcrumbs (they resolve to nothing on the public mirror; the `#163` K-counter
  tracker stays as a full URL) and demoted the substrate-vs-adapter aside + the
  `claude-msg` migration story out of the newcomer's first screen.

### Deprecated

- **`claude-msg` / `claude-mailman@` aliases + `$CLAUDE_AGENT_NAME` fallback —
  earliest removal extended v0.11.0 → v1.0 (#177 extension, ADR-0008 §Discretion).**
  Per the operator's 2026-06-08 decision, the v0.9.0 rename-arc alias machinery
  (symlink + systemd template alias + identity env-var fallback) holds through the
  v1.0 boundary rather than the v0.11.0 floor (cheap machinery; v1.0 is the natural
  surface-freeze cutover). WARN logs now emit `removal=v1.0`; the K-counter stays
  preserved (Reading B), v0.11.0 increments K to 5.

### Fixed

- **`ListFilter.Unverified + State` silent impossible WHERE (#220 Item 1).**
  `ListMessages` now errors when `Unverified=true` is combined with a `State` other
  than empty/`delivered` (previously emitted `state='queued' AND state='delivered'`,
  silently returning zero rows). No user-visible change.
- **Test-coverage hardening (#220 Item 2).** Direct branch tests for
  `parseMCPToField` (array/scalar/invalid), a `ClaimNext` `no_reply_expected` scan
  regression pin, and a 3-way `quick` + `no_reply_expected` + fan-out round-trip
  test across the CLI + MCP send paths.
- **README: reconcile the `verified`-marker docs with the shipped binary (#213).**
  The `verified` column (#169) shipped but the README still described it as unbuilt;
  corrected to "the column exists + is DB-queryable, but `stats` / `resend` /
  `thread` / `mcp` / `status` don't *consume* it yet (#230)," and fixed a false
  claim that `stats` reports the split.

## [0.10.0] — 2026-06-08

Bus-discipline + backlog-hygiene release: a freshly-resumed chamber no longer
gets its whole queued backlog pasted at once, the `sent` outbox makes the
sender-outbox-first playbook a first-class CLI affordance, and `send` gains
multi-recipient fan-out + compact `--quick` acks. Plus the substrate-honest
`delivered_unverified` → `delivered_in_input_box` rename.

Headlines:

- **Backlog don't-flood on (re)register (#204).** A register stamps a
  `backlog_epoch_id` claim-floor; the mailman skips rows at/below it. Default
  `announce` policy delivers a single `📬 N queued — run tmux-msg.inbox` nudge;
  `auto-deliver` pastes the newest N (cap, default 3) and announces the rest.
- **`sent` — sender's outbox listing (#159).** Newest-first outbox with
  `--since/--state/--to/--limit/--format`; the `delivered_in_input_box` state
  filters soft-fails (#169) + a `resend` recovery hint. The first-class affordance
  for the sender-outbox-first playbook.
- **`send --to a,b,c` fan-out (#158).** One call, one id + independent delivery per
  recipient; a per-recipient failure doesn't abort the rest;
  `max-recipients-per-send` cap (default 10).
- **`send --quick` compact acks (#154).** `✓ Sender · [re <id> ·] <body>`
  single-line chrome for routine acks; sister to `--no-reply-expected` (#145) — one
  cuts unnecessary acks, the other the overhead of necessary ones.

### Added

- **Backlog don't-flood on (re)register (#204).** Register stamps a per-agent
  `backlog_epoch_id`; `ClaimNext` skips rows at/below it. `on-register-backlog`
  TOML knob: `announce` (default — leave queued + one `📬` nudge) or `auto-deliver`
  (paste newest `on-register-backlog-cap`, default 3, announce the rest); unknown
  value → `announce`; mailbox-only is a no-op. Register response gains
  `backlog_policy`/`backlog_skipped`/`backlog_nudge` (+ the #151 `queued`); the
  nudge rides the single-writer mailman path so the delivered-is-pasted invariant
  (#169) holds. Drain/ack of the skipped residue tracked at #221.
- **`sent` — sender's outbox listing (#159).** `tmux-msg-claude sent`, newest
  first, default 24h; `--since` (durations + calendar shortcuts), `--state`,
  `--to`, `--limit`, `--format`. The `delivered_in_input_box` state filters
  `delivered AND verified=0` soft-fails; JSON adds `display_state`. Store: `Message`
  carries `verified` in all read paths; `ListFilter` gains
  `SinceCreatedAt`/`Unverified`/`OrderDesc`.
- **`send --to a,b,c` multi-recipient fan-out (#158).** Comma-list (CLI) / array
  (MCP) delivers one body to many; each gets its own id + independent delivery;
  response `{ok, messages:[…]}` (scalar shape preserved); a failing recipient
  doesn't abort the rest; `max-recipients-per-send` cap (default 10).
- **`send --quick` — compact single-line acks (#154).** `✓ Sender · [re <id> ·]
  <body>`; preserves sender/thread/body, drops spatial framing; `no_reply_expected`
  rides as a `🔕` body prefix; the #160 length marker doesn't apply. New `quick`
  column (auto-migrates).

### Changed

- **Rename `delivered_unverified` → `delivered_in_input_box` (#140).** The old name
  described what *didn't* happen; the new one what *did* (paste landed in the input
  box). Log token, CLI `--state`, JSON `display_state`, config key, and Go
  identifiers renamed; deprecated aliases for the two-minor cycle (see Deprecated);
  frozen ADR/CHANGELOG prose keeps the old name per the rename-freeze precedent.
- **CI `gofmt` check added to the required pipeline (#202).** `gofmt -l .` runs
  before `go vet` and fails on any drift — graduating gofmt-cleanliness from
  review-discipline to substrate (closes the gap behind the pre-#172 17-file drift).
- **ADR-0008 Reading B — K-counter interaction codified (#208).** Deprecation
  *with* a functioning alias **preserves** the K-counter (#163); removal **resets**
  it (aligns K with "does existing config still work?"). Worked example: the #177
  rename — deprecate v0.9.0 (K=3) → aliased v0.10.0 (K=4) → removal v0.11.0 (K=0).

### Deprecated

- **Legacy `delivered_unverified` surfaces (#140, earliest removal v0.12.0).** The
  `--notify-on-delivered-unverified` flag, the `notify-on-delivered-unverified` TOML
  key, `--state delivered_unverified`, and the JSON shadow fields all keep working
  but emit `WARN deprecated_surface_used … removal=v0.12.0`. Two-minor floor from
  v0.10.0 per ADR-0008.

### Fixed

- **`install.sh` robustness — `bin/` ownership + `getent` exit-2 shadowing (#193).**
  `bin/` is created via `install -d -o "$OPERATOR_USER"` (idempotent, fixes a stale
  root-owned dir) so the fallback `go build` can write it; `getent passwd` gains
  `|| true` so an `OPERATOR_USER=<typo>` surfaces the friendly #175 error instead of
  dying with exit 2 under `set -euo pipefail`.

## [0.9.0] — 2026-06-07

The substrate-vs-adapter rename release: the binary becomes `tmux-msg-claude`
(substrate + adapter), making sibling adapters (`tmux-msg-codex` etc.) cleanly
addable, and the rename is dogfooded as the inaugural worked example of the new
ADR-0008 deprecation policy (aliases + removal-WARNs, earliest removal v0.11.0).
Also lands the K=3 release-stability counter, a durable `verified` delivery
marker, and the assignee-on-claim dispatch convention.

Headlines:

- **Binary `claude-msg` → `tmux-msg-claude` (#177, 3-PR arc).** Encodes substrate
  + CLI-adapter per #174 Option 2; `cmd/`, the systemd template, a multi-target
  Makefile, and `install.sh --adapter=claude` all follow. Seamless via aliases for
  the deprecation cycle; resets the #163 K-counter.
- **ADR-0008 deprecation policy (#162) + its inaugural dogfood.** Two-minor-cycle
  removal floor, runtime `WARN deprecated_surface_used`, `### Deprecated`
  convention; the #177 rename is the first worked example (removal v0.11.0).
- **Durable `verified` delivery marker (#169).** A nullable `verified` column
  splits `delivered` rows into verified / `delivered_unverified` / unknown so the
  soft-failure is DB-queryable, not journal-only — `stats` (#147) + Prometheus
  (#146) + verify-token forensics (#153) become clean SQL.
- **K=3 release-stability counter (#163)** — three consecutive break-free releases
  across the five public surfaces gates the road to 1.0; the rename resets it, so
  v0.9.0 restarts the cycle.

### Added

- **`register` surfaces the queued backlog count (#151).** The `register` response
  gains a `queued` field (messages already waiting) so a spawn-per-task /
  post-restart chamber learns it has backlog without a separate `inbox` poll; soft
  `queued_error` on read-failure (honest `0` never confused with unknown). Richer
  announce/auto-deliver paths deferred to #204.
- **Durable `verified` marker for delivered messages (#169).** New nullable
  `verified` column (`1` verified / `0` unverified soft-fail / `NULL` pre-marker),
  written by `MarkDelivered` / `MarkDeliveredUnverified`; the `WARN
  delivered_unverified` journal line stays. New `DeliveredVerificationCounts`
  aggregation seam; orthogonal to `state` (still `delivered`), not added to per-row
  scans.
- **ADR-0008 — deprecation-policy ADR (#162).** Operator-ratified post-1.0 policy:
  two-minor-cycle removal floor (deprecate `v1.X`, earliest `v1.X+2`) with
  discretion, runtime WARNs, `### Deprecated` + `deprecated: true` JSON
  conventions; pre-1.0 keeps semver-explicit looseness.
- **K=3 release-stability tracker (#163).** Counts consecutive break-free releases
  across MCP schemas / CLI / `--format json` / DB schema / Go API; v0.7.0 + v0.8.0
  were additive (K=2), then the #177 rename resets it. README gains a "Release
  stability (the K-counter)" subsection.
- **`docs/chamber-dispatch.md` — assignee-on-claim convention (#180).** Claim an
  issue (assign yourself) before starting + check `assignees` before dispatching;
  the bus carries coordination *conversations*, the tracker carries the *persistent*
  "this is mine" state. Anchored to the 2026-06-07 cross-dispatch collision;
  CONTRIBUTING pointer added.

### Changed

- **Binary renamed `claude-msg` → `tmux-msg-claude` (#177, PR1).**
  `cmd/claude-msg/` → `cmd/tmux-msg-claude/`, systemd template →
  `tmux-msg-claude-mailman@`, multi-target Makefile, `install.sh --adapter=claude`
  (default). Module path unchanged (already substrate-honest). Public-surface
  change — resets the #163 K-counter.
- **Env var `$CLAUDE_AGENT_NAME` → `$TMUX_AGENT_NAME` (#177, PR2).**
  `internal/identity` prefers the new var, falls back to the legacy one for the
  cycle with a once-per-process `WARN deprecated_surface_used … removal=v0.11.0`.
- **Docs + in-binary help-text rename sweep (#177, PR3 — closes #177).** README,
  docs, usage/`--help`, identity errors, and MCP tool-schema descriptions adopt
  `tmux-msg-claude` / `$TMUX_AGENT_NAME`; ADRs left as historical records; the
  deprecation-alias detection strings keep the old names deliberately (they ARE the
  deprecation surface).
- **CONTRIBUTING deprecation-scope clarification (#162 follow-up).** Names that the
  policy covers all five public surfaces, distinct from the external-contract subset
  (Go API + DB) a downstream module pins; links the landed ADR-0008.

### Deprecated

- **`claude-msg` binary name + `claude-mailman@` systemd template → `tmux-msg-claude`
  / `tmux-msg-claude-mailman@` (#177).** Earliest removal **v0.11.0** (ADR-0008's
  inaugural worked example). `install.sh` installs binary + unit symlinks for the
  cycle; the `claude-msg` name emits `WARN deprecated_surface_used name=claude-msg
  removal=v0.11.0`.
- **`$CLAUDE_AGENT_NAME` → `$TMUX_AGENT_NAME` (#177 PR2).** Earliest removal
  **v0.11.0**; identity falls back with a once-per-process removal WARN.

### Fixed

- **gofmt hygiene sweep — 17 files (#172).** `gofmt -w` over pre-existing
  whitespace/alignment drift; adding a CI `gofmt -d` check is tracked at #202.

## [0.8.0] — 2026-06-07

The diagnostic-and-recovery-tooling release: a suite of read-only
bus-introspection commands (`stats`, `digest`, `tail`, `thread`), message
recovery (`resend`, `stranded`), a substrate-only reachability probe (`ping`),
and bus-discipline chrome (`🔕` no-reply, body-byte marker, crossed-message
`thread_freshness`), all on a newly-named `SendResponse` struct contract (#152).
Plus the public-launch docs groundwork: the Binnacle-coexist external contract
and the README rewrite.

Headlines:

- **`SendResponse` struct contract + recipient reachability (#152).** `send`
  returns a named-struct schema with a `recipient` block
  (`registered`/`alive`/`delivery_mode`/`mailman_running`/`pane_status`) queried
  fresh at send-time; `--strict` + `--wait-for-delivered`. The contract #155 +
  #157 extend.
- **Recovery surfaces — `resend` (#157), `stranded list|show|prune` (#142).**
  Replay a failed/unverified message byte-identically; recover the operator
  drafts the observe-gate archives.
- **Diagnostic suite — `stats` (#147), `digest` (#161), `tail` (#148), `thread`
  (#141), `ping` (#144).** On-demand aggregates, campaign-arc narrative, a live
  firehose, a reply-chain tree, and a substrate-only reachability probe — all
  read-only over the local DB.
- **Bus-discipline chrome — `🔕` no-reply-expected (#145), body-byte marker
  (#160), crossed-message `thread_freshness` (#155).**
- **Binnacle-coexist external contract — ADR-0007 + `CONTRIBUTING.md` (#179,
  implements #164 Option B).** tmux-msg stays MIT + standalone; Binnacle consumes
  it as an external Go module; the exported API + DB schema become stability
  surfaces under #162's deprecation policy.

### Added

- **`SendResponse` struct contract + recipient reachability (#152).** `send`
  (CLI + `tmux-msg.send`) returns a named-struct schema with a `recipient` block,
  queried fresh from registry + `tmux` + `systemctl`; `--strict` (fail when a
  registered recipient is unreachable) + `--wait-for-delivered`/`--timeout`.
  Additive — `ok`/`id`/`queued` unchanged; an unregistered recipient stays
  fail-loud regardless of `--strict`.
- **`resend <id>` — replay a failed/unverified message (#157).** Replays the
  original byte-identically as a new message with a `↻ Replayed` marker + a
  `replay` response block; `failed` replays directly, `delivered`/in-flight needs
  `--force` (the `delivered_unverified` case isn't DB-distinguishable until #169).
  New `replay_of`/`replay_of_at` columns; MCP `tmux-msg.resend`.
- **`send --reply-to` crossed-message `thread_freshness` signal (#155).** Threaded
  sends return `{stale, newer_in_thread[], you_replied_to, latest_in_thread}` —
  messages addressed to you and newer than your thread high-water-mark;
  `--block-on-stale` turns it into a hard refusal. Reuses `store.GetThread` (#141).
- **`claude-msg stats` — on-demand bus-traffic aggregates (#147).** Per-agent
  counts, delivery-latency p50/p95, window totals, top sender→recipient pairs from
  the local DB; `--window`/`--agent`/`--pair`/`--format`. The aggregation seam
  (`StatsPerAgent`/`StatsTopPairs`/`StatsTotals` + shared `parseWindow`) is reused
  by `digest`.
- **`claude-msg digest` — campaign-arc narrative summary (#161).** The qualitative
  sibling to `stats`: a by-counterparty table + an "in-flight threads (likely need
  follow-up)" view; a thread is closed when its latest message carries `🔕`.
  Calendar shortcuts (`today`/`yesterday`/`week`); reuses the #147/#141 seams.
- **`claude-msg tail` — live diagnostic firehose (#148).** Read-only `tail -f`
  over bus traffic (inserts + state transitions) with AND-composable
  `--from/--to/--kind/--state/--since` filters; rowid-polling (not `update_hook` —
  the mailmen are separate processes), WAL-safe. New `TailRows`/`MessagesByIDs`;
  resolves #137's two-mailman-journal correlation pain.
- **`claude-msg thread <id>` — reply-chain tree (#141).** Renders a `reply_to`
  chain as an ASCII parent→child tree (`○` root / `✓` delivered / `✗` failed /
  `…` in-flight); `--format tree|json`. Read-only sibling to `log` over the shared
  `store.GetThread` seam.
- **`claude-msg ping <agent>` — substrate-only reachability probe (#144).** A
  `kind=ping` the recipient's mailman answers via health checks (registered +
  pane-live), transitioning straight to `delivered`/`failed` without paste — no
  pane mutation. States: delivered (exit 0) / failed (69) / timeout (75); MCP
  `tmux-msg.ping`. Replaces the pane-polluting "send a test message" runbook step.
- **`claude-msg stranded list|show|prune` — paste-snapshot recovery (#142).**
  Operator-visible recovery for the `stranded_draft` rows the observe-gate
  archives when a delivery would clobber operator input (#92); `prune
  --older-than` required. Best-effort on large bracketed pastes (tmux may capture
  only the `[Pasted text #N]` placeholder).
- **`--no-reply-expected` bus-discipline flag (#145).** New `no_reply_expected`
  column + flag/MCP param; renders a `🔕` marker telling the recipient no ack is
  needed (reduces ack-cascade on FYIs).
- **Body-byte length marker in the bracket header (#160).** Bodies over a
  threshold (default 512) gain a trailing `· <size>` marker (`… · id 4825 ·
  2.3k`); `<n>b` under 1000, `<n.n>k` above (decimal ×1000). Configurable via the
  `render-byte-marker-threshold` TOML knob. `render.Message` gains a
  `byteMarkerThreshold` arg (pre-1.0 minor break, internal callers only).
- **`quartermaster→pilot` `/clear` PeerEdge (#167).** Mirrors the `bosun→pilot`
  edge (#60) now QM is an established dispatcher into Pilot's clear-before-task
  lifecycle; the edge stays exact (QM→any-other still denied).
- **ADR-0007 + `CONTRIBUTING.md` — Binnacle-coexist external contract (#179,
  implements #164 Option B).** tmux-msg stays MIT + standalone; Binnacle consumes
  it as an external Go module (MIT+GPL-3.0 clean); the exported Go API + DB schema
  become stability surfaces under #162's deprecation policy.
- **Docs for the v0.7.0 surfaces + public-launch prep.** README `### Canonical
  name mapping` (#143), README `### Delivery modes` (#138, caught in a post-close
  AC audit), and `docs/why.md` — the deployment-agnostic "Why tmux-msg?" pitch
  (first piece of the GitHub-launch doc package).

### Changed

- **README rewritten for the public launch (#156; restructures #143's
  canonical-name-mapping section from #166).** Landing-page-first, leads with the
  `docs/why.md` pitch, genericized off alcatraz-specific examples (substrate-first
  per ADR-0003), refreshed stale spots (bracket header #121/#122, shipped
  `register` CLI, v0.7.0 `--version`).
- **`tmux-msg.send` MCP description names the queued→delivered lifecycle (#156)**
  (+ points at `tmux-msg.message_status`) and `reply_to` threading, so a newcomer
  doesn't read "queued" as "delivered." Description string only.
- **`whereSince()` reader-startle comment (#176).** One-line comment noting
  `return "1=1"` is a compile-time constant for `--window all`, no user input
  interpolated. No behavior change.

### Fixed

- **`install.sh` fails loud on an unresolvable operator user (#175).** Drops the
  `${USER:-alex}` fallback; resolves `OPERATOR_USER` → `$SUDO_USER` → `$USER` with
  no last-resort guess, erroring (exit 1) if none resolves or it's `root` — closes
  silent-misconfiguration + shipping a maintainer's username in a public installer.
  README `## Install` gains a "what runs as root vs as you" subsection.
- **`docs/security.md` ASCII alignment (#192).** Centered the "Bus" label in the
  §1.3 diagram. Cosmetic.

## [0.7.0] — 2026-06-06

The operator-as-bus-participant release: `delivery_mode=mailbox-only` lets the
operator's bare shell register as a bus destination (chambers `send to=operator`,
operator polls `inbox`), a pre-paste safety net closes the popup-as-Unknown
draft-destruction failure mode from #105, and message recovery (`get`) + a
busy-chamber fast-path round out the delivery surface. The delivered-message
template is re-grounded on the compact bracket header.

Headlines:

- **`delivery_mode` + `mailbox-only` — operator joins the bus (#116, TOML knob
  #132).** New `agents.delivery_mode` column (default `paste-and-enter`); a
  `mailbox-only` pane is a destination the mailman never pastes into. Per ADR-0005
  it's a config-difference (one column), not a participant-supertype expansion.
- **Pre-paste safety check (#105 Half 2).** A final `AgentState` read immediately
  before each paste aborts delivery (reverts `delivering` → `queued` + `WARN
  pre_paste_safety_abort`) when the pane is `AwaitingOperator` or `Unknown` —
  belt-and-suspenders against the popup-destruction case that doesn't rely on the
  recognizer being perfect.
- **`get` / `tmux-msg.get` — fetch processed messages by ID (#111).** Recovery
  path for a delivery that landed in the store but was visually swallowed by the
  recipient's pane state; sender-or-recipient access (+ `privileged-agents`
  allowlist), no existence leak.
- **`working-deliver-immediately` opt-in (#106).** Opts the `StateWorking` branch
  out of backoff into the idle fast-path (~1s vs 3–57s) for
  coordination-latency-sensitive chambers; `AwaitingOperator` / `Compaction` /
  `Unknown` stay hard-deferred.
- **Bracket-header delivery template (#121).** Box-drawing rules → compact
  `[Bosun → Quartermaster · re 1d0c · id 8f54]` (narrow-viewport + mobile font
  coverage; `re:` → `re`, `──` → `·`).

### Added

- **`delivery_mode` for operator-as-bus-participant (#116).** `mailbox-only`
  registers a pane as a destination without a paste-expecting mailman; CLI
  `register --delivery-mode mailbox-only` + MCP `tmux-msg.register` param.
  `mailbox-only` implies `start_mailman=false` and short-circuits `state` to
  `idle` (no TUI to probe). Flip-back to `paste-and-enter` needs a manual mailman
  restart (the short-circuited startup left no resume trigger).
- **TOML `delivery-mode` per-agent override (#132).** `[agent.<name>]` /
  `[defaults]` `delivery-mode` overrides the DB column at mailman startup; invalid
  values `WARN config_delivery_mode_invalid` and the DB column wins. New
  `config.ResolveString` helper (sister to `ResolveBool` / `ResolveDuration`).
- **Pre-paste safety check (#105 Half 2).** `tmuxio.IsPasteUnsafe(state)`
  centralizes the policy (unsafe for `AwaitingOperator` + `Unknown`);
  `--pre-paste-safety-disabled` / TOML knob, default on. Recognizer-improvement
  (Half 1) tracked at #133.
- **`get` subcommand + `tmux-msg.get` MCP tool (#111).** Fetch a processed
  message by full or short (4-char) public_id; disambiguation on prefix
  collision; `privileged-agents` extends the sender/recipient access model;
  not-authorized and not-found return the same error class.
- **`working-deliver-immediately` (#106).** Per-agent opt-in fast-path for
  `StateWorking` deliveries (Claude Code buffers mid-turn keystrokes, so the paste
  is structurally safe); verify-token retry + `delivered_unverified` is the safety
  net for the observe→paste race.

### Changed

- **Delivery template re-grounded on the compact bracket header (#121).**
  `[Sender → Recipient · re <id> · id <id>]` + blank line + body, replacing the
  U+2500 box-drawing rules that wrapped on mobile viewports and lacked font
  coverage. Information content (sender / recipient / thread / id / clock) and
  `id NNNN` grep workflows preserved.
- **AskUserQuestion canary fixture refreshed post-v0.6.0 (#133).** Added a
  2026-06-06 capture; the canary now checks both fixtures. Empirically
  **disconfirms** the 2026-06-05 marker-drift theory — the existing marker matches
  the popup the operator was in, so that incident's cause was elsewhere; the #105
  pre-paste safety net is the load-bearing protection regardless.
- **Doc precision: `ObserveGate` is "near-read-only", not strictly read-only
  (#126).** v0.4.0's `📫` mailbox nudge (#95) is a one-character input-row
  injection, so the strictly-read-only framing was overstated; corrected at the
  README + observe-gate doc surfaces. The `AgentState` probe stays strictly
  read-only.
- **Doc precision: stale v0.2.x migration paragraph (#124).** v0.4.0's strict TOML
  decode (#94) makes unknown keys fail the config load (not WARN-and-continue);
  the README migration note now reflects strict-fail + the deprecated-key-removal
  recovery.

### Fixed

- **Flaky `TestServe_PostCompactPauseDelaysNextDelivery` (#127).** Measure the
  post-compact gap via the store's `delivered_at` (stamped in `MarkDelivered`)
  rather than `time.Now()` at poll-observation time, removing ~4ms poll jitter
  that occasionally dipped below the 80ms threshold. (Surfaced in PR #125.)

## [0.6.0] — 2026-06-05

The substrate-naming-honesty release: two hard-cutover renames re-ground the MCP
wire surface and the core terminology on the substrate's own vocabulary — no alias
period, one restart window.

### Changed

- **MCP wire-surface re-grounded on the substrate name (#112, ADR-0004).** The MCP
  server name + tool-method prefix flip `semaphore` → `tmux-msg` (all 10 tools, e.g.
  `tmux-msg.send`), as do the control-command names (`mcp-restart-semaphore` →
  `mcp-restart-tmux-msg`, + enable/disable). Hard cutover per ADR-0004 §Decision (4)
  — no alias period; every chamber updates `.mcp.json` + restarts Claude Code in one
  ~5-min window.
- **Terminology re-grounded `chamber` → `agent` (#107, ADR-0005).** The per-pane
  primitive is renamed from project-local `chamber` jargon to the substrate-honest
  `agent` already in its identifier vocabulary (`agents` table, `--agent`): Go
  identifiers (`ChamberState` → `AgentState`) swept across `cmd/` + `internal/`, MCP
  `semaphore.chamber_state` → `tmux-msg.agent_state` (bundled into the same cutover),
  doc prose swept. Out of scope per ADR-0005 §Decision (2): ADR prose stays frozen
  accurate-to-time; chamber-level CLAUDE.md files are project-local lexicon (bridge
  note in alcatraz-infra#21).

## [0.5.0] — 2026-06-05

Project re-grounded on its substrate primitive (#97): renamed `cli-semaphore` →
`tmux-msg`.

### Changed

- **Project renamed `cli-semaphore` → `tmux-msg` (#97).** A substrate-class
  accuracy correction, not cosmetic: the substrate IS tmux (pane registry +
  paste-and-Enter delivery + per-pane chrome detection); the CLI tool in the pane is
  downstream. Surfaces: repo + Go module path (Forgejo keeps URL redirects),
  operational dirs (`/etc/cli-semaphore/` → `/etc/tmux-msg/`, `/var/lib/…`
  likewise), config constants + help text. Unchanged (CLI-flavored, not
  substrate-flavored): the `claude-msg` binary, the `claude-mailman@` unit, and the
  `semaphore` MCP server name. Migration: the v0.5.0 binary reads the new paths;
  operators with custom paths `mv` the old dirs before starting it. (The
  `ChamberState` identifier rename + Binnacle's references are tracked separately as
  #107.)

## [0.4.0] — 2026-06-04

Hardening pass on the v0.3.0 observe-gate substrate-shift: strict TOML config
decoding, the `📫` mailbox visibility nudge, a multi-line draft-archive fix, and
the dead-probe-and-watch-code sweep.

### Fixed

- **Multi-line draft truncation in the observe-gate (c) flush (#96).**
  `extractInputContent` returned only the first sentinel row, so a multi-line
  operator draft archived as `stranded_draft` kept only line 1 while `Ctrl+U`
  cleared the whole buffer — (c) Clear-paste-archive silently degraded to the
  rejected (b) Clear-and-discard. Now walks from the sentinel row down to an
  input-area boundary (`⏵⏵` status marker or 20+ `─`), joining continuation rows.
  (Surfaced by a v0.3.0 post-deploy session that archived 123 bytes of a
  multi-paragraph draft.)

### Added

- **Strict-mode TOML config decoding (#94).** `config.LoadFrom` fails the load on
  any unknown key (naming it) via `MetaData.Undecoded()`, replacing the
  silent-drop + post-hoc WARN — so a typo or a lingering legacy probe-and-watch
  knob fails loud, matching the v0.3.0 fail-loud discipline.
- **📫 mailbox notification for pending bus messages (#95).** When the
  observe-gate first sees `StateAwaitingOperator` (operator drafting), the mailman
  injects a single `📫` into the input row as a one-shot "a message is waiting"
  signal — once per delivery cycle (`OnOperatorTyping` callback), no cleanup
  (operator-deletes-or-it-rides-along, sibling to the (b)-rejected discipline).
  Restores the visibility the retired `─` probe dashes used to give.
  `--notify-emoji-disabled` knob; `PendingMessageMarker` + `NotifyPendingMessage`
  surface.

### Removed

- **Dead probe-and-watch primitives + legacy gate knobs (#94).** Follow-up sweep
  to v0.3.0's observe-gate substrate-class shift (deferred from PR #93 to keep
  that diff scoped): removes `internal/tmuxio/probe.go` + `probe_test.go` +
  `pin_test.go` wholesale (`WaitForQuietPane`, `QuickPresenceProbe`,
  `InputRowHasContent`, `analyzeDelta`, the `DeltaKind` verdict surface, the
  `OperatorInputRowGate` pin), the six legacy `--quiet-*` / `--quick-presence-probe`
  / `--prompt-sentinel-gate` CLI flags + their `config.Block` / `ResolvedView`
  fields + `config show` lines. `PromptSentinel` + a parse-only `isInputRowQuiet`
  survive into `state.go`; the marker canary tests migrate to
  `state_canary_test.go`. A config still referencing a removed key now fails the
  load loudly (per the strict decoder above).

## [0.3.0] — 2026-06-04

The chamber-state-visibility release: the `ChamberState` read-only-observe
primitive (#69 campaign) lands the five-state vocabulary — `idle` / `working` /
`unknown` / `at-rest-in-compaction` / `awaiting-operator` — and the mailman's
pre-delivery gate is rebuilt on top of it, replacing the multi-second
probe-and-watch flow with a zero-pane-mutation observe-gate (~72s/138s → ~3–5s
typical). Ships alongside host-level config, a monitoring stack, and the
`/clear` peer-edge exception layer.

Headlines:

- **`ChamberState` read-only-observe probe (#69 / #71).** "Knock at the door
  without waking the inhabitant" — two `capture-pane` snapshots + a cursor query
  classify a chamber into five states with zero pane mutation. Consumed by
  `claude-msg state` (#72) and the `semaphore.chamber_state` MCP tool (#73);
  detection markers populated by #70 (compaction) + #79 (AskUserQuestion popup).
- **Observe-gate replaces probe-and-watch (#92).** On by default for all
  chambers; read-only, ~3–5s typical vs the legacy gate's 72s/138s. Legacy
  `quiet-*` / `prompt-sentinel-gate` / `quick-presence-probe` knobs deprecated
  to runtime no-ops with a startup WARN.
- **Host-level config file (#54).** `/etc/cli-semaphore/config.toml`
  (`CLAUDE_MSG_CONFIG`-overridable), CLI-flag > per-agent > defaults >
  compile-time precedence chain + a `config show` resolver.
- **Monitoring stack (#42 / #45 / #39 / #41).** `claude-msg health` +
  `status --today` source operational state from journalctl + systemd
  (deliver-time percentiles, crash counts) so tooling stays decoupled from the
  mailmen.

### Added

- **`tmuxio.ChamberState` read-only-observe probe (#71).** Five-state
  classification from two 200ms-apart `capture-pane` reads, zero send-keys; an
  `Evidence` struct carries the classification reason. v1 detects
  idle/working/unknown; compaction + awaiting-operator markers wired but inert
  until #70/#79.
- **Cursor-position-aware ChamberState v2 (#69).** Adds a read-only
  `display-message` cursor query to split cursor-at-sentinel (idle, incl. Claude
  Code ghost-text) from cursor-past-sentinel (operator mid-typing →
  awaiting-operator). Graceful degrade to the v1 cursor-less heuristic on query
  failure.
- **Compaction detection — `/compact` UI capture (#70).** `CompactionMarker` =
  `"Compacting conversation…"`, matched ahead of the working-check so an
  animating compaction UI classifies as `at-rest-in-compaction`, not `working`.
- **AwaitingOperator detection — AskUserQuestion popup capture (#79).**
  `AwaitingOperatorMarker` populated from the popup footer; a chamber showing the
  question popup classifies as `awaiting-operator`.
- **Chamber-state consumer surfaces (#72, #73).** `claude-msg state --agent NAME
  [--format text|json]` (#72) and the `semaphore.chamber_state` MCP tool (#73)
  share one `resolveChamberState` helper so the JSON schema is identical across
  surfaces (durable per the ADR-0002 carry-forward spec).
- **Observe-gate + `KindStrandedDraft` (#92).** `ObserveGate` polls
  `ChamberState` + a content-hash to decide delivery; on a stale operator draft
  it archives the input as a self-addressed `stranded_draft` (cap-bypass) before
  clear+paste. New `gate-disabled` / `poll-interval-min|max` /
  `input-stale-threshold` knobs.
- **Prompt-sentinel + quick-presence pre-gates (#63 Parts 1+2).**
  `QuickPresenceProbe` (~50ms write+observe, detects operator-typing-now) and
  `InputRowHasContent` (read-only, detects a draft sitting in the buffer);
  composable, sentinel-first. Subsumed by the #92 observe-gate later in the same
  release.
- **Host-level config file (#54).** Precedence chain + `config show` resolver;
  silent fallback on a missing file, WARN-and-continue on a malformed one.
- **Monitoring stack (#42, #45, #39, #41).** `internal/healthscan` +
  `claude-msg health [--since DUR] [AGENT...]` + `status --today`: counters,
  deliver-time p50/p95/p99, systemd crash counts, all sourced from journalctl +
  systemd.
- **Bulk MCP refresh — `claude-msg refresh-all-mcps` (#62).** Fires the
  `mcp-restart-semaphore` macro per registered agent after a binary deploy;
  operator-only CLI (no peer-invokable MCP variant — DoS-amplification class).
- **`claude-msg track --watch` (#49).** Polls message state and re-renders on
  each transition until terminal/timeout; replaces the "ping me when consumed"
  wrapper script.
- **`claude-msg discover --apply-aliases` (#46).** Folds a long `--resume` value
  containing an existing canonical short-name into an alias instead of creating a
  duplicate registry row; ambiguous matches still create rows for manual
  disambiguation.
- **`/clear` whitelist + `PeerEdges` per-edge exceptions (#60).** Adds `clear` to
  the control allowlist as globally-denied, plus a narrow (sender, recipient)
  edge layer; the first edge is Bosun → Pilot as a token-exhaustion rescue path.
- **Uninstall path — `uninstall.sh` + README "Removal" (#80).** Idempotent,
  default-safe (leaves the SQLite DB), `--purge` with TTY confirmation; refuses
  to run from inside the data dir.
- **Delivery-failure notification (#53).** The mailman auto-inserts a
  `delivery_failure_notice` back to the sender on terminal failure (cap-exempt
  via new `Store.InsertNotice`), loop-guarded so a failed notice spawns no
  notice. Independent `--notify-on-failed` / `--notify-on-delivered-unverified`
  toggles.
- **Diagnostic playbook (`docs/diagnostic-playbook.md`, #65).**
  Sender-outbox-first triage flow (store → mailman journal → external system)
  for a reported missed message.
- **Discipline-pins + CI lint.** `check-pin-slugs` lint enforcing ADR-0001's slug
  register (#51); ADR-0001 amended with the `OperatorInputRowGate` +
  `CapExemption` slugs (#55); a cross-process cap-as-ceiling pin (#33); a
  perf-skip-composition pin (#67).
- **ADR-0002 — chamber-state carry-forward spec for Binnacle M6b (#74).** Names
  what of the `ChamberState` primitive carries to Binnacle verbatim vs what's
  bridge-specific.

### Changed

- **Probe-and-watch quiet-gate flipped to opt-in (default OFF), then subsumed by
  the observe-gate (#92).** `--quiet-disabled` default → `true` after the
  Binnacle M2.11 exchange showed up to 5 min worst-case latency without
  preventing the collisions it targeted; the observe-gate (#92, on by default)
  is the successor.
- **Probe-and-watch gate redesigned to an operator-only two-dash check (#52)** —
  *behavioral break (pre-1.0 minor).* Four-way verdict → two-way
  (`DeltaQuiet`/`DeltaInputActivity`); conversation-area streaming no longer
  blocks delivery; `--quiet-tui-backoff` removed.
- **Message-header clock now renders local time** (stored `CreatedAt` stays UTC)
  so headers correlate with journalctl's local-time prefix.
- **`AwaitingOperatorMarker` canary hardened (#89).** Adds an explicit
  empty-marker guard so a regression to the `""` placeholder can't pass via
  `strings.Contains(g, "")`.
- **README "Diagnosing a failed or unverified message" section (#48).** Walks the
  `track` → journalctl → fix flow with common cause patterns.

### Fixed

- **PromptSentinel NBSP encoding bug — silent since PR #66.** The sentinel
  constant used a regular space (U+0020) but Claude Code emits `❯` + NBSP
  (U+00A0), so the gate never matched a real pane; fixed with the NBSP escape + a
  capture-derived golden fixture + byte-encoding canary tests. (PR #66 / #77)
- **TOML knobs `quick-presence-probe` + `prompt-sentinel-gate` now take effect.**
  Both were wired into flag-help + `ResolveBool` but never added to
  `config.Block`'s struct/switch, so they silently no-op'd to defaults (shipped
  with PR #64 / #66).
- **CLI flag-ordering trap closed (#44).** `control alice --command compact`
  (recipient-first) no longer drops `--command`; a `reorderFlagsFirst` helper
  reorders flags ahead of positionals across all positional-taking subcommands,
  and `control` auto-binds a trailing positional to `--to`.
- **`WARN drift_check_ambiguous` carries the fix recipe inline (#47).**

### Deprecated

- **Legacy probe-and-watch flags + TOML knobs (#92):** `quiet-disabled`,
  `quick-presence-probe`, `prompt-sentinel-gate`, `quiet-observe-window`,
  `quiet-input-backoff`, `quiet-max-wait` — all runtime no-ops, subsumed by the
  observe-gate; the mailman startup logs a WARN naming any that are set.

### Removed

- **Probe-and-watch-coupled tests** — `serve_quiet_test.go` (3 tests) +
  `TestPin_OperatorInputRowGate_QuickProbeSkippedWhenSentinelPromotes`, all bound
  to behavior the observe-gate replaced.

### Known limitations

- **`store.AddAlias` / `SetAliases` cross-canonical collision check has a TOCTOU
  window** — narrowed to microseconds by `_txlock=immediate` (#29) and
  alex-as-sole-registrar in practice; tighten (check inside the UPDATE txn) if
  concurrent register ever becomes real.

### Notes for 1.0 trigger (Surveyor review of v0.2.0)

Before 1.0 we want **K=3 release stability** across all public surfaces (MCP
schemas, CLI args/flags/exit codes, `--format json` shapes, DB schema, the
public Go API for `discover`/`store`/`tmuxio`) + a committed deprecation policy +
the Binnacle-absorb-or-coexist decision settled.

## [0.2.1] — 2026-05-31

### Fixed

- **Q(a): exact-match alias ambiguity in canonical resolution.** The
  Pass-1 exact-match logic in
  `discover.Walker.{LookupByName,PaneAgentName}WithCanonicals`
  walked canonicals in slice order and returned the first hit. When
  two canonicals shared an alias (or one canonical's name was
  another's alias), the resolver silently picked by slice order
  instead of flagging ambiguous. New `exactMatches` helper collects
  ALL canonical matches; >1 returns ambiguous=true.
- **Q(a): registration-time alias collision rejection.** New
  `store.ErrAliasCollision`. `SetAliases` / `AddAlias` now reject
  cross-canonical collisions at registration time (an alias already
  claimed as another agent's name OR as another agent's alias). The
  `semaphore.register` MCP handler surfaces the error verbatim so
  the operator knows immediately. Self-rebind (re-adding the agent's
  own alias) stays idempotent.

### Changed

- **Q(b): drift-ambiguous + drift-unrecoverable now MarkFailed by
  default.** Previously these paths logged WARN and delivered to the
  drifted (or ambiguous) pane — re-creating the silent-bad-delivery
  class for autonomous receivers (the 2026-05-31 misdelivery
  scenario). v0.2.1 changes the default: MarkFailed surfaces the
  issue immediately to the sender. New `--drift-soft-fail` flag
  preserves the pre-v0.2.1 behaviour for ops that need it.

## [0.2.0] — 2026-05-31

### Added

- `--version` flag on `claude-msg` (with `-v` / `version` aliases).
  Built-time stamping via `-ldflags` from `git describe`. Bare
  `go build` reports `dev`.
- Pre-delivery silent-drift detection (#37). The mailman now reads
  the registered pane's `--resume` argument before delivery; if it
  doesn't match the expected agent, runs discover to find where the
  agent moved to, updates the registry, and retries on the new pane.
  Closes the silent-misdelivery gap surfaced 2026-05-31.
- Discover canonical-name + alias resolution (#38). `agents` table
  gains an `aliases` column. `semaphore.register` accepts an optional
  `alias` field. Resolution order: exact canonical → exact alias →
  case-insensitive substring fallback. Ambiguous matches are logged
  rather than guessed.
- `store.SetAliases` / `store.AddAlias` (idempotent).
- `discover.Walker.PaneAgentName` (raw, no canonicals).
- `discover.Walker.LookupByNameWithCanonicals` and
  `PaneAgentNameWithCanonicals` for canonical-aware lookup.

### Changed

- The mailman serve loop now opts into the silent-drift guard via
  `serveOpts.DriftCheckDisabled` (default off in production, set
  true by tests that don't fake `ListPanesWithPID`).
- Probes are now backspaced on `DeltaTUINoise` so they don't
  accumulate in the input box during long agent-busy stretches
  (cd969ea — was visible to operator as "probe creep").


## [0.1.0] — 2026-05-31

Initial tagged release. The repository contains the full MVP plus
two days of post-MVP hardening; this tag is the baseline going
forward, not a "first release" cut. The list below is intentionally
condensed — see git log for full audit.

### Core (MVP, M1-M7)

- SQLite store package: schema migration, WAL pragmas, agents +
  messages CRUD (#2).
- `send` subcommand with cap enforcement + JSON contract (#3).
- `inbox` + `status` subcommands (#4).
- `agents` + `whoami` discovery subcommands (#15).
- tmux delivery primitive: named-buffer paste + post-paste
  verification (#5).
- `serve` mailman daemon: loop, orphan recovery on startup (#6).
- systemd template unit + per-agent journal logging (#7).
- `pause` / `resume` operator controls (#8).
- `reset --confirm` for wedged-state recovery (#9).
- `--reply-to` flag + threaded headers (#10).
- `log --thread <id>` inspection (#11).
- Boot-time pane discovery (#12).
- Install script + alcatraz-infra integration (#14).
- MCP subcommand: native semaphore.* tools (#16).

### Post-MVP

- Identity precedence helper: explicit override / `$CLAUDE_AGENT_NAME`
  / `$TMUX_PANE`→registry (#27).
- `claude-msg control` CLI subcommand mirroring `semaphore.control`
  (#26).
- Whitelisted control commands with two-axis (self/peer) scope
  (#24): `compact`, `rename`, `cost`, `help`,
  `mcp-enable-semaphore`, `mcp-disable-semaphore` (self-only after
  scope flip), `mcp-restart-semaphore` (peer-safe macro).
- `semaphore.message_status` + `claude-msg track <id>` for delivery
  state (#31).
- Atomic cap enforcement: `_txlock=immediate` + in-transaction depth
  check; `ErrRecipientQueueFull` / `ErrSenderBacklogFull` sentinels
  (#29).
- Pre-delivery quiet-pane gate (probe-and-watch). Four-way verdict:
  Quiet / InputActivity / TUINoise / ProbeMissing. Input row
  identified by where the probe landed (not cursor_y). Probes
  cleaned up on every exit path. Watchdog-aware sleeps so long
  backoffs don't trip WatchdogSec (#30, #32, hotfixes 5a0f0ee
  through cd969ea).
- Verify-after-Enter soft-fail: `ErrUnverifiedDelivery` returns when
  paste/Enter mechanically completed but the token wasn't surfaced
  within ~5s. Mailman marks delivered + WARN rather than failed
  (510e74c).
- 500ms settle delay between `paste-buffer` and `send-keys Enter` so
  the TUI ingests the paste before the submit keystroke (f01c370).
- Probe backspaced on `DeltaTUINoise` so probes don't accumulate
  during long agent-busy stretches (cd969ea).

### Tests

- Concurrent regression for cap-as-ceiling property
  (`internal/store/messages_concurrent_test.go`).
- Wire-shape contract tests for `trackResult` (CLI/MCP byte-identity
  + `omitempty` contract).
- Verdict regression tests for the probe-and-watch gate, including
  the rendering-cursor-elsewhere case from the 2026-05-31 Bosun
  incident.

### Operator surface

- Documentation, README, install path documented for alcatraz.
- Forgejo Actions CI workflow (without `-race` — CI runner lacks
  cgo; local pre-commit uses `-race`).

### Known limitations

- `discover` matches `--resume` argument values verbatim; canonical
  short names (`bosun`, etc.) don't auto-resolve to long names
  (`Master Bosun of Nimbus`). Operator workaround: `semaphore.register
  name=<canonical> force=true` after a tmux restore. Tracked as #38.
- Silent pane drift at delivery time isn't caught by auto-heal —
  the existing recovery only fires on "can't find pane" errors.
  Tracked as #37.

[Unreleased]: https://git.frankenbit.de/frankenbit/tmux-msg/compare/v0.17.0...main
[0.17.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.17.0
[0.16.1]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.16.1
[0.16.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.16.0
[0.15.1]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.15.1
[0.15.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.15.0
[0.14.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.14.0
[0.13.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.13.0
[0.12.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.12.0
[0.11.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.11.0
[0.10.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.10.0
[0.9.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.9.0
[0.8.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.8.0
[0.7.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.7.0
[0.6.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.6.0
[0.5.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.5.0
[0.4.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.4.0
[0.3.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.3.0
[0.2.1]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.2.1
[0.2.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.2.0
[0.1.0]: https://git.frankenbit.de/frankenbit/tmux-msg/releases/tag/v0.1.0
