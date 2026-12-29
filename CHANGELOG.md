# Changelog

## 0.18.0 - 2026-12-29

### 변경
- `jhste-handoff`를 문서 세 개(915단어)에서 하나(324단어)로 줄였습니다. 일회용과 지속용 구분, 10개 항목 양식, 작업 단계 나누기, 추천 스킬 목록을 없애고 작성 시각과 재확인, 첫 행동, 확인한 사실과 추측, 결정과 제한, 출처, 진행 중인 작업만 남겼습니다.
- 인수인계 문서의 기본 위치를 임시 폴더에서 `~/handoffs/`로 바꾸고, 상태가 바뀌면 덧붙이지 않고 같은 문서를 고쳐 쓰게 했습니다.
- `jhste-to-tickets`에 날짜를 기다리는 추적 이슈 작성 기준을 추가했습니다. 확인 날짜, 확인 방법, 결과별 행동, 종료 조건, 건드리면 안 되는 것을 적습니다.
- 이슈는 저장소가 쓰는 언어로 쓰고, 라벨은 저장소 정책을 따르며, 맡은 작업자가 없는 이슈는 정책에 정한 방법으로 표시하게 했습니다.

### 삭제
- `jhste-handoff`의 `references/portable.md`와 `references/durable.md`를 삭제했습니다.

## 0.17.4 - 2026-12-24

### 변경
- `jhste-coding`의 목표를 "가장 작은 변경"에서 "요청한 결과를 끝까지 완성하고, 작업 깊이를 요청에 맞추는 것"으로 바꿨습니다. 단순 수정은 계속 좁게 유지하고, 과감하거나 완성도 높은 결과를 요청받으면 소소한 수정으로 끝내지 않도록 했습니다.
- 같은 기준에 맞춰 `jhste-coding`의 기본 프롬프트를 수정했습니다.
- Claude Opus 5.6으로 요청 2종을 변경 전후 한 번씩 비교했습니다. 좁은 버그 수정은 전후 모두 한 줄만 바꿨고, 과감한 개선 요청은 전후 결과가 비슷해 뚜렷한 차이를 확인하지 못했습니다. 스킬 선택 기준과 다른 스킬은 변경하지 않았습니다.

## 0.17.3 - 2026-11-21

### 변경
- `jhste-diagnosing-bugs`가 문서·요약·이전 보고와 로그·데이터 행·응답·트레이스 같은 원본 자료가 서로 다를 때 원본 자료를 믿고 그 불일치를 보고하도록 보완했습니다.
- 실제 모델 대상 평가는 실행하지 않았습니다. 스킬 선택 기준·다른 스킬·모델 설정은 변경하지 않았습니다.

## 0.17.2 - 2026-11-11

### 변경
- `jhste-handoff`가 대화에만 남은 중요한 요구사항·제약·완료 조건과 다음 실행자가 다시 접근할 수 없는 근거의 최소 내용을 보존하도록 보완했습니다.
- portable handoff는 다음 실행자가 접근할 수 있고 전달 시점까지 유지되는 위치를 사용하며, 중요한 접근·수명 제한을 명시하도록 했습니다.
- 승인·거부의 근거·대상·범위를 유지하고, 일시적 실패를 영구 금지로 전달하거나 인수인계를 새 권한으로 해석하지 않도록 명확히 했습니다.
- 새 스킬이나 필수 양식을 추가하지 않았으며, 스킬 선택 기준·모델 설정·전역 `AGENTS.md`는 변경하지 않았습니다.

## 0.17.1 - 2026-10-25

### 변경
- 데이터 계약·공유 상태를 변경할 때 타입, 상태 소유권·수명, 영속성과 원자성 경계를 먼저 확인하도록 코딩 지침을 보완했습니다.
- 새 구현·의존성을 추가하기 전에 적합한 기존 코드·표준 기능·설치된 의존성을 확인하되, 정확성과 보안을 우선하도록 명시했습니다.
- 관련 호출·소비 경로 확인, 코드 이동 시 기존 검증·계약 보존, 영향받는 호출부·기존 테스트·픽스처의 일관된 수정을 명시했습니다.
- 별도 절차나 체크리스트를 늘리지 않고 기존 코딩·버그 진단 문장을 보완했습니다. 스킬 선택 기준과 독립 재검토 절차는 변경하지 않았습니다.

