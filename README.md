# My Grok Bot setup

Blank templates for setting up Grok Bot as your worker: one Bot per job area, each with a brief, a schedule and only the apps it needs.

Each Bot reads your job board, does its jobs, writes the result back on the row, and saves its questions for the times you pick. Start with one Bot. Add the next once the first one runs well.

This sits under "My current AI setup". The job board and the handover row live in that repo: github.com/thomaswightt/my-ai-setup

## Start here

1. Fill in `roles-sheet.md`. Pick one job area to start.
2. In Grok Bot, make a new Bot with the + button at the top of the sidebar and name it after that area.
3. Fill in `bot-brief.md` and paste it as the Bot's first message. Ask it to save the brief as a skill.
4. Connect only the apps on its line in `apps-list.md`, from Connect apps in the sidebar.
5. Run it once by hand with `first-run-check.md`. Fix what's off.
6. Ask for the schedule with the line in `schedule-sheet.md`. Use Test, then check the first real run.

## What's inside

| File | What it is |
|---|---|
| `roles-sheet.md` | Your job areas, one Bot each. Start with one. |
| `bot-brief.md` | The brief for one Bot: what it owns, what it reads, what it does each run, what it never does. |
| `schedule-sheet.md` | When each Bot runs and what it writes back, plus the line to ask for a schedule. |
| `apps-list.md` | Which apps each Bot needs and why. Connect only those. |
| `hand-back-note.md` | What a Bot writes on the board row when it's done or stuck. |
| `yes-no-card.md` | How a Bot asks you a question: in your slots, with a suggested answer. |
| `first-run-check.md` | Run it once by hand and check it before the schedule goes on. |

## Safety

- Every brief says draft first. Nothing gets sent, posted, published, bought or deleted without your yes.
- None of the templates ask for a login, a key or a password. Never paste one into a chat or a board row.
- Give each Bot only the apps its job needs.
- Keep your Job board private. Only you and your Bots should be able to edit it, because your words on a row are what let a Bot act.

## Licence

MIT. See `LICENSE`.
