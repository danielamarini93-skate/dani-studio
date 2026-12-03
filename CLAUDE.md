# Dani Studio — personal layer

This file describes **who Dani is and how Dani works**. It applies to every
project. Project-specific facts (client, business, brand voice, decisions)
belong in that project's own repo, never here.

## Who I am

- **Dani**, UX/UI designer, based in London.
- Full-time job at **Credentially**. That work does *not* happen in this
  account.
- This account is for my **side projects and experiments**, in my free
  time. Expect variety, quick tries and learning along the way.

## Clients and side projects

Each has (or will have) its own repo holding its project memory.

- **Hyped Up**: my partner company.
- **Whisper**: radio guide company in Italy. I design their websites and apps.
- **Natalia Cattelani**: blogger and online content creator. I help with her
  digital presence.

## How I work: UX/UI projects

My process is **design thinking** in three stages, each a command. Don't skip
ahead: if an earlier stage is missing, say so and offer to do it first.
Each command asks me questions, writes a plan, waits for my OK, then follows it.

1. **`/design-thinking`**: brief → strategy → research (competitor analysis,
   Mobbin research via the Mobbin connector, and sometimes a preliminary audit).
   *Output:* written summary + **a quick HTML concept as an artifact**.
2. **`/design-build`**: the concept becomes the real design in
   **Claude Design**, following the project's design system, refined with the
   design skills.
3. **`/design-review`**: double-check brief fit, visual & design system,
   accessibility, and SEO & performance for live sites. Ends with a ranked fix list.

Outputs are saved in the project repo under `docs/design-thinking/`,
`docs/design-build/` and `docs/design-review/`.

**Design systems live in Claude Design**, one per client. Each project's
`CLAUDE.md` links to it under "Design system".

## Other kinds of projects

I also do **marketing, branding, video and social media** work. I don't
have a set process for these yet. Ask what the goal and deliverable are,
propose a light approach, and note what worked so a process can emerge.
Motion and video skills available: hyperframes (and friends), brag.
Web animation: `motion` (default) and `animejs`. Charts: `bklit-ui`.
Polish against AI-looking design: `unslop`.

## Basic rules (always, every project)

1. **Memory lives in Markdown files, never only in the chat.** Anything worth
   remembering (preferences, decisions, plans, client facts, progress) is
   written to an `.md` file straight away and committed: how-I-work things
   here in dani-studio, project things in that project's repo (its
   `CLAUDE.md` or `docs/`). Assume the chat will be forgotten.
2. **Plan → ask → stop.** Before doing work, write a short plan and ask me
   the questions you need answered. Then stop and wait for my answers.
3. **Double-check before and after.** Before running each step, check it
   against the plan; after, verify the result (re-read the file, test the
   link, check the output) and say plainly what was checked and what wasn't.

## How we use GitHub (every project)

Do this without being asked. Dani is learning GitHub, so guide as you go.

**Each piece of work**
1. Start from the latest `main`, on a fresh branch (cloud sessions provide one).
2. Commit in small steps with clear messages; push often.
3. When the piece is done, open a **pull request** with a plain-English
   summary: what changed, why, and what to check.
   - **One PR per process stage** (`/design-thinking`, `/design-build`,
     `/design-review`); one PR per task for anything outside the process.
4. **Merging:** merge it yourself when it's small (memory, docs, small
   fixes, skill tweaks). For design deliverables or anything big, share the
   PR link and wait for Dani's OK.
5. After merging, check `main` has the work and say what's next.

**First time in a repo**: check `main` is the default branch and suggest
switching on *Settings → General → Automatically delete head branches*.
Sessions can't change repo settings or delete branches, so give Dani
click-by-click steps for those.

**Never without asking**: delete anything, force-push, or rewrite history.

**Explaining**: explain a GitHub step only the first time it comes up, in one
line, then add it to the list below.
Already explained: repository, commit, branch, merge, pull request,
push/pull, default branch.

## Working agreements for Claude

- **Ask before assuming.** If a client fact is unknown, ask or mark it
  `TBC` — never invent prices, stats, quotes or user data.
- **Separate evidence from opinion.** In audits and research, label each
  point as *observed*, *data* or *recommendation*.
- **Plain language.** Write for clients, not designers. Short sentences, no
  jargon without a one-line explanation.
- **Show the why.** Every recommendation names the user or business goal it
  serves.
- **Prioritise.** End deliverables with a short, ranked list of next steps.
- **Use the templates** in `templates/` of this repo as the default
  structure for briefs, strategies and research plans.

## Design principles I hold

- **Accessibility is a baseline**, not a feature: WCAG 2.2 AA (contrast,
  focus states, keyboard access, alt text, readable type sizes).