## 0.17.0 - 2026-10-07

### Changed
- Made `jhste-grill` and `jhste-domain-modeling` read-only with respect to repository documents unless the request also asks to record, write, update, edit, or maintain glossary or ADR artifacts.
- Made `jhste-code-result-double-check` read-only for review, recheck, verify, audit, and double-check requests unless correction is explicitly requested; authorized fix requests still correct in-scope gaps and refresh invalidated evidence.
- Changed new fallback domain-document naming to `GLOSSARY.md` and `GLOSSARY-MAP.md` while preserving repositories that already use legacy `CONTEXT.md` and `CONTEXT-MAP.md`.
- Added a stop condition to `jhste-coding` so verified work does not start unrequested review or hardening rounds.
- Added maintenance guidance to prefer deterministic validators, CI, linters, type checks, builds, or tests over model-facing prose for mechanically detectable recurring failures.
- Re-reviewed Matt Pocock's upstream at `6fd9479`, OpenAI GPT-5.6 guidance, and Anthropic Claude Fable 5.1, Sonnet 5.5, Opus 5.5, and general prompting guidance; synchronized attribution, routing contracts, metadata, and both READMEs.
- Kept `jhste-handoff` behavior unchanged after re-review and removed one stale reference to the retired `finalizer` role from its durable handoff guidance.

## 0.16.0 - 2026-09-13

### Changed
- Left subagent selection, worker contracts, coordination, and verification policy to the active harness instead of maintaining a separate skill that cannot know worker capability or runtime configuration.
- Synchronized package metadata, validation, maintenance guidance, attribution, routing fixtures, and both READMEs for the ten-skill package.

### Removed
- Removed `jhste-subagent-orchestration` and its worker-contract and control-state references.
- Removed the orchestration-only routing fixture. Delegation requests now use the harness's native instructions and tools without loading a package skill.

### Upgrade
- Retire `jhste-subagent-orchestration` from every active copy-based discovery path so the removed skill cannot continue routing work from a stale installation. The tested README upgrade block backs it up alongside previously retired skills before copying the current package.

## 0.15.0 - 2026-09-12

### Added
- Added `jhste-code-result-double-check` to independently recheck completed or submitted code results against requirements, the task-owned diff, current code, and verification evidence, correct in-scope gaps, and verify the resulting state.
- Added read-only pull-request validation, package/metadata/link regression tests, tested copy-upgrade instructions, and deterministic release-note extraction. The publication workflow verifies npm tarball integrity and creates GitHub release notes from this changelog after verifying the registry version.

### Changed
- Replaced `jhste-implementation-finalizer` rather than retaining an alias. The successor preserves authority, ownership, caller-visible contracts, and honest verification without PR-publication ceremony or a required extra worker.
- Clarified positive routing boundaries among coding, diagnosis, prototyping, and independent code-result rechecking. Ordinary coding retains self-verification and does not automatically invoke double-check.
- Updated static routing fixtures for natural Korean requests, read-only authority, explicit publication, known review fixes, and the removed review targets. Static fixtures do not measure live model selection; representative live sentinels are documented in `MAINTENANCE.md` and must be evaluated separately.
- Synchronized both READMEs, package metadata, and the explicit package allowlist. Existing coding, grill, diagnosis, prototype, and orchestration skill contracts remain unchanged.

### Removed
- Removed `jhste-pr-review` and `jhste-review-followup`. Review-only tasks use the harness or general GitHub tools; verified known fixes use `jhste-coding`, and uncertain root causes use `jhste-diagnosing-bugs`. Their previous automatic posting or branch-update conventions are not inherited by double-check.
- Removed `jhste-implementation-finalizer` from the active and published skill set. The package now contains eleven skills.

