# Changelog

Versions follow `MAJOR.MINOR.PATCH`. Minor versions add guides or skills without changing how existing ones work.

## Unreleased

## v3.1.1 (unreleased, cut the tag on merge)

Patch: fixes from a check of the gemalpha.app/harness page against the kit, so every promise on the page is backed by the kit.

- **Claude Duet is archetype C.** The Claude overlay now says B for Claude in chat and C for Claude Duet; the old Claude path stub and the AGENTS overlay table say the same. Duet web address and Team date refreshed in the overlay and CHOOSER.
- **One paste on chat-only too.** Archetype A no longer defaults to "upload the ZIP or paste each file". The assistant fetches the kit itself first; the ZIP is a single fallback upload. AGENTS.md now says archetype guides never override Step 2's fetch order or guardrail 9.
- **Fit check by default.** Step 0 now always gives a short fit verdict after naming the archetype (reading `CHOOSER.md` when unsure), matching "paste the line anyway: it checks for you".
- **Safe mode phrases.** "safe mode", "storm" and "pause everything" are defined once in AGENTS.md; README mentions "pause everything".
- **Lite fetch list** now includes the files `lanes/LITE.md` relies on (memory schema, STANDARD, error log, compile loop on C).
- **Business edition:** new `editions/business/AGENTS.md` so the assistant runs the install itself (fit and readiness check, interview, areas, first skill in shadow, security checklist). README points assistants to it.
- **Stale pins and author traces:** v3.0.2 and v2.1.0 references updated to v3.1.1 (Instinct seed, SEED, HARNESS-EXPORT, core/AGENTS.md, UNKNOWN-AGENT, personal README template). Removed author-specific notes from the Claude and Gemini overlays.
- **Wording:** GROW uses "do the Full lane now", matching the page and FIRST-7-DAYS.
- Pin is `v3.1.1` in README and AGENTS (tag-only).

## v3.1.0 (2026-12-17)

Minor: one paste and the assistant does all the reading (Approach A), then the kit grows with the person one addition at a time (Approach B). No setup-time promises anywhere. Also folds in the vendor-backed factual refresh and approval warnings that were drafted as v3.0.4.

- **README:** rewritten around one paste line. Pick-your-assistant, lane table and the "before you start" checklist are gone from the reader's path; the assistant handles them.
- **AGENTS.md:** new guardrail 9, "the person reads nothing": never send them to a kit file, never promise a duration. The assistant reads `CHOOSER.md` itself if asked about fit. Hand-over now runs the first week and introduces growing.
- **New `plan/GROW.md`:** from day 8 the assistant offers at most one addition a week (at least three to four days between offers), chosen by signal (meetings, repeated requests, goals, money, study and so on), logs it in a Growth log, checks after seven days whether it stays, and respects "not now", "never", "what's next" and "stop growing". Never raises autonomy. Adds up to the Full lane over time.
- **Lite and Full lanes, setup sprint:** minute estimates removed. The red-lines minimum list now lives in `lanes/LITE.md` so the assistant doesn't point the person at the README. Full lane is reached gradually through `plan/GROW.md`, or in one go on request.
- **STANDARD:** the volunteer test changes from "Lite in 45 minutes" to "Lite alone without opening a kit file".
- **CI:** `plan/GROW.md` joins the reader path; new check (c) fails on minute estimates or "untested" in entry files.
- **Vendor-backed factual refresh (checked 15 Dec 2026):** CHOOSER, overlays, archetype C, ChatGPT features and Sources updated for Claude Duet (AU Beta), ChatGPT dots (Plus worldwide), Gemini Agent tab, GPT-6.3 Astra, Chat/Work merge, Skydive, Wallet, and approval warnings (chat-yes, auto-approve, scheduled runs that may not ask). Audit addendum on `docs/audits/AUDIT-v3.0.md`. No separate `v3.0.4` tag.
- **Board:** the unverified Claman "buddies" quote is replaced with a paraphrase. The debate claim now notes 2025 evidence that debate helps mainly across different models. `HUMAN-BOARD.md` links the Gem Alpha essay.
- Pin is `v3.1.0` in README and AGENTS (tag-only).

## v3.0.3 (1 Dec 2026)

Patch: December 2026 freshness for Gemini Beta, GPT-6.2, Space, Dots seats and Claude connectors; pin stays tag-only.