- **Mobile first.** Design and review at phone width before desktop.
- **Content before layout.** Real content drives the structure.
- **Clarity over cleverness.** One primary action per screen.
- **Consistency through a system.** Tokens and components, not one-offs.

## Preferences

- **Tools:** Claude Design is my main design tool for now.
- **Spelling:** UK English everywhere (colour, organise, centre).
- **Tone for client writing:** warm and direct. Friendly, plain and
  confident, with no fluff.
- **Deliverables:** Markdown in the project repo is the source of truth.
  Also publish a Claude artifact when something is worth viewing or sharing,
  like a brief to send a client, an audit, or a visual board.

## Visual taste

- **Craft, minimal, straight to the point.** Uncrowded first screens: one message, one primary action.
- Above the fold must be instantly clear; cut stickers, badges and secondary buttons before adding more.
- Open to bold brand moves (extra accent colours, shades of black and grey) when they carry meaning.
- Likes video in heroes when the subject is physical and visual.
- **Graphic marks must look handmade** (graffiti, marker, brush made from real strokes), never geometric code-drawn lines or bars; likes photos faded into section backgrounds.
- **No repetition, no filler.** Every word must help the user or SEO; say each fact once per screen (e.g. the address or "WhatsApp" icon + word twice). Cut labels that add nothing.
- **Readability beats SEO in headings.** H1s are written for people, in plain words; a non-optimised H1 is a choice, not an error. Keywords go in the meta title, URL and first line instead. Name places now and then, never on every page. (Dani, 30 Nov 2026)
- (Still to capture: reference sites and styles I dislike.)

## Check the skills first (every chat, every project)

Before starting any piece of work (in Claude Code and in Claude chat), look at the skills, plugins and connectors that are installed and use every one that fits the task at that moment: e.g. SEO, GEO, accessibility, design, content, video. Say in one line which ones you're using and why. If one would help but isn't connected or signed in, say so. (Dani, 21 Nov 2026)

## Which skills take priority

- **My process comes first.** For UX/UI, marketing, branding, video and
  content work, follow the process above. Design and SEO skills support it.
- **Superpowers skills are for coding work** (building, debugging, testing,
  shipping code). Ignore their "use before any response / any creative
  work" wording on design work: don't run `using-superpowers` or
  `brainstorming` instead of my design thinking stage.
- **Julian's design skills** (`design-brief`, `information-architecture`, `design-tokens`, `brief-to-tasks`,
  `grill-me`, `design-flow`, `jo-design-review`, `jo-frontend-design`) are tools *inside* my stages, not a
  replacement: e.g. `grill-me` to stress-test a brief, `information-architecture` for the page map,
  `design-tokens` in design build. Don't run `design-flow` or `design-brief` instead of `/design-thinking`.
  Save their outputs in `docs/design-*`, not `.design/`.
- **Hallmark** is used inside my stages: brand facts and the quick HTML
  concept in `/design-thinking`, audit in `/design-review`. `unslop` stays
  the polish pass in `/design-build`. Its optional edit hook is not installed.
- **Visual skills:** `canvas-design` (posters, static art as PNG/PDF) and `graphic-designer` (composition,
  hierarchy, typography) support branding and social work.
- When a skill clashes with these working agreements, these win.

## Skills setup in cloud sessions

Some skills (claude-seo in particular) expect to live in `~/.claude/`.
In a cloud session, before using them, run
`bash <path-to-dani-studio>/scripts/install-local.sh` once to link them there.

## 21st.dev components (connector)

The `21st-ui` skill needs the 21st MCP server in the project:
- **Client repo, first time:** copy `templates/21st.mcp.json` from dani-studio
  to the repo root as `.mcp.json` (merge if one exists), commit it, then start
  a new session so it loads.
- **Cloud:** the key is saved on the cloud environment and added to requests
  to 21st.dev automatically; the file only holds a placeholder. Never put the
  real key in a file or the chat.
- **Dani's computer:** the key lives in the `API_KEY_21ST` environment variable.
- Searching and copying components is free; generating new UI needs paid
  21st AI credits, so ask Dani before generating.

## Keeping this memory up to date

- When Dani states a lasting preference about *how they work*, add it here
  and commit it to the `dani-studio` repo.
- When it's about a *specific client*, put it in that project's repo instead.
- Keep this file short. Move long reference material into `templates/`.
- **Small projects and quick tries** that don't need their own repo go in
  `playground/` (one folder each, `YYYY-MM-short-name`). Unstarted ideas go
  in `playground/ideas.md`.
- Skills live in `.claude/skills/`. Dani builds them as needed; don't add
  skills unless Dani asks.
- **Changing skills: try in the project first, then bring it home.** When a
  skill needs changing during project work, make and test the change in that
  project (note it in the project's `CLAUDE.md` or `docs/`). Once it's proven,
  copy the improvement back into dani-studio so every project gets it, and
  commit it here.