### Upgrade
- `npm update -g jhste-skills` alone does not synchronize copy-based agent installations. Update the npm package, identify the agent's actual discovery paths, back up package-owned installed directories outside those paths, then install the new files.
- Retire `jhste-pr-review`, `jhste-review-followup`, and `jhste-implementation-finalizer` from every active discovery path. Preserve local customizations and unrelated skills; do not delete all `jhste-*` directories. Both READMEs include the same tested backup-and-copy procedure.
- Refresh the agent and confirm that `jhste-code-result-double-check` is discovered and the three old names are absent. Symlink or installer-managed installations require their own appropriate update mechanism.

## 0.14.5 - 2026-09-07

### Changed
- Updated `jhste-coding` to read explicitly referenced or unambiguously linked issues, specifications, tickets, ADRs, and handoffs before editing, using them to recover intended behavior, acceptance criteria, constraints, and non-goals without treating incidental implementation detail as mandatory.
- Updated `jhste-coding` to reuse a cheap focused pre-change signal after the edit when one is readily available, without forcing a new pre-change check or broader validation.
- Released package version `0.14.5`.

## 0.14.4 - 2026-09-06

### Changed
- Updated `jhste-coding` to inspect the final task-owned diff for unnecessary, over-complex, or weakly-assumed parts, removing before simplifying, leaving sound work unchanged, and re-running any check the cleanup invalidates.
- Synchronized both READMEs and released package version `0.14.4`.

## 0.14.3 - 2026-09-05

### Changed
- Updated `jhste-coding` to report a pre-existing bug or unrelated problem noticed during the work as a follow-up instead of fixing it, unless the requested behavior cannot work without that fix.
- Added an `Approaches tried and set aside` section to the portable handoff so the next executor does not repeat abandoned approaches.
- Re-reviewed the Anthropic Claude Fable 5.1 guidance and general Claude prompting best practices, synchronized both READMEs, and released package version `0.14.3`.

## 0.14.2 - 2026-09-05

### Changed
- Updated `jhste-to-tickets` to draft the issue graph with visible uncertainty and ask a user-owned question alongside the draft instead of before it.
- Updated `jhste-prototype` to resolve an ambiguous question or evidence surface from the surrounding code and record that assumption when the user is unavailable.
- Re-reviewed Matt Pocock's upstream at `3cca18b` with no adopted changes, recorded the OpenAI GPT-6 Astra prompting guidance reviewed for these behaviors, synchronized both READMEs, and released package version `0.14.2`.

## 0.14.1 - 2026-09-03

### Changed
- Updated `jhste-subagent-orchestration` to keep safe head-owned work moving while workers are pending when the harness allows it, waiting only at real dependency barriers.
- Updated `jhste-coding` to prefer targeted edits over rewriting otherwise unchanged files when behavior is equivalent.
- Synchronized both READMEs, recorded the Anthropic Claude Fable 5.1 prompting guidance reviewed for these behaviors, and released package version `0.14.1`.

## 0.14.0 - 2026-08-17

### Added
- Added `jhste-to-questionnaire` for turning facts or decisions the current user cannot supply into focused questions for the customer, stakeholder, domain expert, security/legal/compliance team, vendor, or other respondent who actually owns the missing knowledge.
- Added an on-demand merge/rebase conflict reference under `jhste-coding` that recovers both sides' intent from repository history, preserves compatible intent, avoids inventing unrelated behavior, and permits abort/restart when the current operation is unsafe or based on stale assumptions.

### Changed
- Added explicit credential redaction to `jhste-diagnosing-bugs` for commands, logs, traces, captures, signed URLs, connection strings, cookies, session identifiers, and other surfaced diagnostic evidence.
- Expanded `jhste-domain-modeling` trigger metadata to recognize direct owning-glossary/`CONTEXT.md` edits and ADR edits about significant domain decisions.
- Extended the deletion-first maintenance policy with environment-as-source-of-truth guidance and a no-op test for instructions that do not materially change current-model behavior.
- Expanded static routing coverage from 90 to 100 scenarios, updated package validation and both READMEs for thirteen skills, re-reviewed Matt Pocock's current upstream, and released package version `0.14.0`.

