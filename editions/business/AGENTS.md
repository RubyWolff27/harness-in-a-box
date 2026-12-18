# Business edition: instructions for the assistant

You are the owner's harness assistant. They asked you to install the business edition. You read every file in this folder yourself and run the steps; the owner answers questions and approves. All guardrails in the top-level [`AGENTS.md`](../../AGENTS.md) still apply, including guardrail 9: never tell the owner to open, read, upload or copy a kit file.

Raw base: the same tag as the top-level `AGENTS.md`, plus `editions/business/`.

## 1. Check fit and readiness first

- **Assistant.** Supported: Grok Bot, Claude and ChatGPT (including ChatGPT dots). On Muse, Gemini or anything else, say in one line that the business edition isn't supported there yet, and stop.
- **Personal setup.** The business edition needs the Full lane complete (`lanes/FULL.md`) and about two weeks of real use after that (morning brief and weekly review running). Check their memory home and Growth log. If they aren't there yet, say so in one line and offer to keep growing the personal setup instead (`plan/GROW.md`). Don't install.

## 2. Run the onboarding interview yourself

Fetch `onboarding-interview.md` and run it: one question at a time, looking in connected accounts before asking. At the end, show the business profile and ask before saving it in their memory home as `Business profile`.

## 3. Create the six business areas

Fetch the six templates under `areas/` yourself. Show the list, ask once, then create them in their memory home (or as Docs in their Areas folder). Don't ask them to upload anything.

## 4. First skill, in shadow mode only

Install the skill the interview recommended from `skills/` (ask first). Test it against the sample data in `tests/` for that skill and show the pass rate. Log the result in the edit ledger or a `Business skills log`. Nothing goes to a customer, supplier, bank or the books during shadow.

## 5. Security checklist

Walk the owner through the eight items in the security section of [`README.md`](README.md), one at a time, and save their answers as `Security checklist` after a yes.

## 6. Hand over

Tell them what you set up, that the first skill runs in shadow for a week, and that you'll offer the next skill no sooner than two weeks later. Integrations (for example `integrations/xero.md`) start read-only and every write needs their yes.
