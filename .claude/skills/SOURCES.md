# Third-party skills: where they came from

Installed 2026-11-08 from the list in
"Top 8 Claude Skills for UI/UX Engineers" (Snyk, 2026-03-02).
All are MIT licensed (frontend-design ships its own LICENSE.txt).
Each was copied as-is at the commit below and reviewed before install.

| Skill folder | Source repo | Commit |
|---|---|---|
| frontend-design | github.com/anthropics/skills (skills/frontend-design) | 2c5958e |
| web-design-guidelines | github.com/vercel-labs/agent-skills | 1a2c79d |
| react-best-practices | github.com/vercel-labs/agent-skills | 1a2c79d |
| composition-patterns | github.com/vercel-labs/agent-skills | 1a2c79d |
| react-native-skills | github.com/vercel-labs/agent-skills | 1a2c79d |
| ui-ux-pro-max | github.com/nextlevelbuilder/ui-ux-pro-max-skill | 4f2dbb6 |
| bencium-innovative-ux-designer | github.com/bencium/bencium-claude-code-design-skill | 5de46a3 |
| bencium-controlled-ux-designer | github.com/bencium/bencium-claude-code-design-skill | 5de46a3 |
| accessibility-audit, -diff, -fix, -inspect, -scan | github.com/accesslint/claude-marketplace (plugins/accesslint) | 2e9d733 |

## Things to know

- **AccessLint** skills have been renamed since the article (they were
  contrast-checker, refactor, use-of-color, link-purpose). `accessibility-scan`
  and `-diff` run the latest `@accesslint` npm packages each time they're used.
  `-audit` and `-fix` work best with AccessLint's MCP server, which comes only
  with the plugin: `/plugin marketplace add accesslint/claude-marketplace`
  then `/plugin install accesslint@accesslint`.
- **web-design-guidelines** downloads Vercel's latest guideline rules from
  GitHub each time it runs.
- **ui-ux-pro-max** runs local Python scripts (no network access) to search
  its bundled design data.
- The Vercel React skills are for code. They're useful when a project is
  built in React / Next.js / React Native.

## Updating

These copies don't update themselves. To refresh one, ask Claude to re-copy
it from its source repo, review the changes, and update the commit above.

## Motion and video (added 2026-11-08)

| Skill folder | Source repo | Commit | Licence |
|---|---|---|---|
| hyperframes, hyperframes-cli, hyperframes-registry, media-use, figma, slideshow, style-sampling, reverse-any-video, remotion-to-hyperframes | github.com/heygen-com/hyperframes (skills/) | 7ad2be9 | Apache-2.0 |
| brag, brag-slim | github.com/latent-spaces/brag (skills/) | 669ab92 | MIT |

- **hyperframes** turns HTML into video. It runs the `hyperframes` npm tool
  (`npx hyperframes …`) and needs Node and Chrome; rendering is easiest on
  your own computer. Start with `/hyperframes`.
- **media-use** can call HeyGen, Google Gemini, Openverse and Freesound for
  voice, music and images. Paid ones need your own API keys. It sends
  anonymous usage stats to PostHog; turn off with `DO_NOT_TRACK=1`.
- **brag** makes a short launch video for a project, with music and share
  copy. It bundles 5 music tracks from ende.app (~17 MB). **brag-slim** is the
  lighter version that needs no hyperframes.
- HyperFrames also ships as a plugin with auto-update:
  `/plugin marketplace add heygen-com/hyperframes` then
  `/plugin install hyperframes@hyperframes`.

## SEO and dev workflow (added 2026-11-08)

| Skill folder | Source repo | Commit | Licence |
|---|---|---|---|
| seo, seo-* (33 skills) + `.claude/agents/seo-*.md` (20 agents) | github.com/AgriciDaniel/claude-seo | 6be93f4 | MIT |
| brainstorming, writing-plans, executing-plans, systematic-debugging, test-driven-development, verification-before-completion, and 9 more | github.com/obra/superpowers (skills/) | 22f0b46 | MIT |

