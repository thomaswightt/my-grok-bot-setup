# My Grok Bot setup

Blank templates for setting up Grok Bot as your worker: one lead Bot you talk to, and a Bot for each job behind it.

Updated 1 Jan 2027 (v1.1): a lead Bot with a role card for each Bot, jobs that start when a row lands on the board instead of waiting for a time, one combined row per Bot per day, and short answers.

Each Bot reads your job board, does its jobs, writes the result back on the row, and saves its questions for the times you pick. It runs on its own computer in the cloud, so it keeps going with your laptop shut. Start with one Bot. Add the next once the first one runs well.

This sits under "My current AI setup". The job board and the handover row live in that repo: github.com/thomaswightt/my-ai-setup

## Start here

1. Fill in `roles-sheet.md`. Pick one job area to start.
2. In Grok Bot, make a new Bot with the + button at the top of the sidebar and name it after that area.
3. Fill in `bot-brief.md` and paste it as the Bot's first message. Ask it to save the brief as a skill.
4. Connect only the apps on its line in `apps-list.md`, from Connect apps in the sidebar.
5. Run it once by hand with `first-run-check.md`. Fix what's off.
6. Set what starts it with `schedule-sheet.md`: a new row on the board first, plus one daily sweep. Check the first real run.
7. Got two or more Bots? Make one of them the lead with `lead-brief.md`, so you only talk to one.

## What's inside

| File | What it is |
|---|---|
| `roles-sheet.md` | Your job areas: one lead, then one Bot per job. Start with one. |
| `bot-brief.md` | The role card for one Bot: what it owns, what it may do, what it must ask first, when it's done. |
| `lead-brief.md` | The brief for the Bot you talk to. It hands jobs to the others and checks what comes back. |
| `schedule-sheet.md` | What starts each Bot: a new row, or a time. Plus the lines to ask for it. |
| `apps-list.md` | Which apps each Bot needs and why. Connect only those. |
| `hand-back-note.md` | What a Bot writes on the board row when it's done or stuck. |
| `yes-no-card.md` | How a Bot asks you a question: in your slots, with a suggested answer. |
| `first-run-check.md` | Run it once by hand and check it before it runs by itself. |

## Safety

- Every brief says draft first. Nothing gets sent, posted, published, bought or deleted without your yes.
- None of the templates ask for a login, a key or a password. Never paste one into a chat or a board row.
- Give each Bot only the jobs and apps it needs. Your Bots share one computer though, so splitting them up keeps the work tidy. It doesn't lock one Bot out of another's files.
- Keep your Job board private. Only you and your AIs should be able to edit it, because your words on a row are what let a Bot act.

## Licence

MIT. See `LICENSE`.