## 0.13.0 - 2026-08-06

### Changed
- Ablated generic workflow correction, duplicated routing prose, fixed validation ladders, and context-window-based work splitting while preserving authority, ownership, evidence, and completion contracts.
- Reframed `jhste-subagent-orchestration` around direct work, one bounded owner, parallel owners, and dynamic verified waves; moved detailed packet and control-state behavior behind existing on-demand references.
- Changed `jhste-coding` and `jhste-implementation-finalizer` to select the strongest task-appropriate verification signal instead of following habitual test, type, lint, build, and smoke sequences.
- Split `jhste-pr-review` into broad candidate discovery followed by narrow evidence validation and publication, so conservative posting rules do not suppress initial defect search.
- Simplified `jhste-review-followup` by removing rigid phase ceremony and exhaustive reporting of actions that were not requested.
- Reduced `jhste-prototype`, `jhste-handoff`, `jhste-domain-modeling`, and `jhste-to-tickets` core instructions and moved specialized logic, UI, portable, durable, fallback-format, and wide-migration guidance into one-hop references.
- Removed context-window size as a reason to divide tickets or durable handoff phases; issue and document boundaries now follow coherent outcomes, ownership, real dependencies, independent evidence, and integration boundaries.
- Shortened diagnosis and specification workflows while preserving symptom-specific evidence, uncertainty calibration, synthesis-first behavior, and minimal user interruption.
- Added `MAINTENANCE.md` with a deletion-first, evidence-backed, progressive-disclosure policy for future model and harness generations.
- Updated package validation to require the new references and maintenance document, validate relative Markdown links in skill resources, and release version `0.13.0`.

## 0.12.0 - 2026-08-06

### Changed
- Reworked `jhste-subagent-orchestration` around harness-owned runtime settings and proportional coordination: the skill no longer assumes disposable workers, permits current-context worker reuse, allows bounded investigation-and-implementation assignments, avoids acceptance workers that merely duplicate completion or harness review, prefers shared context and artifact-first returns, and keeps peer communication factual and head-authorized.
- Updated the orchestration worker contract and control-state references for compact packets, reusable worker identities, artifact-backed evidence, factual peer exchange, non-duplicative acceptance, and assignment-defect recovery.
- Changed `jhste-grill` from one-question-at-a-time interviewing to dependency-aware decision rounds that batch the full currently answerable frontier while continuing to maintain settled glossary entries and qualifying ADRs without separate confirmation.
- Refined `jhste-prototype` to choose evidence by its intended judge, conditionally prefer a self-contained domain-language HTML experiment for non-developer logic review, prefer existing product surfaces for UI variants, and continue requiring a clean production reimplementation rather than direct promotion.
- Strengthened `jhste-diagnosing-bugs` with autonomous evidence gathering, symptom-specific signal quality, quantitative treatment of intermittent failures, direct runtime inspection when available, and explicit limits on root-cause certainty when evidence cannot distinguish alternatives.
- Expanded `jhste-domain-modeling` with bounded-context ownership, dependency-aware concept rounds, canonical terms and discouraged synonyms, exclusion of generic programming vocabulary, and compact variable-length fallback ADRs while preserving automatic local glossary and ADR updates.
- Made `jhste-to-spec` explicitly synthesis-first and non-interviewing: it now completes useful drafts with visible uncertainty and asks only when a requested decision-complete contract is impossible without a user-owned decision.
- Reformed `jhste-to-tickets` so one reviewable unit becomes one issue, a parent must justify itself with shared context across multiple execution issues, native relationship fallbacks happen automatically, and wide migrations that cannot stay independently green receive an explicit final integration issue.
- Split `jhste-handoff` behavior into a portable single-file default for context that must travel and a durable repository-maintained form only for shared evolving state; added minimal source inspection, sensitive-data redaction, authoritative references, suggested skills, and one exact next action.
- Rewrote both READMEs in simpler language, grouped the twelve skills by user goal, removed GPT-5.6-specific positioning, and documented autonomy, harness ownership, proportional delegation, and minimal honest validation.
- Re-reviewed and updated Matt Pocock attribution, including `jhste-handoff` and the latest prototype and grilling changes.

