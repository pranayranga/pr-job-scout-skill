# Job Scout

A Claude skill that runs your senior engineering job search in the background. It finds Senior Manager, Director, Head of and VP Engineering roles that match your settings, checks each posting is really open, scores the fit, and adds it to a tracker page you own. It also re-checks old links, writes interview prep guides for roles you've applied to, and turns rough notes into STAR interview stories.

It does research and record-keeping only. It never applies, emails, replies or messages anyone on your behalf.

## What you get

- **A tracker page** (a Claude artifact you own) with:
  - **Roles:** fit score, pay converted to your currency, location ranked by your preferences, status, follow-ups, contacts and interview stages, an "apply next" ranking, a funnel and weekly pace, CSV export, and a recruiter log.
  - **Interview prep:** a research brief, likely loop, questions mapped to your stories, and questions to ask, for every role you apply to, plus a practice mode with a 2-minute timer.
  - **Settings:** everything the scout uses (levels, focus, locations, pay, sources, run options), shown in one place.
- **A repeatable run** you can schedule: Gmail job alerts, Dice, ZipRecruiter, Indeed and web searches, plus an optional second market (for example the UAE).

## Install

1. Download this repository as a ZIP (or `git clone` it) and make sure the folder is named `job-scout`.
2. Add it as a skill:
   - **Claude (web, desktop or mobile):** zip the `job-scout` folder and upload it under Settings → Capabilities → Skills, if your plan or organization allows custom skills.
   - **Claude Code:** copy the folder to `~/.claude/skills/job-scout/` (or `.claude/skills/` in a project).
3. Connect the sources you want: Gmail (for LinkedIn job alert emails), Dice, ZipRecruiter, Indeed. All are optional.

## Set up (first run)

In a normal chat, say **"Run the job scout."** On the first run Claude asks about:

- your current title and the employer to never add (for confidential searches)
- target levels, roles to skip, and your best-fit and second-best focus areas
- your locations in order of preference, and which mean relocation
- your home currency, target pay and hard floor
- which sources to use, and whether you want prep guides and the story bank

It then creates your tracker, saves your answers in it as `settings/main`, and gives you the link. Prefer files? Copy `settings.example.yaml` to `settings.yaml` beside `SKILL.md` and fill it in before the first run.

To change a setting later, just ask: *"set my pay floor to 240K"*, *"add Seattle hybrid as my third location"*, *"turn off ZipRecruiter"*.

## Schedule it

Create a scheduled task with the prompt in [`examples/scheduled-task-prompt.md`](examples/scheduled-task-prompt.md), for example Mon, Wed and Fri mornings. Each run sends a notification only when something is new or due.

## Settings reference

All settings and their defaults are documented in [`settings.example.yaml`](settings.example.yaml):

| Group | What it controls |
|---|---|
| `profile` | Name, current title and employer (excluded), home, years of experience, work authorization and visa needs, summary and highlights used in "why it fits" |
| `search` | Levels, stretch levels, roles to skip, best-fit and second-best focus, industries to prefer or avoid, company stages, employment types, excluded and watched companies, max posting age, minimum fit, roles per run, languages, travel |
| `locations` | Ranked list of places: remote, hybrid or on-site, words that identify them, relocation, tax-free |
| `pay` | Home currency, target (and USD target), hard floor on top of range, whether unposted pay is allowed, exchange rates |
| `sources` | Gmail alert senders and lookback, Dice keywords, ZipRecruiter roles and country, Indeed, web queries, boards and companies, an optional international market |
| `run` | Link check, prep guides, story bank, inbox replies, notifications, schedule label |

## Repository layout

```
job-scout/
├── SKILL.md                     # The procedure Claude follows
├── settings.example.yaml        # Every setting, documented
├── references/
│   ├── run-steps.md             # Detailed step-by-step run
│   ├── tracker-schema.md        # Database collections and fields
│   ├── starter-stories.json     # Generic STAR story prompts
│   └── general-questions.json   # Generic leadership practice questions
├── assets/tracker.html          # The tracker page template
└── examples/scheduled-task-prompt.md
```

## Privacy

Your settings, roles and stories live in your own tracker artifact, private to you until you share it. `settings.yaml` is in `.gitignore` so you don't commit your personal details by accident.

## Limits

- LinkedIn job pages block automated reading, so LinkedIn links can't be link-checked; the scout looks for the company's own posting instead.
- Pay conversion uses the exchange rates in your settings; the scout refreshes them when they look stale.
- Fit scores and research are a starting point. Check the posting before you apply.

## License

MIT
