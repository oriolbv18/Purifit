# Claude Code plugins, skills and MCP servers for UI/UX design and front-end visual quality (as of late Nov 2026)

Method note: GitHub pages were fetched directly on 2026-11-28, so the star counts below are a snapshot from that date. Several third-party roundup blogs (subframe.com, superdesign.dev, pasqualepillitteri.it) and ui.shadcn.com could not be fetched because this session's network allowlist blocked them. Claims taken from those sites rely only on search-result snippets and are marked as such.

## 1. Which official Anthropic plugins/skills help with design?

### Takeaway
The core official asset is the **frontend-design** skill/plugin. It ships both in `anthropics/claude-plugins-official` (a marketplace available by default in Claude Code) and in `anthropics/skills`, and the 2026 roundups name it as the default starting point. Around it sit several smaller official pieces: in anthropics/skills, `theme-factory`, `canvas-design`, `brand-guidelines`, `web-artifacts-builder`, `webapp-testing` and `algorithmic-art`; in claude-plugins-official, the `playground` and `theme-examples` plugins; in `anthropics/knowledge-work-plugins`, a separate "design" plugin. The official marketplace also lists the third-party Playwright and Figma plugins.

### Cited Findings
- **anthropics/claude-plugins-official**: 48.5k stars. Install syntax is `/plugin install {plugin-name}@claude-plugins-official`, and plugins can be browsed via `/plugin > Discover`. Anthropic warns that it does not control the MCP servers or software bundled in plugins. The README says `marketplace.json` is being phased out for third-party plugins, which are now managed via claude.ai/directory. — [GitHub](https://github.com/anthropics/claude-plugins-official)
- The 44 first-party plugin folders include **frontend-design**, **playground** and **theme-examples**. No Anthropic-authored Figma, Playwright or accessibility plugin is in `/plugins`. — [GitHub plugins/](https://github.com/anthropics/claude-plugins-official/tree/main/plugins)
- The `external_plugins/` folder includes **playwright** and **context7** (library docs). — [GitHub external_plugins/](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins)
- Figma's plugin is distributed through the official marketplace: `claude plugin install figma@claude-plugins-official`. — [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)
- **frontend-design SKILL.md**, current version. Its description reads "Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one." It casts Claude as a "design lead":
  - Ground the design in the product, audience and industry vernacular.
  - Write a short design plan first: 4–6 named hex tokens, a type scale, ASCII wireframes.
  - Review the plan against the brief for generic defaults, then build, then critique the result ideally with screenshots.
  - It explicitly bans AI-slop defaults: cream+terracotta, near-black+acid green, #111 as black, identical rounded SaaS cards, gradient washes, fade-and-slide on every section, all-caps labels.
  - It sets a quality floor: responsive layouts, visible focus, prefers-reduced-motion, accessible contrast.
  - Source: [SKILL.md](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/plugins/frontend-design/skills/frontend-design/SKILL.md)
  - Install: `/plugin install frontend-design@claude-plugins-official`, following the marketplace syntax above.
- **anthropics/skills**: ~201.8k stars, 23.6k forks. The skills folder contains `algorithmic-art`, `brand-guidelines`, `canvas-design`, `frontend-design`, `theme-factory`, `web-artifacts-builder` and `webapp-testing`, plus document and other skills. — [GitHub skills/](https://github.com/anthropics/skills/tree/main/skills)
- Install for anthropics/skills — [GitHub](https://github.com/anthropics/skills):
  - `/plugin marketplace add anthropics/skills`
  - then `/plugin install example-skills@anthropic-agent-skills`, or `document-skills@anthropic-agent-skills`
  - The README says these skills are already available to paid Claude.ai plans.
- The 2026 roundups name Anthropic's frontend-design as the most common recommendation and best starting point for UI work. Based on search snippets only. — [Firecrawl](https://www.firecrawl.dev/blog/best-claude-code-skills), [Subframe](https://www.subframe.com/tips/best-claude-code-skills-for-ui-design), [Snyk](https://snyk.io/articles/top-claude-skills-ui-ux-engineers/), [uiarchives](https://uiarchives.com/blog/best-agent-skills-for-ui-design)
- **anthropics/knowledge-work-plugins**: 37.2k stars. It contains a `design/` plugin, installed with:
  - `claude plugin marketplace add anthropics/knowledge-work-plugins`
  - `claude plugin install design@knowledge-work-plugins`. This command follows the documented pattern for other plugins; the page did not show the design-specific command.
  - Source: [GitHub](https://github.com/anthropics/knowledge-work-plugins)
- That design plugin's `accessibility-review` skill can also be installed alone with `npx -y skills add anthropics/knowledge-work-plugins --skill accessibility-review`. — [claudemarketplaces listing](https://claudemarketplaces.com/skills/anthropics/knowledge-work-plugins/accessibility-review)

### Inferences
- This session's own environment has the knowledge-work "design" plugin loaded, with skills design-critique, design-system, design-handoff, accessibility-review, ux-copy, user-research and research-synthesis. That suggests these are the plugin's skills, but it is not verified from the repo page.
- frontend-design is the right baseline for any project. theme-factory and brand-guidelines matter mainly for artifacts and decks. webapp-testing is Anthropic's Playwright-based skill for checking local web apps.

### Gaps
- Install counts for individual official plugins are not published on GitHub.
- The contents of the `playground` and `theme-examples` plugins were not verified; their relevance is inferred from their names.

## 2. Which design MCP servers are most used?

### Takeaway
The browser-verification servers are the most-starred design MCPs: Chrome DevTools MCP (~59.7k stars) and Microsoft Playwright MCP (~40.2k). The Figma MCP (remote, official plugin) is the standard for design-to-code. shadcn's official MCP (`shadcn mcp init`) covers component registries. 21st.dev "Magic" MCP has been renamed the "21st MCP". The old package is only a compatibility proxy and old API keys no longer work.

### Cited Findings
- **Playwright MCP** (Microsoft): 40.2k stars. — [GitHub](https://github.com/microsoft/playwright-mcp)
  - Install: `claude mcp add playwright npx @playwright/mcp@latest`. It is also in the official marketplace's `external_plugins/playwright`.
  - It works from accessibility-tree snapshots by default, so no vision model is needed. `browser_take_screenshot` exists, and `--caps=vision` adds coordinate mouse tools.
  - Caveat: the README itself says coding agents may prefer the **Playwright CLI + SKILLs**, which is more token-efficient because it avoids loading large tool schemas and accessibility trees into context. It positions the MCP for long-running or exploratory sessions.
- **Chrome DevTools MCP** (Google ChromeDevTools team): 59.7k stars, 4.9k forks. — [GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp)
  - Install: `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, then `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`. This installs the MCP plus its skills. The manual config runs `npx -y chrome-devtools-mcp@latest`.
  - Tools include screenshots, performance traces and insights, network and console with source maps, and Puppeteer automation.
  - Caveats:
    - Usage stats are on by default; opt out with `--no-usage-statistics`.
    - Trace URLs may be sent to the CrUX API; disable with `--no-performance-crux`.
    - Only Chrome and Chrome for Testing are supported.
    - Its skills must be updated in step with the server.
- **Figma MCP** (official, Figma): guide repo ~2.2k stars. — [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)
  - Remote server at `https://mcp.figma.com/mcp`.
  - Install: `claude plugin install figma@claude-plugins-official` (recommended), or `claude mcp add --transport http figma https://mcp.figma.com/mcp`.
  - Tools include `get_design_context`, `get_variable_defs`, `get_metadata`, `get_screenshot`, `generate_image` and `upload_assets`. The plugin bundles skills (implement designs, Code Connect, design-system rules), described as beta.
  - Caveats:
    - Starter plan and View/Collab seats get **up to 6 tool calls per month**.
    - Dev and Full seats get Tier-1 REST per-minute limits.
    - Write-to-canvas is remote-only and free during beta, later usage-based.
    - `generate_image` consumes Figma AI credits.
  - The page did not mention the older local "Dev Mode" desktop server, so it may be deprecated in favour of the remote server. Not verified.
- **shadcn/ui MCP** (official, shadcn). Based on search snippets of ui.shadcn.com/docs/mcp, which could not be fetched. — [shadcn docs (search result)](https://ui.shadcn.com/docs/mcp), [shadcn skills (search result)](https://ui.shadcn.com/docs/skills)
  - Setup: `pnpm dlx shadcn@latest mcp init --client claude` (an `npx` equivalent is likely). Then restart Claude Code and run `/mcp`.
  - Manual: a `.mcp.json` entry running `npx shadcn@latest mcp`.
  - Separate skill: `npx skills add shadcn/ui`.
- Note: shadcn.io is **not** affiliated with official shadcn/ui, despite offering a "Shadcn MCP". — [shadcn.io](https://www.shadcn.io/mcp/tools/get-install-command)
- **21st.dev Magic, now "21st MCP"**: 6.7k stars. — [GitHub](https://github.com/21st-dev/magic-mcp)
  - It searches and generates React/Tailwind components. The repo now reads: "Magic MCP is now the 21st MCP; this package keeps old configs working."
  - Install: `npx @21st-dev/cli@latest init --client claude` (recommended), or `claude plugin marketplace add 21st-dev/magic-mcp` then `/plugin install 21st`.
  - It needs a free API key from 21st.dev/mcp, set as `API_KEY_21ST`. **Old Magic API keys no longer work.** The AI `generate` tools appear only if AI access is enabled on the account.

### Inferences
- A practical stack:
  1. Figma MCP, if designs live in Figma.
  2. shadcn MCP plus the shadcn skill, if the app uses shadcn.
  3. One browser-eyes tool: Playwright MCP or CLI for flows, or Chrome DevTools MCP for performance and console.
- Running both Playwright and Chrome DevTools MCPs at once duplicates tool schemas and wastes context.

### Gaps
- No reliable usage or install telemetry is available for MCP servers; GitHub stars were the only popularity signal.
- The shadcn MCP docs could not be fetched directly, so the commands come from a search snippet.

## 3. Which community skills focus on animation, design systems, accessibility, Tailwind, shadcn and UI polish?

### Takeaway
The community leaders are:
- **UI UX Pro Max** (nextlevelbuilder): ~155k stars, a style, palette and font database.
- **Impeccable** (Paul Bakaus): ~118k stars, 24 commands plus a 62-rule anti-slop detector.
- **Emil Kowalski's skills**: ~60.8k stars, 19 animation and polish skills.
- **Vercel's agent-skills**: 35.1k stars, web-design-guidelines with 100+ rules.
- **Addy Osmani's web-quality-skills**: accessibility, Core Web Vitals and performance.
- **AccessLint**: WCAG 2.2.

### Cited Findings
- **Impeccable** (pbakaus; Paul Bakaus is the creator of jQuery UI per roundup snippets): ~118k stars, Apache-2.0. — [GitHub](https://github.com/pbakaus/impeccable), [search snippet re author](https://superdesign.dev/blog/best-claude-code-skills)
  - It is a "design vocabulary" of 24 commands:
    - Steer: bolder, quieter, distill, colorize, typeset, layout, animate, delight, overdrive.
    - Review: critique, audit.
    - Finish: polish, harden, clarify, adapt, optimize, onboard.
    - Iterate live: live, generate.
    - Plan and set up: shape, init (writes PRODUCT.md), document (writes DESIGN.md), extract.
    - `craft` is a deprecated alias.
  - It includes a 62-rule detector that needs no LLM.
  - Install: `/plugin marketplace add pbakaus/impeccable`, then install from `/plugin`. Or run `npx impeccable install`, then `/impeccable init`.
  - Caveats:
    - It installs **hooks** that run even when the model's commands are denied.
    - Live mode can run the claude/codex CLI with approvals and sandboxing disabled.
    - New designs fetch visual directions from impeccable.style, and turning telemetry off does not stop that request.
    - The detector and live mode are web-only.
- **UI UX Pro Max** (nextlevelbuilder): ~155.4k stars, 16.4k forks. — [GitHub](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
  - Contents: 80 UI styles (9 deprecated), 194 palettes, 74 font pairings, 25 chart types, 22 stacks (React, Next, Vue, Svelte, SwiftUI, Flutter, Compose), 141 UX guidelines and 194 industry reasoning rules.
  - Install, any one of:
    - `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill`, then `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`
    - `npx ui-ux-pro-max-cli init --ai claude`
    - `npm i -g ui-ux-pro-max-cli && uipro init --ai claude`
    - `gh skill install nextlevelbuilder/ui-ux-pro-max-skill .claude/skills/ui-ux-pro-max`
  - Caveats:
    - The old `uipro-cli` npm package is stale.
    - It needs Python 3.
    - Marketplace installs before v2.5.1 can fail with a symlink error.
    - The repo ZIP is too big for a Claude.ai upload (over 200 files).
    - Its results are guidance only and do not rewrite your app.
    - A premium tier exists.
  - It is called "the most searched design skill by far" (search snippet). — [search results summary](https://uiarchives.com/blog/best-agent-skills-for-ui-design)
- **emilkowalski/skills** (Emil Kowalski, author of Sonner and Vaul): 60.8k stars. — [GitHub](https://github.com/emilkowalski/skills)
  - Install: `npx skills@latest add emilkowalski/skills`.
  - The 19 skills: emil-design-eng, animate, animate-expo, review-animations, improve-animations, find-animation-opportunities, remove-animations, choreograph, animation-performance, animation-vocabulary, apple-design, gestures, pick-ui-library, prototype, mobile-native, break-ui (stress-tests with worst-case data), learn-taste (saves corrections to DESIGN.md), ask-emil and ask-sonner.
  - These are the leading motion and polish skills.
- **vercel-labs/agent-skills**: 35.1k stars. — [GitHub](https://github.com/vercel-labs/agent-skills)
  - Install: `npx skills add vercel-labs/agent-skills`.
  - Skills: **web-design-guidelines** (reviews UI code against 100+ accessibility, performance and UX rules), react-best-practices (40+ rules), react-view-transitions, composition-patterns, react-native-guidelines, writing-guidelines, vercel-optimize and deploy-to-vercel.
- **addyosmani/web-quality-skills**: 3.1k stars. — [GitHub](https://github.com/addyosmani/web-quality-skills)
  - Skills: web-quality-audit, performance, core-web-vitals, accessibility (WCAG, screen readers, keyboard), seo and best-practices.
  - Install: `npx skills add addyosmani/web-quality-skills`, or `/plugin marketplace add addyosmani/web-quality-skills` then `/plugin install web-quality-skills@addy-web-quality-skills`.
- **AccessLint/skills**: a WCAG 2.2 toolkit with live-DOM auditing, violation diffing and codebase sweeps, powered by @accesslint/core. Installs as a marketplace plugin; stars not checked. — [GitHub](https://github.com/AccessLint/skills)
- Other accessibility skills, all unverified directory listings:
  - `npx skills add alirezarezvani/claude-skills --skill "a11y-audit"`
  - mastepanoski/claude-skills wcag-accessibility-audit
  - iulspop/aidd-skills accessibility
  - Sources: [tessl](https://tessl.io/registry/skills/github/alirezarezvani/claude-skills/a11y-audit), [claudeskills.info](https://claudeskills.info/skills/mastepanoski/claude-skills/wcag-accessibility-audit/), [skills.sh](https://skills.sh/iulspop/aidd-skills/accessibility)
- **better-ui**: polish values for radius, shadows, icons and motion. Search snippet only; repo and author not verified. — [search snippet](https://www.subframe.com/tips/best-claude-code-skills-for-ui-design)
- Other relevant skill packs mentioned by MCP vendors:
  - `npx skills add heygen-com/hyperframes` for HTML/GSAP motion video.
  - `npx skills add supabase/agent-skills`.
  - Source: these commands are quoted in the MCP server instructions shown in this session, not on a web page.
- Roundups warn that star and install numbers vary widely between articles and that some rankings come from vendor blogs, such as Subframe and Superdesign, which sell design tools. — [Subframe](https://www.subframe.com/tips/best-claude-code-skills-for-ui-design), [Superdesign](https://superdesign.dev/blog/best-claude-code-skills), [DesignRevision](https://designrevision.com/blog/best-claude-code-skills), [agentskillshub](https://agentskillshub.top/best/ai-design/)

### Inferences
- Taste and direction come from frontend-design plus Impeccable. Reference data comes from UI UX Pro Max. Motion comes from Emil Kowalski. Rule-based review comes from Vercel web-design-guidelines and Addy Osmani's skills. Component plumbing comes from the shadcn skill and MCP.
- Avoid installing everything: overlapping skills compete to trigger and fill context.
- The very high star counts (100k+) for Impeccable and UI UX Pro Max on a skills repo are unusual. Treat them as real per GitHub on this date, but they may reflect viral or bot-driven attention more than quality.

### Gaps
- No primary-source verification for a dedicated Tailwind v4 skill; none emerged prominently.
- skills.sh install leaderboards were not fetched.
- Reddit and HN threads were not surfaced by search.

## 4. What workflows do practitioners recommend?

### Takeaway
The dominant recommended workflow is a **visual feedback loop**: generate, render in a real browser (Playwright or Chrome DevTools), screenshot at several viewports, critique against the brief or a reference, then iterate. It is combined with a **written design plan or tokens file** (DESIGN.md / PRODUCT.md / a design-tokens plan) before coding. Anthropic's own frontend-design skill bakes both steps in.

### Cited Findings
- The frontend-design skill prescribes: plan (tokens, wireframes), self-review of the plan for generic defaults, build, then critique "ideally with screenshots". — [SKILL.md](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/plugins/frontend-design/skills/frontend-design/SKILL.md)
- Snippets of practitioner write-ups describe these loops, all summarised from search results:
  - A brief → generate → capture (multi-viewport Playwright screenshots) → critique → iterate pipeline.
  - A skill that builds the component skeleton first, then adds one piece per pass with a screenshot after each change.
  - An agent comparing screenshots against a style reference without human review between passes.
  - Rails system tests that capture screenshots automatically for Claude to inspect, wired via CLAUDE.md.
  - Sources: [Medium – Rotbart](https://medium.com/@rotbart/giving-claude-code-eyes-round-trip-screenshot-testing-ce52f7dcc563), [DEV – closing the agentic design loop](https://dev.to/ashmortar/the-eyes-have-it-closing-the-agentic-design-loop-3819), [Skool – browser feedback loops](https://www.skool.com/snappy/browser-feedback-loops-for-ui-polish), [mulerun iterative-ui-with-playwright](https://mulerun.com/skillshub/@aj-bartocci/claude-composer~iterative-ui-with-playwright:20260121200346/llm.txt)
- Counterpoint: accessibility snapshots can beat screenshots for interaction because no vision model is needed. — [DEV](https://dev.to/pointchecknote/browser-automation-with-claude-playwright-mcp-why-accessibility-snapshots-beat-screenshots-2pke); consistent with [Playwright MCP README](https://github.com/microsoft/playwright-mcp)
- Pairing design skills with Playwright MCP so Claude "can see the result" is a recommendation across roundups (snippet). — [Subframe](https://www.subframe.com/tips/best-claude-code-skills-for-ui-design)
- The Playwright team itself recommends the CLI + skills over MCP for token efficiency in coding agents. — [GitHub](https://github.com/microsoft/playwright-mcp)
- Persistent design memory:
  - Impeccable `init` and `document` write PRODUCT.md and DESIGN.md. — [Impeccable](https://github.com/pbakaus/impeccable)
  - Emil's `learn-taste` turns session corrections into DESIGN.md rules. — [emilkowalski/skills](https://github.com/emilkowalski/skills)
- Figma tokens: `get_variable_defs` pulls design variables or tokens into code, and Code Connect maps Figma components to code components. — [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)
- Stress-testing polish: Emil's `break-ui` uses worst-case data (long names, empty lists, huge counts), and `mobile-native` covers 100vh, input zoom and safe areas. — [emilkowalski/skills](https://github.com/emilkowalski/skills)

### Inferences
- A recommended minimal setup for a web app:
  1. frontend-design (official).
  2. One taste/polish pack: Impeccable, or Emil's skills for motion.
  3. One rules reviewer: Vercel web-design-guidelines or Addy's accessibility skill.
  4. One browser-eyes tool: Playwright MCP/CLI or Chrome DevTools MCP.
  5. Figma MCP and shadcn MCP if the stack uses them.
  6. A checked-in DESIGN.md / tokens file referenced from CLAUDE.md.

### Gaps
- No quantitative evidence (A/B or benchmarks) was found on whether these skills measurably improve UI quality. Recommendations are anecdotal or vendor-authored.
- Reddit and Hacker News discussions were not retrieved.