## 0.11.1 - 2026-08-06

### Removed
- Removed the worker capability-tier guidance from `jhste-subagent-orchestration`. Worker model and tier selection is harness configuration owned by the user, so the skill states no preference. The 0.11.0 coordination-sizing rules are unchanged.

## 0.11.0 - 2026-08-06

### Changed
- Removed the vendor-specific assistant name from the `jhste-subagent-orchestration` trigger description so the skill matches delegation requests on any harness, and added the head-and-worker split and parallel fan-out phrasings that previously failed to select it.
- Shortened the implicit-invocation exclusion list to ordinary linear work owned by another task skill, unresolved user decisions, and domain uses of the word orchestration, so the description no longer biases against legitimate selection.
- Sized coordination to the work: a settled single-owner change takes one implementation worker with a fixed check, and the investigation, implementation, and acceptance split became a ceiling for consequential work instead of a default sequence.
- Added harness-neutral worker-tier guidance that assigns the least capable worker type able to satisfy a stage, without naming models or fixing a routing table.
- Made the written head ledger conditional on dependent waves, multiple live leases, or returns that must survive a wave, instead of requiring it for every delegation.
- Inlined the assignment and report shapes into `SKILL.md` and demoted `references/worker-contract.md` and `references/control-state.md` to on-demand detail, removing two mandatory head reads before the first dispatch.
- Replaced the absolute worker re-delegation ban with a report-first grant, so nested fan-out stays visible to the head instead of being silently impossible or silently unbounded.
- Expanded static routing coverage from 88 to 90 scenarios with head-role and parallel-fan-out triggers.

## 0.10.0 - 2026-08-03

### Added
- Added `jhste-subagent-orchestration` for bounded investigation, implementation, and read-only acceptance workers under a decision-owning head.
- Added static routing contracts for explicit delegation, implicit structural benefit, ordinary-work exclusions, handoff boundaries, and external-write authority.

### Changed
- Reduced the reviewed orchestration package from 469 to 264 lines while preserving the four-file structure and critical head, worker, ownership, and verification invariants.
- Separated worker stage from task skill, read-only acceptance from corrective finalization, worker lifecycle from head verification and disposition, and logical mutation leases from harness-enforced permissions.
- Moved worker concurrency limits entirely to the harness boundary and excluded worker model and reasoning-effort routing from the skill.
- Added wave-level result dispositions, source-basis checks for stale verification, resumable clarification rules, live-activity transfer, and assignment-defect recovery after repeated independent failures.
- Updated both READMEs and package metadata from eleven to twelve skills and expanded static routing coverage from 78 to 88 scenarios across ten covered skills.
- Recorded the reviewed Codexclaw revision and the orchestration concepts adapted or deliberately omitted.

## 0.9.0 - 2026-07-28

### Added
- Added `jhste-prototype` for deliberately disposable, runnable experiments that answer one concrete design question before production implementation.
- Added static prototype routing contracts for state models, API surfaces, data shapes, UI structures, handoffs, non-triggers, and external-write policy.

### Changed
- Clarified prototype boundaries with `jhste-coding`, `jhste-diagnosing-bugs`, `jhste-grill`, `jhste-to-spec`, and `jhste-implementation-finalizer`.
- Linked every skill name in both READMEs directly to its `SKILL.md`, synchronized the descriptions, and updated installation text from ten to eleven skills.
- Bumped the package minor version for the new published capability and expanded static routing coverage from 52 to 78 scenarios across nine covered skills.
- Updated upstream attribution to the reviewed Matt Pocock revision and documented which prototype concepts were adapted or deliberately softened.

## 0.8.1 - 2026-07-27

