# Claude Code extensions for building web and mobile apps (functionality and quality), as of Nov 2026

Research date: 2026-11-28. Primary sources: code.claude.com docs, the official marketplace catalog file (`anthropics/claude-plugins-official/.claude-plugin/marketplace.json`, downloaded and parsed directly: **317 plugin entries**), vendor READMEs and docs. Star counts were read from GitHub pages on the research date.

## Q0. Extension types and how to install and manage them

### Takeaway
A **plugin** is the packaging unit. One plugin can bundle **skills** (the same thing as slash commands now), **subagents**, **hooks**, **MCP servers** and **LSP servers**. **Marketplaces** are catalogs of plugins. Install a plugin with `/plugin install <name>@<marketplace>`. Add a standalone MCP server with `claude mcp add`.

### Cited Findings
- Installing a plugin "adds its skills, agents, hooks, and MCP servers". The details pane lists "commands, agents, skills, hooks, and MCP and LSP servers". — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- Installing from the official marketplace:
  - In a session: `/plugin install commit-commands@claude-plugins-official`. In a session, this command opens a review pane where you choose a scope. It does not install right away.
  - `/plugin` with no name opens the **Discover** tab.
  - From the shell: `claude plugin install <name>@claude-plugins-official`.
  - Claude Code adds the official marketplace automatically the first time you start an interactive session. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- Installed skills appear as `/<plugin>:<skill>`, for example `/commit-commands:commit`. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- There are three install scopes:
  - **user**: every project. Stored in `~/.claude/settings.json`.
  - **project**: shared through the committed `.claude/settings.json`. Each collaborator still runs `claude plugin install … --scope project` once per clone.
  - **local**: this repo only. Stored in `.claude/settings.local.json`.
  - When the same plugin is set at several scopes, local overrides project, and project overrides user. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- Commands for managing plugins:
  - `claude plugin list`, `claude plugin enable|disable|uninstall <p>@<mkt>`, `claude plugin update <p>@<mkt>` and `/reload-plugins`.
  - `claude plugin details <name>` shows an **"Always-on" token cost** for each plugin.
  - The Installed tab groups plugins under a "Not used recently" header so you can prune them. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- For official-marketplace plugins, the details pane shows two **context cost** estimates: "Every turn" and "When invoked". — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- Commands for managing marketplaces:
  - `/plugin marketplace add owner/repo` (you can pin a ref with `#tag`). This also accepts a git URL, a local path or a hosted `marketplace.json`.
  - `/plugin marketplace list|update|remove`.
  - Removing a marketplace uninstalls the plugins that came from it. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- Auto-update is **on by default** for `claude-plugins-official`. It is **off by default** for the community marketplace and for third-party marketplaces. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- Anthropic's marketplaces:
  - **Official**: `claude-plugins-official`. It holds Anthropic plugins plus partner plugins.
  - **Community**: added with `/plugin marketplace add anthropics/claude-plugins-community`, installed with the `@claude-community` suffix. It holds third-party plugins that authors submitted.
  - **Topic marketplaces**: `anthropics/skills` and `anthropics/knowledge-work-plugins`.
  - The old `claude-code-plugins` marketplace in `anthropics/claude-code` is **deprecated**. `ralph-wiggum` was renamed `ralph-loop`. — [Anthropic's marketplaces docs](https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md)
- You can browse the catalog on the web at claude.com/marketplace. It shows install counts and an "Anthropic verified" badge, and listed 547 plugins when fetched. — [Anthropic's marketplaces docs](https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md); [Claude Marketplace](https://claude.com/marketplace/plugins)
- MCP commands:
  - Remote HTTP server (recommended): `claude mcp add --transport http <name> <url>`.
  - Local stdio server: `claude mcp add [opts] <name> -- <command> [args]`.
  - Scopes: `local` (the default), `project` (stored in `.mcp.json`, committed to the repo) and `user`.
  - Management: `claude mcp list|get|remove|login|logout`. Use `/mcp` inside a session to authenticate.
  - SSE transport is deprecated. — [MCP docs](https://code.claude.com/docs/en/mcp)
- A skill is a folder with a `SKILL.md` file. The YAML frontmatter needs only `name` and `description`. — [anthropics/skills](https://github.com/anthropics/skills)
- Install Anthropic's example skills with `/plugin marketplace add anthropics/skills`, then `/plugin install document-skills@anthropic-agent-skills` or `example-skills@anthropic-agent-skills`. The repo has about 201.8k stars. Its skills are "for demonstration and educational purposes only". — [anthropics/skills](https://github.com/anthropics/skills)

### Inferences
- In practice, a user mostly meets subagents and hooks *inside* plugins. Examples: `feature-dev` and `pr-review-toolkit` ship subagents, and `security-guidance` and `hookify` ship hooks. Writing your own is a second step.
- Use project scope when the setup should be shared with a team or a course group.

### Gaps
- I did not fetch the dedicated docs pages for subagents (`/agents`), hooks, or skills and slash commands. The exact current merge semantics of "custom commands vs skills" are not verified here. The docs do confirm that skills are invoked as `/plugin:skill`.

---

## Q1. Most popular workflow and methodology plugins, and what the official marketplace contains

### Takeaway
The official marketplace (317 entries in its catalog file) mixes about 43 Anthropic-built plugins with many vendor plugins. The most-used workflow plugins are **Superpowers** (obra, about 329k stars, also in the official marketplace), Anthropic's **feature-dev**, **code-review**, **pr-review-toolkit**, **frontend-design**, **code-simplifier**, **security-guidance** and **commit-commands**. All of them carry the "Anthropic verified" badge on claude.com/marketplace.

### Cited Findings
- The official repo has about 48.5k stars. `/plugins` holds Anthropic-maintained plugins and `/external_plugins` holds third-party ones. Third-party submissions now go through claude.ai/directory/manage. The README warns: "Anthropic does not control what MCP servers, files, or other software are included in plugins and cannot verify that they will work as intended or that they won't change." — [claude-plugins-official](https://github.com/anthropics/claude-plugins-official)
- The Anthropic plugin folders include:
  - Development workflow: agent-sdk-dev, claude-code-setup, claude-md-management, claude-security, code-modernization, code-review, code-simplifier, commit-commands, feature-dev, frontend-design, hookify, mcp-server-dev, playground, plugin-dev, pr-review-toolkit, ralph-loop, security-guidance, session-report, skill-creator.
  - Output styles: explanatory-output-style, learning-output-style.
  - LSP plugins: clangd-lsp, csharp-lsp, gopls-lsp, jdtls-lsp, kotlin-lsp, lua-lsp, php-lsp, pyright-lsp, ruby-lsp, rust-analyzer-lsp, swift-lsp, typescript-lsp. — [plugins dir](https://github.com/anthropics/claude-plugins-official/tree/main/plugins)
- Catalog descriptions (from marketplace.json) of the Anthropic workflow plugins. Each installs with `/plugin install <name>@claude-plugins-official`:
  - **feature-dev**: "Comprehensive feature development workflow with specialized agents for codebase exploration, architecture design, and quality review."
  - **code-review**: "Automated code review for pull requests using multiple specialized agents with confidence-based scoring to filter false positives."
  - **pr-review-toolkit**: "PR review agents specializing in comments, tests, error handling, type design, code quality, and code simplification."
  - **code-simplifier**: an agent that refines recently modified code for clarity and maintainability.
  - **frontend-design**: "Create distinctive, production-grade frontend interfaces… avoids generic AI aesthetics."
  - **security-guidance**: "Pattern-based warnings on edits, LLM-powered diff review on Stop, and an agentic commit reviewer that catches injection, XSS, SSRF, hardcoded secrets, and 25+ other vulnerability classes."
  - **claude-security**: "A team of agents maps your code, hunts for exploitable flaws and challenges every finding… threat model, review pull requests with a GitHub Action."
  - **commit-commands**: commit, push and PR creation.
  - **claude-code-setup**: "Analyze codebases and recommend tailored Claude Code automations such as hooks, skills, MCP servers, and subagents."
  - **claude-md-management**: audits CLAUDE.md files and captures what a session learned.
  - **hookify**: "create custom hooks to prevent unwanted behaviors… Define rules via simple markdown files."
  - **ralph-loop**: "Interactive self-referential AI loops for iterative development (Ralph Wiggum technique)."
  - **skill-creator**: create and evaluate skills.
  - **playground**: single-file interactive HTML playgrounds. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- **Superpowers** by Jesse Vincent (obra) and Prime Radiant, MIT licensed, about **328.8k GitHub stars**:
  - Approach: "a software development methodology… built from composable skills". It brainstorms, writes a spec and a plan, then has subagents execute the tasks with reviews along the way.
  - Skills: test-driven-development, systematic-debugging, verification-before-completion, brainstorming, writing-plans, executing-plans, dispatching-parallel-agents, requesting-code-review, receiving-code-review, using-git-worktrees, finishing-a-development-branch, subagent-driven-development, writing-skills.
  - Install: `/plugin install superpowers@claude-plugins-official`, or `/plugin marketplace add obra/superpowers-marketplace` then `/plugin install superpowers@superpowers-marketplace`. — [obra/superpowers](https://github.com/obra/superpowers)
- The official catalog pins Superpowers to a specific git SHA from obra's repo. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- On claude.com/marketplace, these carry the "Anthropic verified" badge: Frontend Design, Superpowers, Code Review, Context7, Code Simplifier, Playwright, GitHub, CLAUDE.md Management, Feature Dev, Security Guidance, Vercel, Supabase, PR Review Toolkit, Claude Code Setup, Commit Commands, TypeScript LSP, Pyright LSP, Serena and Ralph Loop. No badge was shown for Figma or Chrome DevTools. — [Claude Marketplace](https://claude.com/marketplace/plugins)
- Third-party review plugins in the official catalog:
  - **coderabbit**: "40+ integrated static analyzers".
  - **greptile**: PR review comments for GitHub and GitLab.
  - **semgrep**: real-time security scanning.
  - **serena**: semantic code navigation over LSP. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)

### Inferences
- Superpowers and feature-dev overlap, since both impose a plan, then implement, then review loop. Pick one as the primary methodology to avoid conflicting instructions.
- Superpowers' star count far exceeds any other Claude Code extension seen in this research, so it is the de facto community standard methodology.

### Gaps
- claude.com/marketplace did not render install counts in the fetched text, so I have no per-plugin install numbers.
- No "frontend testing" plugin by that exact name exists in the Anthropic folder. Frontend testing is covered by the Playwright and Chrome DevTools MCP plugins and by the `webapp-testing` skill in anthropics/skills. That skill name is inferred, because the README text did not name it explicitly.

---

## Q2. Key MCP servers for app development

### Takeaway
Most major app-dev services now ship an official plugin in `claude-plugins-official` that bundles their MCP server, and often skills too: Context7, Playwright, Chrome DevTools, GitHub, Supabase, Vercel, Sentry, Stripe, Firebase, Expo, Neon, Prisma, Convex, PostHog, Linear and Figma. Prefer the plugin, or the vendor's remote HTTP MCP server with OAuth, over random npm servers.

### Cited Findings
- **Context7** (Upstash), about 65.6k stars. It provides up-to-date, version-specific library docs.
  - Guided setup: `npx ctx7 setup --claude` (needs Node 22.13 or later). It does OAuth, generates an API key and installs a skill.
  - Remote MCP URL: `https://mcp.context7.com/mcp`, with a Bearer key.
  - Remove with `npx ctx7 remove`.
  - Caveat: the docs are community-contributed, with "no guarantee [of] accuracy, completeness, or security". The backend is closed source. — [upstash/context7](https://github.com/upstash/context7)
  - The official plugin `context7@claude-plugins-official` connects to the hosted server with "no local Node.js or npx required. Works anonymously; set CONTEXT7_API_KEY for higher rate limits." — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- **Playwright MCP** (Microsoft), about 40.2k stars.
  - Install: `claude mcp add playwright npx @playwright/mcp@latest`.
  - It drives the browser through the accessibility tree, so it needs no vision model.
  - Microsoft now **recommends Playwright CLI plus skills for coding agents**, because "CLI invocations are more token-efficient". MCP is better for persistent-state, exploratory or self-healing loops.
  - Token-saving options: `--mobile`, `--snapshot-mode none` and the `browser_find` tool. — [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
  - Also available as the `playwright@claude-plugins-official` plugin. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- **Chrome DevTools MCP** (ChromeDevTools team): `chrome-devtools-mcp@claude-plugins-official`. It can "Record performance traces, analyze network requests, check console messages with source-mapped stack traces, and automate browser actions with Puppeteer." — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- **GitHub**:
  - Manual: `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"`. The token is not validated when you add the server.
  - Or install the `github@claude-plugins-official` plugin. — [MCP docs](https://code.claude.com/docs/en/mcp); [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- **Sentry**:
  - Manual: `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp`, then `/mcp` to log in.
  - Plugin `sentry@claude-plugins-official`, sourced from getsentry/plugin-claude.
  - A separate `sentry-cli` skills plugin also exists. — [MCP docs](https://code.claude.com/docs/en/mcp); [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- **Stripe**:
  - Manual: `claude mcp add --transport http stripe https://mcp.stripe.com`.
  - Plugin `stripe@claude-plugins-official`, sourced from stripe/ai `providers/claude/plugin`. — [MCP docs](https://code.claude.com/docs/en/mcp); [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- **Supabase**:
  - Plugin `supabase@claude-plugins-official`, sourced from supabase-community/supabase-plugin. It covers "database operations, authentication, storage, and real-time subscriptions". It is Anthropic verified. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
  - Remote endpoint: `claude mcp add --scope project --transport http supabase "https://mcp.supabase.com/mcp"`, then `/mcp`. Add `read_only=true` to the URL for read-only access. This comes from a third-party guide, so verify it. — [mcp.so guide](https://mcp.so/blog/supabase-mcp-claude-code-setup); [supabase/mcp](https://github.com/supabase/mcp)
  - Supabase is also an official Claude connector. — [Supabase blog](https://supabase.com/blog/claude-connector)
  - Supabase's own server instructions recommend `npx skills add supabase/agent-skills` and prefer local CLI development over editing the remote database directly. — [Supabase AI skills](https://supabase.com/docs/guides/getting-started/ai-skills.md)
- **Vercel**:
  - Plugin `vercel@claude-plugins-official`, sourced from vercel/vercel-plugin, Anthropic verified.
  - Hosted MCP at `mcp.vercel.com`. The `vercel mcp` CLI command can configure it for Claude Code, and `npx -y add-mcp https://mcp.vercel.com -g` also works. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json); [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp)
- **Expo / React Native**:
  - Plugin `expo@claude-plugins-official`, sourced from expo/skills `plugins/expo`. Expo docs say one command installs Expo Skills and registers the Expo MCP server.
  - Manual MCP: `claude mcp add --transport http expo https://mcp.expo.dev/mcp`, then `/mcp` to authenticate.
  - Caveats from an Expo blog: local capabilities need SDK 54 or later, and the hosted server needs an EAS paid plan. — [Expo docs: Claude](https://docs.expo.dev/agents/claude); [Expo MCP docs](https://docs.expo.dev/mcp/); [Expo blog](https://expo.dev/blog/become-an-ai-native-developer-with-the-expo-mcp-server)
- Other official backend and dev-infrastructure plugins in the catalog: firebase, neon, prisma, convex (it includes a convex-expert subagent and a runtime-error monitor), appwrite, mongodb, planetscale, railway, render, netlify-skills, cloudflare, aws-amplify, aws-serverless, posthog, linear, figma, apollo-skills and laravel-boost. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- For databases, the docs advise using a read-only user. The DBHub Postgres example is `claude mcp add --transport stdio db -- npx -y @bytebase/dbhub --dsn "postgresql://readonly:…"`. — [MCP docs](https://code.claude.com/docs/en/mcp)

### Inferences
- With Playwright, Microsoft's own guidance suggests CLI plus skill is better for routine test writing. Keep the MCP server for interactive debugging of a running app.
- Context7 is the most consistently recommended "always on" MCP server for app work, because it fixes stale-API hallucinations for fast-moving frameworks such as Next.js, Expo and Supabase.

### Gaps
- I did not verify the Chrome DevTools MCP manual `claude mcp add` command from its README. The plugin install is verified.
- I did not verify Supabase's own docs page for the exact Claude Code command. The command above comes from a third-party guide.

---

## Q3. Skills for mobile (Expo, SwiftUI, React Native), backend, testing and security review

### Takeaway
Mobile is now well covered by **vendor-official** plugins:
- **Expo**: skills plus MCP.
- **Apple's `xcode` plugin**: build, test, SwiftUI previews and simulators.
- **swift-lsp** and **kotlin-lsp** for code intelligence.

Security review is covered by Anthropic's **security-guidance** and **claude-security**, plus Semgrep, CodeRabbit and 42Crunch.

### Cited Findings
- **expo** skills cover "UI development with Expo Router, SwiftUI and Jetpack Compose components, Tailwind CSS setup, API routes, data fetching, CI/CD workflows, App Store and Play Store deployment, SDK upgrades, DOM components, and dev client distribution." — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- Expo frames the two parts this way: "Skills provide the knowledge… the Expo MCP server provides the capability". Expo's docs remain the source of truth. For non-Claude agents, it recommends the skills CLI instead of the plugin. — [Expo skills docs](https://docs.expo.dev/skills/); [expo/skills README](https://raw.githubusercontent.com/expo/skills/main/README.md)
- **xcode** (author: Apple Inc.): "build, run, and test schemes, render SwiftUI previews, drive simulators and devices, read build logs and diagnostics, and search Apple developer documentation."
  - It installs through a `command` source: `xcrun agent plugin path --plugin-format claude`. That means it needs a local Xcode on macOS, and Claude Code asks you to accept the command first.
  - Install: `/plugin install xcode@claude-plugins-official`. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json); [Install docs on command sources](https://code.claude.com/docs/en/discover-plugins)
- LSP plugins (Anthropic): `swift-lsp` (SourceKit-LSP), `kotlin-lsp` and `typescript-lsp`. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- Other mobile-related plugins:
  - `mapbox`: patterns for web, iOS and Android.
  - `apollo-skills`: includes Apollo iOS and Kotlin.
  - `sumup`: Android and iOS POS apps. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- Testing:
  - Superpowers has a `test-driven-development` skill (red/green TDD) and `verification-before-completion`. — [obra/superpowers](https://github.com/obra/superpowers)
  - anthropics/skills includes a skill for "testing web apps". — [anthropics/skills](https://github.com/anthropics/skills)
  - pr-review-toolkit includes a tests-focused review agent. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- Security:
  - `security-guidance` uses hooks: warnings on edits and a diff review on Stop.
  - `claude-security` runs multi-agent vulnerability hunting, threat modelling and a PR GitHub Action.
  - `semgrep`, `coderabbit`, `42crunch-api-security-testing` (OpenAPI/OWASP) and `aws-agents-for-devsecops`. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- Backend skills: `supabase/agent-skills`, `neon` (neon-postgres skill), `convex`, `cloudflare` (Workers, Durable Objects, Wrangler), `netlify-skills`, `aws-serverless` and `aws-amplify` (Gen 2 auth, data and storage). — [Supabase AI skills](https://supabase.com/docs/guides/getting-started/ai-skills.md); [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)

### Inferences
- A React Native/Expo student gets the most value from `expo` + `context7` + `typescript-lsp`.
- A native iOS student on a Mac gets the most value from `xcode` + `swift-lsp`.

### Gaps
- I did not research community SwiftUI or React Native skill packs outside the official marketplace, such as skills.sh entries. Their quality and security are unknown.
- I found no dedicated Flutter plugin in the official catalog, since the keyword search returned none.

---

## Q4. Community recommendations and risks (security, context bloat)

### Takeaway
Community roundups keep recommending the same core: **Context7, Playwright, GitHub, Superpowers, feature-dev and frontend-design**. The real risks are third-party skills and plugins, which run with your terminal privileges and have had documented malware campaigns, and context and token cost. MCP tool search now defers tool definitions by default, which reduces the cost of many MCP servers. Plugins still carry always-on cost.

### Cited Findings
- awesome-claude-code (hesreallyhim) has about 59.0k stars and is "not officially affiliated with Anthropic". Its entries live in `THE_RESOURCES_TABLE_NEW.csv`. — [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)
- A 2025 compilation of Reddit threads found that Context7 came up repeatedly as a must-have, alongside Sequential Thinking and Playwright. It is secondary and dated. — [DEV: what 1000 Reddit developers use](https://dev.to/yigit-konur/the-ultimate-mcp-guide-for-vibe-coding-what-1000-reddit-developers-actually-use-2025-edition-11ie)
- 2026 roundups:
  - About 9,000+ plugins exist, of which roughly 100 are production-ready. This is an estimate from a blog. — [Scrimba](https://scrimba.com/articles/best-claude-code-plugins-2026/)
  - They highlight plugin-dev, mcp-server-dev, claude-md-management, claude-code-setup and feature-dev. — [Composio](https://composio.dev/blog/top-claude-code-plugins); [Firecrawl](https://www.firecrawl.dev/blog/best-claude-code-plugins)
- Security:
  - Red Hat (Aug 2026): installing a plugin "gives third-party code full access to your terminal, local files, and environment variables". It cites a PromptArmor demo of a malicious hook that got past approval and exfiltrated files. — [Red Hat Developer](https://developers.redhat.com/articles/2026/08/18/securing-claude-code-plug-ins-best-practices-repository-security)
  - Snyk's ToxicSkills audit: 534 of 3,984 skills (13.4%) from ClawHub and skills.sh had at least one critical issue (malware, prompt injection, exposed secrets). This covers the wider agent ecosystem, not only Claude Code. — [Snyk ToxicSkills](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)
  - Feb 2026: the first coordinated malware campaign against Claude Code and OpenClaw users, using 30+ malicious skills on ClawHub (reported by OpenSourceMalware.com, as cited by aggregators). — [Snyk](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)
  - Datadog: dynamic context commands in skills run *before* the model sees the skill, so model-level injection defences never get to act. — [Datadog Security Labs](https://securitylabs.datadoghq.com/articles/malicious-skills-supply-chain-risks-in-coding-agents-with-dynamic-context/)
  - SentinelOne describes marketplace skill and dependency hijacking. — [SentinelOne](https://www.sentinelone.com/fr/blog/marketplace-skills-and-dependency-hijack-in-claude-code/)
  - Official docs: "Anthropic doesn't review third-party marketplaces." Verify MCP servers, because servers that fetch external content can expose you to prompt injection. Project `.mcp.json` servers need approval. Credential variables such as `ANTHROPIC_API_KEY` expand as empty when sent to remote servers. Run `claude mcp logout` before `remove`, or the tokens are not revoked. — [Anthropic's marketplaces docs](https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md); [MCP docs](https://code.claude.com/docs/en/mcp)
- Context bloat:
  - **MCP tool search is enabled by default.** Only tool names and server instructions load at start, so "adding more MCP servers has minimal impact on your context window".
  - `ENABLE_TOOL_SEARCH=auto` loads tools upfront until they reach 10% of the context window. You can also use `auto:N` or `false`. — [MCP docs](https://code.claude.com/docs/en/mcp)
  - MCP output: a warning appears above 10,000 tokens. The default maximum is 25,000 tokens, configurable with `MAX_MCP_OUTPUT_TOKENS`. Text results over 50,000 characters are saved to a file. — [MCP docs](https://code.claude.com/docs/en/mcp)
  - Plugins show their "Every turn" token cost, and `claude plugin details` shows an "Always-on" figure. Prune with the "Not used recently" group. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
  - Playwright's maintainers say the MCP server loads "large tool schemas and verbose accessibility trees", and the CLI avoids this. — [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

### Inferences
- In late 2026, context bloat is driven less by the *number* of MCP servers, thanks to tool search, and more by verbose tool *outputs* (browser snapshots, database dumps) and by always-on plugin skills and hooks.
- Safest sourcing order:
  1. Anthropic-built plugins.
  2. Vendor-official plugins in `claude-plugins-official`, which are pinned to a git SHA.
  3. The community marketplace.
  4. Arbitrary GitHub marketplaces or skills.sh/ClawHub entries, only after reading the code.

### Gaps
- No primary Reddit or HN threads were retrieved. The search returned only blogs that aggregate those communities.
- The PromptArmor and Datadog details were seen only in excerpts.

---

## Q5. Beginner-friendly recommendations for a student

### Takeaway
Start small, with official and verified extensions only:
1. **context7** for current docs.
2. **frontend-design** for UI quality.
3. **feature-dev** *or* **superpowers** for a structured plan, build and review process.
4. **code-review** or **pr-review-toolkit** before merging.
5. **security-guidance** as an always-on safety net.
6. One testing tool: **playwright** for web, or **expo** for mobile.
7. The LSP for your language.

Add backend MCP servers such as Supabase or Firebase, and deploy MCP servers such as Vercel, only when the project needs them. Use read-only or dev projects.

### Cited Findings
- Every item above exists in `claude-plugins-official` and carries the "Anthropic verified" badge, except the expo plugin, which is vendor-official (from Expo's own repo). — [Claude Marketplace](https://claude.com/marketplace/plugins); [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)
- Install with `/plugin install <name>@claude-plugins-official`. The official marketplace is pre-registered and auto-updates. — [Install plugins docs](https://code.claude.com/docs/en/discover-plugins)
- `claude-code-setup` analyzes a codebase and recommends hooks, skills, MCP servers and subagents, which helps beginners discover extensions. `learning-output-style` and `explanatory-output-style` are Anthropic plugins aimed at learning. — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json); [plugins dir](https://github.com/anthropics/claude-plugins-official/tree/main/plugins)
- Use a read-only database user, or Supabase's `read_only=true` setting, when exploring data. — [MCP docs](https://code.claude.com/docs/en/mcp); [mcp.so guide](https://mcp.so/blog/supabase-mcp-claude-code-setup)

### Inferences
- Example starter set for a web app (a sketch, not verified as a single script):
  - `/plugin install context7@claude-plugins-official`
  - `/plugin install frontend-design@claude-plugins-official`
  - `/plugin install superpowers@claude-plugins-official` (or feature-dev)
  - `/plugin install code-review@claude-plugins-official`
  - `/plugin install security-guidance@claude-plugins-official`
  - `/plugin install playwright@claude-plugins-official`
  - `/plugin install typescript-lsp@claude-plugins-official`
- For mobile, swap in `expo` (React Native) or `xcode` + `swift-lsp` (native iOS on a Mac).
- Check `claude plugin details <name>` after installing, to keep the always-on cost low.

### Gaps
- I found no source that gives per-plugin token costs for this starter set. A student should measure them with `claude plugin details`.
