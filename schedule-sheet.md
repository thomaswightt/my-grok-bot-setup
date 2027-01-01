# What starts each Bot

Something happening beats a time of day. A Bot that starts when a row lands doesn't leave the job sitting there until morning. Use a time only when there's nothing to react to, like a Monday report.

Keep it to the runs you need. Every run uses some of your usage.

| Bot | The job | What starts it | What it writes back |
|---|---|---|---|
| [your job] worker | rows on the Job board | a new row with its name on it | the hand back note on the row |
| [your job] worker | the daily sweep | once a day at [your time] | anything that got missed |
| [your job] worker | [a job with no event, like a weekly report] | [your day and time] | [a link on the row] |

## 1. Start on a new row

Once the first run by hand looks right, send the Bot this:

```txt
Watch my Job board in Notion. When a row with Owner set to you lands on Status To do, new or changed, run your brief on that row straight away. Ignore every other row. If the board can't be read, tell me instead of using old data.
```

Grok Bot checks an app like Notion every 10 minutes unless you ask for a different gap, so it can take a few minutes to start. Open the routine and check When to run says what you meant.

Want it faster? Ask the Bot for a webhook trigger (a private web address that starts it straight away) and have a Notion automation call it, if your Notion plan can. It comes with a key. Treat that like a password: it goes in the automation, never in a chat or a row.

## 2. Add one daily sweep

The Bot only sees rows that land after you set it up, and now and then one gets missed. Ask for this as a separate routine:

```txt
Every day at [your time], check the Job board for rows that are yours and still To do. Do them, oldest first. If there's nothing, don't message me.
```

The time zone comes from Settings.

## 3. Test it

Add one safe row yourself and watch it get picked up. Then check the result.