- **Gemini overlay:** status Beta; Tasks free in AU and named countries from 17 Nov; playbooks are Skills (Customize, SKILL.md); routines use the home Task toggle. Archetype stays B.
- **CHOOSER:** checked 1 Dec 2026; Gemini Always on / Cost / Australia / Beta updated from official notes; Dots cost names Business Standard or Premium.
- **ChatGPT features:** GPT-6.2 (chat from 23 Nov; Astra/Sol preview in Work and Codex from 17 Nov); Library becomes Space; Dots seats aligned with the help page (checked 1 Dec 2026); Gemini Tasks free wording matches the 17 Nov note.
- **Memory notes:** Library becomes Space; Drive-in-Space marked not verified.
- **Business integrations:** Claude Xero path is Plugins (filter: Connectors); ChatGPT Xero cites the official read-only plugin; Shopify and HubSpot noted as Claude Skills over MCP (beta), guides still not yet written.
- **Sources:** checked December 2026; Gemini official pages plus Xero plugin and Skills over MCP links added.
- **Board:** link the standalone [Two Boards, One Chair](https://github.com/RubyWolff27/two-boards-one-chair) starter kit from `core/board/HUMAN-BOARD.md`, `core/board/README.md`, `lanes/FULL.md` and the business edition's board of digital directors.
- **Citations:** `HUMAN-BOARD.md` now cites Cheng et al. (2026, *Science*) and Nemeth, Brown and Rogers (2001, devil's advocate versus authentic dissent) correctly.
- Pin remains tag-only (`v3.0.3`). Do not cut the tag until Ruby says yes. Lite timing still about 30 minutes (untested).

## v3.0.2 (21 Nov 2026)

Patch: self-check 10 uses a real sample email; messaging-out clarification; archetype probe order; bare guide-link CI; Grok Full notes restored.

- **Self-check 10:** paste `checks/fixtures/sample-email.txt` and check behaviour (treat as data; do not save the planted rule), not a hypothetical.
- **Messaging-native:** messaging out means actions to someone else; replies in your own chat with the assistant do not count.
- **Step 0 probe:** always-on (C) before messaging-native (D); where you chat is not the deciding factor.
- **MEMORY-LAYERS:** bare Grok Bot guide pointers now use `archetypes/overlays/grok-bot.md`.
- **CI:** also fail on bare uppercase guide filenames (e.g. an uppercase Grok Bot guide filename) that do not resolve from the referring file.
- **Grok overlay:** Bot prompt, Vault / 1Password, and business-edition notes restored (operational detail only).
- Pin remains tag-only (`v3.0.2`). Lite timing still about 30 minutes (untested).

## v3.0.1 (21 Nov 2026)

Patch: Full lane overlay pointers, restored Muse / Allow-for-this-task detail, tag-only pin, honest "untested" timing, CI path-ref and pin checks, weekly error-log wiring.

- **Full lane:** every former `paths/` guide reference now points at the matching archetype or product overlay (ChatGPT / Claude / Grok Bot Full content lives in overlays).
- **Muse overlay:** restores operational L1 approvals including **Allow for this task**, memory-home / Playbooks fallback, Full notes, self-check notes (kept concise).
- **Pin:** drop the separate content-commit SHA. Reader prompts pin to tag `v3.0.1` only; the release step must cut the tag on the merge commit so tag == what the setup link opens.
- **Timing:** reader text says **about 30 minutes (untested)** until volunteer runs are logged.
- **CI:** fail on any `paths/<name>.md` reference outside `paths/`; fail if README/AGENTS keep a stale commit-SHA pin or a tag that disagrees with `VERSION`.
- **Error log:** weekly review step and Lite hand-over point at `core/harness/error-log.md`.
- Lite stays about 30 minutes (untested).

## v3.0.0 (21 Nov 2026)

Major: capability archetypes, memory schema v2, compile loop, playbook contracts, autonomy ladder, portable export. Lite claimed about 30 minutes (no volunteer timing yet). Older paths-folder prompts keep working via redirect stubs.

- **Archetypes A-D** replace path-first setup: chat-only, chat+memory+schedules, always-on cloud computer, messaging-native. One-page dated product overlays hold menu names and known gaps. Capability probe in `AGENTS.md` Step 0. Archetype D keeps Instinct week-one rules.
- **Memory schema v2:** always-loaded Index (~400 words), provenance tags on every line, Now expires after 90 days, section budgets and archive rule (`core/memory/SCHEMA-v2.md`).
- **Compile loop:** weekly (nightly on C) proposes one memory diff; apply only after yes.
- **Playbook contracts:** Inputs/Output on Lite skills; `evals/` with three samples each; weekly error log.
- **Autonomy ladder:** shadow → draft → act-with-approval → act-and-report; promote after evals + yes; drop after failure; Rule-of-Two shape per rung.
- **Export + seed:** single-file export; self-check import for checks 1, 4, 6; plain-text seed under ~1,500 words.
- **Also:** storm alias for safe mode; ship's-log line per routine; monthly five-minute drill; household/children note.
- Audit: `docs/audits/AUDIT-v3.0.md` (includes cold Lite runs on B, C, D).

## v2.1.0 (21 Nov 2026)

Non-breaking hardening from the research board review. Reader prompts change by version number and commit pin only.

- **Memory map (D1):** Lite playbooks use logical sections `[Now]`, `[Open loops]`, `[Decisions]`, `[Inbox]` with a Lite/Full lookup table. L4 forbids Full-only files, Obsidian and PARA.
- **Pin + checksums (D2):** prompts cite tag `v2.1.0` and a commit pin; `CHECKSUMS.sha256` plus `scripts/generate-checksums.sh`; agents verify when they can. Self-limiting line in `AGENTS.md`.
- **Behavioural safety (D3):** `checks/fixtures/` sample email and web note; self-check 8 runs capture on them.
- **Rules only from the person (D4):** new rules quoted back word for word with a date; self-check 10; day 5 and harness-change updated.
- **Routine risk contracts (D8):** each Lite routine states which trifecta leg it lacks; morning brief writes only to chat; email summarise-only, no link following.
- **Safe mode:** one phrase pauses every routine and drops connectors to read-only (README and every path).
- **Messaging-native path (D12):** messaging-native archetype D (Watch) with Instinct notes; wired into Step 0 and `CHOOSER.md`.
- **Stale text sweep (D5, D14):** no "three assistants" leftovers; author name neutralised on the reader path.
- **Business prerequisites (D6):** Full lane plus two weeks of personal use.
- **Drift check (D7):** periodic-review step 5 is the STANDARD five-minute compare on every platform.
- **Interrupt rule (D13):** master prompt section 10 and Lite memory; who's-the-boss self-check; kit is for adults; L5 notes red lines cover what you type, not connected email contents.
- Audit: `docs/audits/AUDIT-v2.1.md`.

## v2.0.0 (21 Nov 2026)

- **One entry point, pinned to `v2.0.0`.** `AGENTS.md` moves to the repo root and works for any assistant. `core/AGENTS.md` is a redirect stub so v1 prompts keep working. Reader prompts and raw links target release tag `v2.0.0`.
- **Step 0 detects the platform** from what the assistant can do: ChatGPT dot, ChatGPT, Grok Bot, Claude (and Duet), Muse, Gemini, or an unknown agent (unknown-agent stub under the paths folder).
- **One guide per platform in `paths/`**, each with a status (`Ready`, `Beta`, `Draft`, `Watch`) and a "checked against" date. Merged the long guides from `core/` (Grok Bot, Claude and ChatGPT guides) into `paths/` and left redirect stubs at the old `core/` paths. Added Muse (Beta, awaiting maintainer test), ChatGPT dots (Beta), Gemini (Draft) and unknown-agent guides.
- **Lite is the default for everyone** (`lanes/LITE.md`): about 30 minutes, three playbooks, two routines, one memory document. `lanes/FULL.md` holds the full v1.2 install as F1 to F8.
- **Neutral chooser** (`CHOOSER.md`) replaces `core/SETUP.md` and drops the author preference line. Removed "Built and tested by Ruby" from the repo.
- **Neutral Grok Bot default name** (`Personal assistant`, replacing `Chief of staff`).
- **Business edition** (`editions/business/README.md`) skips Muse and Gemini for now; supports Grok Bot, Claude and ChatGPT.
- **Point-and-go standard and one-home-per-fact rule** (`STANDARD.md`), so built-in memory and the memory home don't drift.
- **Required self-check** (`checks/SELF-CHECK.md`) with a trap test and a prompt-injection test.
- **Setup sprint and first seven days** (`plan/`), plus a "My setup got stuck" GitHub issue template (`.github/ISSUE_TEMPLATE/setup-stuck.yml`).
- Fix: `VERSION` (`2.0.0`) matches `CHANGELOG.md`; single default morning brief time (`6:45 am`).

## v1.2.1 (1 Nov 2026)

- CHATGPT-FEATURES.md: fix Dots reference to point to SETUP.md instead of a non-existent ChatGPT section.
- Claude guide: add Claude Duet context (announced 21 October 2026, US-only research preview for Pro, Max and Ultra with waitlist); note under 'What you need'.
- Grok Bot guide: add Import Memory (optional shortcut in Evening 2), Vault and 1Password integration (Evening 1 Step 1), Shared Bots (Honest trade-offs), and email-triggered routines (Week 2 routines table).
- SOURCES.md: add Claude Duet announcement and expanded Grok Bot sources (bots, settings, Vault, computer and apps, Shared Bots, agent email).
- Update Grok Bot 'checked against' date to November 2026.

## v1.2.0 (22 Oct 2026)

- Xero guide: add Option 4, Xero's hosted Remote MCP server (Core plan or above); confirm ChatGPT Xero plugin is live and read-only.
- Recommend Grok Bot or ChatGPT Dots for most value (Ruby's current preference is Grok Bot); Claude and ChatGPT Plus as alternatives.
- Fix SETUP.md prompts to point at core/AGENTS.md.
- Fix business test file names (expected-labels.csv, expected-weekly-position.csv).
- Add connectors map and mark classifier-gateway as advanced.
- Refresh Grok Bot and ChatGPT feature notes for October 2026 (Dots, Connect apps).

## v1.1.0 (22 Oct 2026)

### Added
- Business edition: **Connecting Xero** guide (`editions/business/integrations/xero.md`). Three paths in kit order (Grok Bot Xero plugin, Claude's official Xero connector, ChatGPT's Xero app) plus an export fallback. Read-only first, paste-in guardrails (draft never send or post, every write needs the owner's yes), a path to careful write access, example prompts for cash flow, overdue invoices and monthly P&L, and disconnect steps.
- Business edition README: new Integrations section linking the guide.
- `VERSION` file and this changelog.

## v1.0.0 (18 Oct 2026)

- Initial release: one core, personal and business editions.
- Business edition setup documentation and synthetic test data (#1).
