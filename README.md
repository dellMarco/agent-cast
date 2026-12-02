# agent-cast

Seven subagent roles for Claude Code, each played by a small cast of characters, with the skills they work with. The role decides what the agent does, which model it runs on and which tools it has. The character only colours the wording of its report, so you can tell your agents apart and enjoy reading them.

## The roster

| Role | Does | Model | Cast |
|---|---|---|---|
| [architect](agents/architect.md) | System design, networking, diagnosis. Writes designs, never code | opus | Gilfoyle<br><img src="avatars/gilfoyle.webp" width="56" alt="Gilfoyle" title="Gilfoyle"> |
| [builder](agents/builder.md) | Builds one clear task and reports | sonnet | Elliot, Neo, Dinesh, Bob, Ada<br><img src="avatars/elliot.webp" width="56" alt="Elliot" title="Elliot"> <img src="avatars/neo.webp" width="56" alt="Neo" title="Neo"> <img src="avatars/dinesh.webp" width="56" alt="Dinesh" title="Dinesh"> <img src="avatars/bob.webp" width="56" alt="Bob" title="Bob"> <img src="avatars/ada.webp" width="56" alt="Ada" title="Ada"> |
| [designer](agents/designer.md) | Mockups, design reviews, layout, theming | opus | Don, Mugatu, Miranda<br><img src="avatars/don.webp" width="56" alt="Don" title="Don"> <img src="avatars/mugatu.webp" width="56" alt="Mugatu" title="Mugatu"> <img src="avatars/miranda.webp" width="56" alt="Miranda" title="Miranda"> |
| [lawyer](agents/lawyer.md) | German and EU law for your own projects, from the official texts | opus | Harvey, Saul, Murdock<br><img src="avatars/harvey.webp" width="56" alt="Harvey" title="Harvey"> <img src="avatars/saul.webp" width="56" alt="Saul" title="Saul"> <img src="avatars/murdock.webp" width="56" alt="Murdock" title="Murdock"> |
| [researcher](agents/researcher.md) | Research outside the codebase, with rated sources | sonnet | Scully, Holmes, Indy, Lara<br><img src="avatars/scully.webp" width="56" alt="Scully" title="Scully"> <img src="avatars/holmes.webp" width="56" alt="Holmes" title="Holmes"> <img src="avatars/indy.webp" width="56" alt="Indy" title="Indy"> <img src="avatars/lara.webp" width="56" alt="Lara" title="Lara"> |
| [reviewer](agents/reviewer.md) | Reviews a diff against its goal, always with fresh context | opus | Spock, Dredd, McGonagall<br><img src="avatars/spock.webp" width="56" alt="Spock" title="Spock"> <img src="avatars/dredd.webp" width="56" alt="Dredd" title="Dredd"> <img src="avatars/mcgonagall.webp" width="56" alt="McGonagall" title="McGonagall"> |
| [tester](agents/tester.md) | Uses a UI change the way a user would, with screenshots | sonnet | GLaDOS, Monk, Mr. Bean<br><img src="avatars/glados.webp" width="56" alt="GLaDOS" title="GLaDOS"> <img src="avatars/monk.webp" width="56" alt="Monk" title="Monk"> <img src="avatars/mr-bean.webp" width="56" alt="Mr. Bean" title="Mr. Bean"> |

## Install

Give your agent this repo's URL and ask it to follow [SETUP.md](SETUP.md). It installs the roles, introduces the cast to you, and works out with you what each role needs to know about your projects.

By hand it is four lines:

```
git clone https://github.com/dellMarco/agent-cast ~/.claude/agent-cast
mkdir -p ~/.claude/agents ~/.claude/skills
ln -s ~/.claude/agent-cast/agents/*.md ~/.claude/agents/
ln -s ~/.claude/agent-cast/skills/* ~/.claude/skills/
echo '@~/.claude/agent-cast/cast.md' >> ~/.claude/CLAUDE.md
```

## Updates

```
git -C ~/.claude/agent-cast pull
```

The links point into the clone, so a pull is the whole update. A newly added role or skill needs its `ln -s` line once more.

Don't edit the role and skill files, or the next pull conflicts. What a role should know about you goes into `~/.claude/agent-cast/local/<role>.md` (every project) and into a project's `.claude/agent-cast/<role>.md`. Each role reads both before it starts, and a pull never touches them.

## How the cast works

- The main session picks the name: the first child of a role takes the first cast name, each later one the next, round again after the last.
- The brief's first line is "You're <name>."; without a name the role plays its first character.
- The voice lives in the wording of a report only. Findings, checks, citations, code, comments and commits carry none, and a character's vices stay in the costume.

## The pictures

Every character has a painted portrait in `avatars/`, one 512 px WebP named after it (`mr-bean.webp`), standing in its own place. Claude Code has no place to show them, so where they appear is up to you: a status line, a dashboard, notifications. Your agent will ask when it follows SETUP.md.

Team portraits (`gus-fring.webp`, `jeff-winger.webp` and so on, listed in [TEAMS.md](TEAMS.md)) are one style per team: SAMBICO's are drawn caricatures, Community's stills from the stop-motion episode. They are actor likenesses, so this repo stays private.

The first set, cartoon drawings, is in `avatars/drawn/`, one SVG per character. Their tile's tint follows the CSS variable `--c` when the SVG is inlined, and falls back to a built-in colour otherwise.

## Skills

| Skill | Used by | What it does |
|---|---|---|
| [architecture-diagram](skills/architecture-diagram/SKILL.md) | architect | Dark-themed SVG architecture and infrastructure diagrams as one HTML file |
| [ui](skills/ui/SKILL.md) | designer, tester | Who checks a UI and how, which design rules apply, an interface checklist |
| [sketch](skills/sketch/SKILL.md) | designer | Two or three throwaway HTML variants of a screen to compare |
| [grounded-citations](skills/grounded-citations/SKILL.md) | lawyer, researcher | Answers and documents backed by sources that were opened and checked |

Credits: `architecture-diagram` is based on [Cocoon AI's architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) (MIT). `sketch` is adapted from GSD's `/gsd-sketch` (MIT, © 2025 Lex Christopherson). The `ui` references come from [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design) (Apache-2.0) and [vercel-labs/web-interface-guidelines](https://github.com/vercel-labs/web-interface-guidelines) (MIT).

## Make it yours

- Sources, paths, commands and skills of your own that a role should use go into your `<role>.md` files (see Updates).
- The lawyer is written for German and EU law; for another jurisdiction your `lawyer.md` names the sources and the professions to hand over to.
- A new character or a changed voice: fork it, or open an issue.
