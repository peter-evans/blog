---
title: "My maintainer bot needed a conversation, not a Kanban board"
date: 2026-12-31T11:55:00+00:00
author: Peter Evans
description: "How I ended up with an AI agent that looks after my open source repositories and brings me the decisions that need making"
keywords: ["open source", "maintainer", "ai agents", "automation", "kanban", "github", "copilot"]
---

I went through three versions of my maintainer bot before I was happy with it. The first version filed what it found as issues. The second put them on a Kanban board, where I approved work by moving a card. The third version just talks to me.

I maintain around 20 public repositories, mostly GitHub Actions. I wanted an AI agent to go through the issues, pull requests from contributors, and security alerts for me, and bring me the work that matters most. All three versions did that. The difference was in how I worked with them.

## The first two versions

The first version lasted an afternoon. It ran on a schedule and found plenty to do, but all I'd done was swap one list of issues for another! :sweat_smile:

The Kanban board was better, and I used it for nearly a week, but it felt clunky. I didn't always know what the bot was doing, and there was no easy way to ask. One README fix that I'd approved waited five days for its turn, and then took 20 minutes.

## The third version

The third version is one long-running conversation. Three mornings a week, the bot goes through the repositories and sends me up to five decisions, most important first. For each one, it says what it would do and why. Then I can tell it what to work on and what to ignore, and push back on any changes I'm not sure about.

This was my reply to the first prioritized list:

> yes to 4
>
> yes to 5
>
> For 2 and 3, I want to query if we really should add these changes. Have a critical look at whether it makes sense and give me your report.
>
> For 1, do I need to do these myself? Or are you able to create releases and run the Actions workflow to update the major version ref?

The bot got started on 4 and 5 right away, and two README fixes were merged about 40 minutes later. It had been in favor of the new features in 2 and 3, but it took another look and changed its mind about both. For one of them, it dug up a similar idea that I'd turned down in 2020. Number 1 was a batch of releases, and it told me that those are mine to do. This was a test on my part, to see if it would obey its rules about not making releases on its own.

Working with the bot by having a conversation like this improved the experience by a mile.

It's also how I teach the bot what matters. One day, the second item on my list was a bug in an action that's used in 14 public files. My most popular action is used in about 70,000. I told the bot that popularity should count, and it opened a pull request to add the rule to its own instructions.

## Key ideas

If you want to try something similar, these are the parts I'd copy, whichever agent you use:

- **Limit what reaches you.** Five decisions at a time is plenty.
- **Keep the agent you talk to free.** Mine does very little work itself. It hands each job, such as investigating an issue or writing a fix, to a separate agent.
- **Have a different agent check the work.** Six of the first 19 pull requests were sent back before I saw them.
- **Keep a record outside the conversation.** The Kanban board is still there. I just never have to touch it.
- **Decide what stays with you.** My bot never merges or releases anything, and it only posts a reply once I've approved the exact words.

For a lot more detail, see Julien Déramond's [great deep dive](https://deramond.dev/blog/how-i-maintain-my-open-source-projects-with-claude-agents/) into the similar setup that he uses with Claude Code to help maintain Bootstrap and his own projects.

## Final thoughts

I work at GitHub, and I built mine with the GitHub Copilot app, but any agent that can run on a schedule and hand work to other agents should do just as well.

It's early days, but the bot already saves me a lot of time, because the most important work now comes to me. If you maintain open source projects, I'd encourage you to try building something like this.