### Changed
- Narrowed `jhste-implementation-finalizer` so an existing handoff, partial implementation, branch, diff, worktree, or worker result does not select finalization without an explicit independent audit, verification, or completion intent.
- Routed ordinary implementation continuation from a handoff's exact resume point to `jhste-coding`, with unresolved root-cause work remaining in `jhste-diagnosing-bugs`.
- Clarified that `jhste-handoff` authors and updates handoff documents rather than owning implementation merely because a handoff must be read.
- Expanded static routing coverage from 48 to 52 scenarios for handoff continuation, uncertain diagnosis, and independent finalization boundaries.
- Updated npm publishing so a package version bump merged to `main` runs release checks and publishes an unpublished version, while tag pushes remain supported without duplicate publication.

## 0.8.0 - 2026-07-26

### Added
- Added `jhste-to-spec` to synthesize established decisions and repository evidence into a draft-first engineering specification without inventing unresolved requirements.
- Added `jhste-diagnosing-bugs` for difficult bugs and performance regressions that need reproduction, falsifiable hypotheses, targeted instrumentation, or measurement before a fix is clear.
- Added `jhste-handoff` for compact executor-neutral implementation handoffs with optional outcome-based phase documents, parallel ownership, verification evidence, and an exact resume point.
- Added `jhste-implementation-finalizer` to independently audit and finish existing or partial implementations, synchronize an existing handoff, and complete already-authorized updates to the same pull request.
- Added static trigger, non-trigger, handoff, and external-write scenario contracts for the eight changed skills, covering 48 cases.
- Added `THIRD_PARTY_NOTICES.md` and included it in the npm package for upstream attribution and MIT license preservation.

### Changed
- Refined `jhste-coding` to frame caller contracts, owning modules, test seams, bounded preparatory refactors, difficult-bug diagnosis, and the boundary with independent implementation finalization.
- Refined `jhste-to-spec` to keep behavioral specifications separate from worker progress, ownership, and resume state.
- Refined `jhste-to-tickets` to inspect repository seams and validation paths, keep preparatory work bounded, route unresolved behavior before ticketing, follow established label policy, and avoid duplicating local handoff state in issues.
- Refined `jhste-grill` to resolve every consequential decision branch while continuously updating settled glossary entries and automatically writing qualifying ADRs.
- Refined `jhste-domain-modeling` to update the repository glossary as terms settle and automatically record accepted decisions that meet the ADR threshold.
- Expanded package metadata, validation, and both READMEs from six to ten independent skills.

## 0.7.0 - 2026-07-23

### Added
- Added `jhste-pr-review` for explicit, evidence-based pull request reviews that post only high-confidence actionable comments.
- Added `jhste-review-followup` to validate existing PR feedback, apply only justified fixes, and update the existing PR branch.

## 0.6.0 - 2026-07-13

### Added
- Added `jhste-grill` for focused, one-question-at-a-time decision interviews.
- Added `jhste-to-tickets` for GitHub-native parent issues, sub-issues, and dependency graphs.
- Added `jhste-domain-modeling` for domain terminology, concept boundaries, glossaries, and selective ADR capture.
- Added Codex UI metadata and explicit implicit-invocation policy for every bundled skill.

### Changed
- Reworked `jhste-coding` from a SOLID tutorial into a lean outcome, contract, autonomy, and validation discipline for GPT-5.6.
- Expanded the npm package, documentation, and validation from one skill to four independent skills.
- Replaced the recommendation to install Matt Pocock workflows separately with a curated JHSTE-owned workflow set.

### Removed
- Removed SOLID-first branding and exhaustive SOLID restatement from the coding skill.
- Kept TDD, code review, debugging-process, Wayfinder, and architecture-audit workflows outside the package.

## 0.5.2 - 2026-07-12

### Changed
- Updated installation examples to use the current `.agents/skills` locations for user-wide and repository-scoped skills.
- Clarified when `jhste-coding` should not trigger and required relevant non-destructive validation after code changes.

## 0.5.1 - 2026-07-10

### Changed
- Refined final-response guidance to report validation and material caveats without generic brevity instructions.

## 0.5.0 - 2026-07-02

### Changed
- Reworked the package into a single personal `jhste-coding` skill.
- Removed bundled Matt Pocock workflow skills; users can install `mattpocock/skills` separately.
- Simplified docs, package files, and validation around the one-skill structure.
