# Overlay: Claude (and Claude Duet)

Status: **Beta**. Checked against: Claude Help Center (scheduled tasks, Plugins, Duet) and Claude Duet changelog, 15 Dec 2026. Archetype: **B** for Claude in chat (Projects, Scheduled). Archetype: **C** for Claude Duet, which runs on its own cloud computer: read `archetypes/C-always-on.md` with this overlay. Claude Duet itself: **Beta** (out of research preview; available in Australia and 152 other countries; not EEA/UK/CH).

## Menu names (Lite)

| Step | Where |
|---|---|
| Project | Project `My Harness` |
| Memory | Settings > Memory; Search and reference chats on paid plans |
| Skills | **Plugins** > Skills (upload ZIP per skill folder); needs cloud code execution |
| Connectors | `+` > Connectors or Plugins |
| Routines | **Scheduled** in the left sidebar (paid plans) |
| Safe mode / storm | Pause every Scheduled item; connectors read-only |
| Duet | Archetype C. iOS, Android, Mac or web at claude.ai/messages; inherits Claude memory, skills and connectors; keep weekly review |

## Claude Duet notes

- Available on Pro, Max, Ultra and Team (Team from 17 Dec 2026). Runs on its own cloud computer. Morning brief and check-ins are built in.
- Designed to ask before important actions (send, pay), but Anthropic says it will not always ask first when it runs a task you have scheduled. Week one: keep routines read-and-report; leave standing "always allow" rules off until you trust them.
- Purchases via Link or Shop Pay (US only for now on Pro/Max/Ultra) still ask before each buy.

## Full lane notes

- Project instructions: paste the copy block from `archetypes/overlays/chatgpt.md`, changing `files named skill-*.md` to `my skills`.
- F5: create the Full routines from `archetypes/overlays/grok-bot.md` on the **Scheduled** page (morning brief, optional interest brief, evening check-in, Sunday inbox tidy, weekly review). Set the time zone; start write tasks asking for approval until they trust them.
- Free plans: no scheduled tasks; give the prompts and suggest phone alarms. If a connector is "Always ask", a scheduled run may wait or skip that tool; for read-and-report tasks only, they may allow it for scheduled runs.

## Known gaps

- Free plans have no scheduled tasks: give prompts and phone alarms.
- Hands-free Doc writes in scheduled tasks are not fully tested.
- Menu rename Customize to Plugins (Oct-Nov 2026); ask if a label moved.
- Duet Ready status waits on an AU volunteer test (see `STANDARD.md`). Kit status stays Beta until then.