- **claude-seo** was installed the way its own manual installer does it:
  shared scripts, data and schema live in `seo/`, and plugin paths were
  rewritten to `$HOME/.claude/skills/seo/…`. That's why
  `scripts/install-local.sh` must have been run (locally once, or at the start
  of a cloud session). First use runs `claude-seo setup`, which installs its
  Python packages and Chromium.
  - Start with `/seo` (orchestrator) or `/seo-audit`.
  - Free: crawling, technical, content, schema, sitemap, images, local.
  - Need your own API keys: Google (Search Console, GA4, PageSpeed), Bing,
    Ahrefs, DataForSEO, SE Ranking, Moz, Firecrawl, Matomo, Profound.
  - Its schema-validation hook was **not** wired up (manual installs don't).
- **superpowers** is a software-development workflow (plan, test-first,
  debug, review). Its SessionStart hook, which makes Claude check skills
  before *every* reply, was **not** installed, so it won't override Dani's
  own process. For the full plugin with hook:
  `/plugin install superpowers@claude-plugins-official`.

## Design process and visual skills (added 2026-11-08, Dani's request)

| Skill folder | Source repo | Commit | Licence |
|---|---|---|---|
| canvas-design | github.com/ComposioHQ/awesome-claude-skills (canvas-design) | be2a406 | Apache-2.0 (LICENSE.txt; bundled fonts under OFL) |
| design-brief, design-flow, design-tokens, information-architecture, brief-to-tasks, grill-me, jo-design-review, jo-frontend-design | github.com/julianoczkowski/designer-skills | c259656 | Apache-2.0 |
| graphic-designer | github.com/aicodedecode/awesome-muse-skills (skills/graphic-designer) | faf37c0 | MIT |

- Found via Julian Oczkowski's Medium article "7 Claude Code design skills that follow a real design process" and skillsdirectory.com (aicodedecode-graphic-designer). Both pages were unreachable from the session, so the repos were found on GitHub.
- Reviewed before install: plain instructions only, no scripts, no network calls (jo-design-review asks for a localhost URL to look at a running build).
- **Renamed to avoid clashes** with existing skills: Julian's `design-review` → `jo-design-review`, `frontend-design` → `jo-frontend-design` (the `name:` field and the references in design-flow, brief-to-tasks and design-brief were updated). Dani's own `design-review` and Anthropic's `frontend-design` are unchanged.
- Julian's skills save to `.design/<feature>/` by default; in Dani's projects, outputs go to `docs/design-thinking|build|review/` instead.

## Motion, charts, components, polish (added 2026-11-24)

| Skill folder | Source | Commit | Licence |
|---|---|---|---|
| unslop | github.com/heydamir/unslop (skills/unslop) | 620163e | CC BY 4.0 (credit heydamir) |
| motion | github.com/motiondivision/ai-kit (plugins/motion/skills/motion) | 1e42494 | MIT |
| bklit-ui, bklit-ui-design, bklit-ui-migrate, bklit-ui-vocabulary | github.com/bklit/bklit-ui (skills/) | 76299da | MIT |
| install-kokonutui-component | github.com/kokonut-labs/kokonutui (public/.well-known/agent-skills/install-component) | 7e4bd77 | MIT |
| animejs | Written by Claude for Dani from the official Anime.js README and docs; Anime.js publishes no skill | — | — |

- **motion** works best with Motion's free MCP server (`https://mcp.motion.dev`),
  added by Dani as a claude.ai connector. Without it, the skill still gives
  best practices but can't search Motion's docs and examples. Motion+ (paid)
  is not set up.
- **unslop** includes scripts that take local screenshots of a page and
  make a short before/after video (needs Node, a browser and ffmpeg).
- **bklit** and **kokonutui** install React components through the shadcn
  CLI (`npx shadcn@latest add @bklit/...` / `@kokonutui/...`), so they fit
  coded projects. KokonutUI Pro (paid) is not set up.
- Not installed: the repos' internal developer skills (bklit `.agents/`,
  kokonutui `.agents/`, which are copies of Vercel skills already here).

## Hallmark and 21st (added 2026-12-03)

| Skill folder | Source | Commit | Licence |
|---|---|---|---|
| hallmark | github.com/nutlope/hallmark (skills/hallmark) | 04977e1 | MIT |
| 21st-ui | github.com/21st-dev/magic-mcp (skills/21st-ui) | 6b5299e | ISC |

- **hallmark** (v2) builds pages that look designed, audits code against
  AI-slop patterns, redesigns, and captures a real brand's colours and fonts
  from its site ("brand truth"). Its scripts fetch free photos from
  Wikimedia and fonts from Google Fonts / Fontshare; image generation is
  optional and needs a Together AI key. It keeps a log in `.hallmark/` in
  each project. Its optional edit hook (`scripts/install-hook.mjs`) was
  **not** installed.
- **21st-ui** drives the 21st MCP server (`https://21st.dev/api/mcp`, key in
  the `x-api-key` header). Config template: `templates/21st.mcp.json`. Search
  and component code are free with a key; generation needs paid 21st AI.
