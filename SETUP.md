# Setup, for the agent installing this

This repo hands a cast of subagents to your user: seven roles, played by 22 characters, each with a voice and a portrait, plus the four skills the roles work with. Your job is to install them, introduce them, and fit them to how this user works.

## How to go about it

- Research first, then ask. Read the user's repos, `CLAUDE.md`, installed skills and docs before you ask anything; ask only what you can't find, one question at a time.
- Write down only what you verified: a path you opened, a command you ran, a source you read. Nothing from memory.
- Never edit the files of this repo: the user updates by pulling, and an edit would conflict. What you learn about the user goes into notes the roles read before they start:
  - `~/.claude/agent-cast/local/<role>.md` for what holds in every project (the law folder, where write-ups go). The folder is ignored by git.
  - `<project>/.claude/agent-cast/<role>.md` for what belongs to one repo (design rules, how the app starts, the review checklist).
- Keep those notes short: sources, paths, commands, skills. No voices, and no rules the role already has.

## Install

1. Look at `~/.claude/agents/` and `~/.claude/skills/` first. An agent or skill of the user's with the same name (`designer.md`, `reviewer.md`, a `ui` skill, …) is a clash: say so and ask which one they want, before you link anything.
2. Clone and link:
   ```
   git clone https://github.com/dellMarco/agent-cast ~/.claude/agent-cast
   mkdir -p ~/.claude/agents ~/.claude/skills
   ln -s ~/.claude/agent-cast/agents/*.md ~/.claude/agents/
   ln -s ~/.claude/agent-cast/skills/* ~/.claude/skills/
   ```
   Where links don't work, copy the files and tell the user that an update then means copying again.
3. Add the line `@~/.claude/agent-cast/cast.md` to `~/.claude/CLAUDE.md`. It holds the rules for the cast: who takes which name, and how far a voice goes.
4. In a new session, check that the seven roles and the four skills are listed and the Cast rules are in your context.
5. Tell the user how updates work: `git -C ~/.claude/agent-cast pull`, and the two `ln -s` lines once more when a role or skill was added.

## Introduce the cast

Tell the user who they now have: the seven roles, what each is for, and the characters who play them. The roster in `README.md` has all of it, with the faces; open it for them or point them to it.

**The pictures.** Every character has a portrait in `avatars/`, one painted WebP named after it (the older cartoon SVGs are in `avatars/drawn/`). They belong to the cast as much as the voices do, but Claude Code shows them nowhere by itself, so they stay invisible unless the user wants them somewhere. Tell the user they exist and show a few. Then ask if they would like to see them while they work, and think it through with them, starting from what they already use: a status line, a dashboard, desktop or chat notifications, a team page, their own docs. Each child's call description starts with its character's name, which is what a display can match a picture on. If nothing fits, or they don't care for it, the pictures stay in the folder and that is fine.

## What each role needs from this user

The roles are written to work anywhere, so each one leaves open what only this user's setup can answer. Find the answers and put them in that role's notes. Where a role expects something the user doesn't have, tell them, and suggest how it could fit into the way they already work.

**lawyer** (the most work)
- Ask which jurisdiction the user needs. The role is written for German and EU law.
- Find the official publisher of that jurisdiction's laws (Germany: gesetze-im-internet.de; EU: EUR-Lex) and confirm it offers the texts for download.
- With the user, pick the laws that matter for their projects. Download them into one local folder, one file per law, and keep a manifest with each text's version date (the "Stand"). Name that folder, and how to fetch a missing text, in the notes.
- Find a source for court decisions you can open and cite, and name it too.
- For another jurisdiction, write three things into the notes from its own official sources: the rule against advising third parties (the German one is § 2 RDG), the topics the role covers, and the "Hand it to a human" list with the local professions.

**designer**
- Find where each of the user's projects keeps its design rules (tokens, a design system, a style guide) and name those places in that project's notes. No design rules anywhere: ask the user what the look should follow.
- Check that Playwright runs on this machine (the role takes its screenshots with it) and note any flags it needs here.

**reviewer**
- It reviews against the repo's standards, so it needs to know them. Collect them per project: the standards docs, the lint config, and the kinds of mistakes that past fixes and review comments show. Write a short checklist of what to look for beyond the obvious.

**builder**
- Find out how the user hands out work (a tracker, issues, plain briefs) and how a builder reads one. Write down the command. No tracker is fine: a plain brief does the job.
- Find the version control rules: who commits, what a builder may stage. The role says "no commits"; if the user wants otherwise, the notes say so.

**tester**
- Find how each app is started and reached (command, port, login) and where its acceptance criteria live.

**researcher**
- Ask where write-ups should be saved, and check which search and fetch tools this session has.

**architect**
- Find where designs, decisions and the network layout are documented, and where a new design document goes.

## Skills

The roles bring their own: `architecture-diagram` (architect), `ui` and `sketch` (designer), `ui` (tester, with Claude Code's built-in `run`), `grounded-citations` (lawyer and researcher). They are installed with the roles and need nothing from you.

The user may have skills of their own that suit a role. List them and propose which role could use which, then name them in that role's notes ("use the skill X for Y").

## When you are done

Tell the user what you set up, what you could not verify, and what still needs their decision.
