# Claude Code extensions for game development (plugins, skills, MCP servers), state as of late Nov 2026

Method note: popularity signals (stars and last push date) come from GitHub search API results pulled on 2026-11-28 via `gh api search/repositories`. Install commands come from each repo's README (raw.githubusercontent.com, HEAD branch, fetched 2026-11-28) unless marked otherwise. READMEs are self-descriptions, so feature and tool counts are the authors' own claims. "Stale" = no push in more than 6 months (before about 2026-05). WebFetch could not reach dev.to, vivecuervo7.github.io or the olioapps netlify blog from this sandbox, so tips from those posts rely on search-result summaries only.

## Which MCP servers integrate with game engines (Unity, Godot, Unreal, Blender, Roblox, others)?

### Takeaway
Every major engine now has at least one mature MCP bridge that Claude Code can drive. The clear leaders are CoplayDev "MCP for Unity" (about 16.3k stars, MIT, free), IvanMurzak Unity-MCP (about 4.7k), Coding-Solo godot-mcp (about 6.8k but last push Apr 2026), hi-godot/godot-ai (about 3.7k, very active), ChiR24 "EngineWire" for Unreal (about 1.1k, on Fab) and ahujasid "MCP for Blender" (about 36k, the most-starred game-adjacent MCP). Unity and Roblox now also ship first-party MCP servers, and Roblox has deprecated its old open-source one in favour of the built-in server.

### Cited Findings

**Unity**
- **MCP for Unity** (CoplayDev/unity-mcp; README says "sponsored and maintained by Aura"): about 16,251 stars, last push 2026-11-17. Claims "50 focused MCP tool entrypoints": create scenes and GameObjects, edit C# scripts, manage assets, run tests, profile and build. MIT and free. Requires Unity 2021.3 LTS to 6.x and Python 3.10+ via uv. Install: Unity Package Manager, then Add from git URL `https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main` (or `openupm add com.coplaydev.unity-mcp`), then `Window → MCP for Unity → Configure All Detected Clients`. Latest releases are v10.3.0 (2026-10-04) and v10.2.0 (2026-09-01). It supports multi-instance routing and tool groups (vfx, animation, ui, testing). — [GitHub CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)
- **AI Game Developer / Unity-MCP** (IvanMurzak/Unity-MCP): about 4,715 stars, pushed 2026-11-28. Bundles "AI Skills, MCP Tools, and CLI for Unity Engine", and the description promises a full AI develop-and-test loop that also connects to the running game. Install: download `AI-Game-Dev-Installer.unitypackage` from Releases and import it, or `openupm add com.ivanmurzak.unity.mcp`. Apache-2.0, "free for game development, commercial games included". — [GitHub IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP)
- **MCP Unity** (CoderGamester/mcp-unity): about 2,019 stars, pushed 2026-10-11. MIT, Node.js server. Install via Unity Package Manager (git URL). Tools include `add_package` and the `unity://packages` resource. — [GitHub CoderGamester/mcp-unity](https://github.com/CoderGamester/mcp-unity)
- **hatayama/unity-cli-loop** ("Let AI Drive Unity, from Editor to Play Mode"): about 606 stars, pushed 2026-11-28. — [GitHub search](https://github.com/hatayama/unity-cli-loop)
- **Glade MCP** (Glade-tool/glade-mcp): about 200 stars. Connects any MCP client to Unity or Godot and claims "275+ granular" tools. — [GitHub](https://github.com/Glade-tool/glade-mcp)
- **Unity official MCP server**: ships inside Unity's AI Assistant package (`com.unity.ai.assistant`). It needs Unity 6 (6000.0)+, a Unity subscription and a project connected to Unity Cloud, but does not consume Unity AI credits. A relay binary installed under `~/.unity/relay/` runs as the stdio MCP server, and Claude Code is listed as a client. Open beta was announced 2026-05-11. "AI Gateway" lets studios route their own Claude or other model subscriptions into the Editor; it is included in Pro/Enterprise/Industry, with a free trial on Personal. — [Unity blog: Unity AI MCP how to get started](https://unity.com/blog/unity-ai-mcp-how-to-get-started); [Unity docs: Unity MCP overview (AI Assistant 2.4)](https://docs.unity3d.com/Packages/com.unity.ai.assistant@2.4/manual/integration/unity-mcp-overview.html)
- A Unity Discussions thread, "Tips and tricks for using Claude Code & Codex with the Unity CLI", reportedly recommends installing the official Unity plugin for Claude Code. This comes from a search summary and was not verified in full. — [Unity Discussions](https://discussions.unity.com/t/tips-and-tricks-for-using-claude-code-codex-with-the-unity-cli/1740182)
- **takashicompany/playcaller**: about 5 stars. A Unity MCP that lets AI verify work by performing tap, drag and flick in play mode (a niche playtesting tool). — [GitHub](https://github.com/takashicompany/playcaller)

**Godot**
- **Godot MCP** (Coding-Solo/godot-mcp): about 6,801 stars but last push 2026-04-16, so it is drifting stale. It launches the editor, runs projects and captures debug output. MIT. Install: `claude mcp add godot -- npx @coding-solo/godot-mcp`; optionally add `-e GODOT_PATH=/path/to/godot -e DEBUG=true`. — [GitHub Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp)
- **Godot AI** (hi-godot/godot-ai): about 3,738 stars, pushed 2026-11-28, CI and codecov badges. "Production-grade MCP server", MIT. Requires Godot 4.7+ and uv. Install: add-on from the Godot AssetLib (or a GitHub release into `addons/godot_ai/`), enable it in Project Settings → Plugins, then press **Configure** for Claude Code in the Godot AI dock. The dock configures 26 clients. Caveat from the README: in v4, clients connect via `godot-ai attach` over stdio, so "a bare `http://127.0.0.1:8000/mcp` entry cannot authenticate". Never extract a new version over the existing addon folder; use the Update button. — [GitHub hi-godot/godot-ai](https://github.com/hi-godot/godot-ai)
- **Godot MCP Pro** (youichi-uda/godot-mcp-pro): about 651 stars, pushed 2026-11-26. Claims 162 to 190 tools (scene, animation, 3D, physics, particles, audio, shader, input). **Paid**: the public repo contains only the free addon, and the Node.js MCP server is a one-time purchase on itch.io or Buy Me a Coffee. Proprietary license. Its own comparison table lists the alternatives "GDAI MCP ($19)", tomyud1, Dokujaa, Coding-Solo, ee0pdt and bradypp. It has a showcase of 7 Claude-Code-built games. — [GitHub youichi-uda/godot-mcp-pro](https://github.com/youichi-uda/godot-mcp-pro)
- **Godot-MCP-Native** (yurineko73): about 883 stars, pushed 2026-08-03. MCP server implemented natively in Godot, no dependencies, Chinese-first docs. — [GitHub](https://github.com/yurineko73/Godot-MCP-Native)
- **ee0pdt/Godot-MCP**: about 624 stars, last push 2025-03-19, so **unmaintained**. DaxianLee/godot-mcp: about 558 stars, last push 2026-01-14, stale. — [GitHub ee0pdt](https://github.com/ee0pdt/Godot-MCP); [GitHub DaxianLee](https://github.com/DaxianLee/godot-mcp)

**Unreal Engine**
- **EngineWire** (ChiR24/Unreal_mcp; npm package `unreal-engine-mcp-server`): about 1,066 stars, pushed 2026-11-28, MIT. Supports UE 5.0 to 5.8. Stable 0.6.0 is on Fab; install from the Fab Library ("Install to Engine", no compiler needed) or build from source. The plugin hosts a native MCP server on port 3000. Claude Code: `claude mcp add --transport http unreal-engine http://127.0.0.1:3000/mcp --header "X-MCP-Capability-Token: <token>"`, or `npx unreal-engine-mcp-server@beta init claude --project <path>`. Caveat: "Fab's 0.6.0 build ships with [the native server] off", so it must be enabled followed by an editor restart. — [GitHub ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp)
- **UnrealClaude** (Natfii/UnrealClaude): about 1,064 stars, last push 2026-06-26. Embeds the Claude Code CLI as a chat panel inside the UE **5.7** editor and also runs an MCP server with 20+ tools (actors, Blueprints, levels, materials, input) plus dynamic UE 5.7 API docs context. Win64, Linux and macOS (Apple Silicon). Install: `git clone --recurse-submodules https://github.com/Natfii/UnrealClaude.git` into the project's Plugins folder. README caveat: Blueprint editing has "Few bugs still, don't rely on fully". MIT. — [GitHub Natfii/UnrealClaude](https://github.com/Natfii/UnrealClaude)
- **chongdashu/unreal-mcp**: about 2,126 stars, but last push 2025-04-22 and a README marked "EXPERIMENTAL", so it is **unmaintained**. — [GitHub chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp)
- **flopperam/unreal-engine-mcp**: about 1,120 stars, last push 2026-06-26. Its description says "This MCP is now owned by Aura", which points users to a commercial agent. — [GitHub](https://github.com/flopperam/unreal-engine-mcp)
- **VibeUE** (kevinpbuckley): about 844 stars, pushed 2026-11-26, "Unreal Engine Vibe Coding tool". **UnrealGenAISupport** (prajwalshettydev): about 689 stars, last push 2026-04-28. — [GitHub VibeUE](https://github.com/kevinpbuckley/VibeUE); [GitHub UnrealGenAISupport](https://github.com/prajwalshettydev/UnrealGenAISupport)

**Blender (3D assets)**
- **MCP for Blender** (ahujasid/mcp-for-blender, formerly `blender-mcp`): about 36,119 stars, pushed 2026-11-28, MIT. Third-party, not affiliated with the Blender Foundation. The PyPI package was renamed to `mcp-for-blender`, and old `uvx blender-mcp` configs keep working. Install: `uvx mcp-for-blender setup`, or manually `claude mcp add blender uvx mcp-for-blender` plus `uvx mcp-for-blender install-addon`. README caveats: install uv with the official installer, "not `pip install uv`". GUI-launched clients may hit `spawn uvx ENOENT`. Windows Smart App Control blocks the unsigned launcher (OS error 4551). — [GitHub ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)
- **Blender Agent Skills** (EL4CTEO/blender-skills): about 3,026 stars, pushed 2026-11-27. "28 tested Blender skills" for Blender 5.3 workflows, MIT. Claude Code plugin install: `/plugin marketplace add EL4CTEO/blender-skills`, then `/plugin install blender-agent-skills@blender-agent-skills`. — [GitHub EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)
- **arjun988/blender-skills**: about 5,287 stars, pushed 2026-11-06, "94 specialist Blender skills… MCP-powered production pipeline". **scenario-labs/blender-plugin**: about 1,086 stars, provides AI images, video, 3D and PBR materials in the viewport plus a local MCP server. Others: blendrelay-mcp (46 stars), meshwire (34). — [GitHub arjun988](https://github.com/arjun988/blender-skills); [GitHub scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin)
- **agmmnn/awesome-blender** (about 7,781 stars) is a curated list that includes AI and MCP tools. — [GitHub](https://github.com/agmmnn/awesome-blender)

**Roblox**
- **Roblox Studio built-in MCP server**: Roblox's official docs say Studio has a built-in MCP server, with quick-connect for Claude Code, Claude Desktop, Codex CLI, Cursor, Gemini CLI, VS Code and Antigravity. Enable it via Assistant → Manage MCP Servers → "Enable Studio as MCP server". Tools include `execute_luau` (Edit/Client/Server datamodel) and `generate_procedural_model`. Security warning: clients can read and modify open places. — [Roblox Creator Docs: Studio MCP](https://create.roblox.com/docs/studio/mcp)
- **Roblox/studio-rust-mcp-server** (about 505 stars, last push 2026-04-03) is **deprecated**: "no longer being actively developed… shifted… to the built-in MCP Server". The old Claude Code command was `claude mcp add --transport stdio Roblox_Studio -- '<path>/rbx-studio-mcp' --stdio`. — [GitHub Roblox/studio-rust-mcp-server](https://github.com/Roblox/studio-rust-mcp-server)
- Community options: boshyxd/robloxstudio-mcp (about 502 stars, last push 2026-06-06) and Chrrxs/robloxstudio-mcp (about 395 stars, pushed 2026-11-26; covers runtime debugging, playtest control, screenshots and input, and multiplayer testing). — [GitHub boshyxd](https://github.com/boshyxd/robloxstudio-mcp); [GitHub Chrrxs](https://github.com/Chrrxs/robloxstudio-mcp)

**Other engines**
- Bevy: natepiano/bevy_brp (82 stars, active) provides MCP tools over the Bevy Remote Protocol. dark-incorporated/bevy_fairy (31) is an agentic debugger for Bevy games. — [GitHub bevy_brp](https://github.com/natepiano/bevy_brp); [GitHub bevy_fairy](https://github.com/dark-incorporated/bevy_fairy)
- Defold: Fulviuus/defold-mcp (21 stars) and zrnge/defold-mcp (12) are small projects. A Defold forum thread titled "Claude Code + Defold: immediate success" notes Defold's text-based assets suit AI tools. — [GitHub Fulviuus/defold-mcp](https://github.com/Fulviuus/defold-mcp); [Defold forum](https://forum.defold.com/t/claude-code-defold-immediate-success/82544)
- Babylon.js: only tiny MCP servers (davidvanstory/babylonjs-mcp 9 stars, stale 2025-07; apowers313/babylonjs-inspector-mcp 0). — [GitHub search results](https://github.com/davidvanstory/babylonjs-mcp)
- GB Studio: eoinjordan/gb-studio-agent (25) and gbs-toolkit/claude-gbs-plugin (2). — [GitHub](https://github.com/eoinjordan/gb-studio-agent)
- Multi-engine desktop apps: genex-games/genex-desktop (about 916 stars) is an "Open-source desktop app for AI-native game dev" for Unreal, Unity, Godot, Roblox and Three.js. — [GitHub](https://github.com/genex-games/genex-desktop)
- Unity itself publishes an explainer, "MCP servers in game development explained". — [Unity blog](https://unity.com/blog/mcp-servers-game-development)

### Inferences
- Default picks for Claude Code: Unity → CoplayDev MCP for Unity (free, most adopted) or Unity's official MCP if already on Unity 6 with a subscription. Godot → hi-godot/godot-ai (active, Godot 4.7+), with Coding-Solo as the simple npx fallback. Unreal → EngineWire (Fab, UE 5.0 to 5.8). Blender → ahujasid MCP for Blender. Roblox → the built-in Studio MCP.
- Consolidation trend: Aura now sponsors or owns CoplayDev unity-mcp and flopperam's Unreal MCP. Roblox and ElevenLabs deprecated their local servers in favour of built-in or hosted ones. Unity went first-party.

### Gaps
- No official Epic (Unreal) or Godot Foundation MCP server turned up in these searches.
- Tool counts are self-reported; no independent benchmark compared Unity or Godot MCPs.
- I could not verify the Unity "official plugin for Claude Code" claim beyond a search summary.

## Which skills/plugins help with web games (Phaser, Three.js, PixiJS, Babylon.js, canvas, game loops, physics)?

### Takeaway
Phaser and PixiJS now ship **official** agent skills. Phaser's are in the main repo's `skills/` folder, including a v3→v4 migration skill. PixiJS has `pixijs/pixijs-skills`. For Three.js the strongest community packs are majidmanzarpour/threejs-game-skills (about 3.2k stars) and scottstts' graphics skills. The cross-engine router pack gamedev-skills/awesome-gamedev-agent-skills (about 11.9k stars) covers Phaser, PixiJS, three.js and 9 other engines.

### Cited Findings
- **Phaser official skills** (phaserjs/phaser, about 40.8k stars, pushed 2026-08-21): the README says the repo "includes a comprehensive set of AI agent skills (skills/)" covering scenes, physics, input, animations, tilemaps, tweens, particles and cameras, plus a dedicated `skills/v3-to-v4-migration/SKILL.md`. Third-party directories list it as installable with `npx skills add phaserjs/phaser`, but they disagree on the count (28 vs 8 skills). — [Phaser README](https://github.com/phaserjs/phaser); [claudemarketplaces listing](https://claudemarketplaces.com/skills/phaserjs/phaser); [claudeskills.info](https://claudeskills.info/ja/skills/phaserjs/phaser/)
- Community Phaser options: a Phaser 4 toolkit plugin with subagents and hooks (yakoub-ai-phaser4-gamedev), chongdashu's phaser-gamedev skill from the phaserjs-oakwoods and tinyswords tutorial repos, and onmax/nuxt-skills `phaser-best-practices`. — [claudepluginhub](https://claudepluginhub.com/plugins/yakoub-ai-phaser4-gamedev); [chongdashu phaserjs-oakwoods README](https://cdn.jsdelivr.net/gh/chongdashu/phaserjs-oakwoods@main/README.md); [tessl registry](https://tessl.io/registry/skills/github/onmax/nuxt-skills/phaser-best-practices/review)
- **PixiJS official skills** (pixijs/pixijs-skills): about 391 stars, pushed 2026-11-12. Covers PixiJS v8 and PixiJS 3D (`@pixi/3d`): Application setup, scene graph, sprites, graphics and more. Install: `npx skills add https://github.com/pixijs/pixijs-skills`, or in Claude Code `/plugin marketplace add pixijs/pixijs-skills`. — [GitHub pixijs/pixijs-skills](https://github.com/pixijs/pixijs-skills)
- **Three.js Game Skills** (majidmanzarpour/threejs-game-skills): about 3,174 stars, pushed 2026-11-27. A pack of 10 skills routed by `threejs-game-director` (gameplay, graphics, "AAA VFX", UI, asset generation, audio, debugging, release verification). It bundles a Vite + TypeScript + Three.js scaffold and a VFX starter kit. Generated games ship "deterministic test hooks, a seeded RNG" and Playwright checks. Claude Code install: `npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y`. Five playable demos are on Netlify. — [GitHub majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills)
- **scottstts/Threejs-Awesome-Graphics-Agent-Skills**: about 1,048 stars, pushed 2026-11-27, "three.js agent skills for producing awesome graphics for scenes and games". **viettranx/3dviz-pro-max** (about 1,531) turns an idea into a Three.js or Blender scene. — [GitHub scottstts](https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills); [GitHub viettranx](https://github.com/viettranx/3dviz-pro-max)
- **awesome-gamedev-agent-skills** (gamedev-skills org): about 11,904 stars, pushed 2026-11-12, Apache-2.0. 79 skills plus a router across 12 engines (Godot, Unity, Unreal, Ebitengine, Phaser, PixiJS, three.js, Bevy, pygame, LÖVE, Defold, Roblox), with an art-direction and asset workflow. It claims pinning to Godot 4.7.2, Unity 6.3 LTS, Unreal 5.8, Phaser 4.2.1 and three.js r187 (checked 2026-11-11), and 98.7% correct-skill routing over 366 blind prompts (self-reported eval). Install: `npx skills add gamedev-skills/awesome-gamedev-agent-skills`. Caveat: the README carries paid sponsor slots (e.g. an API reseller). — [GitHub gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
- **Godogen** (htdt/godogen): about 7,442 stars, pushed 2026-11-21. Two skills. `engine-guide` covers Godot (C#/GDScript), Bevy, Babylon.js, three.js and HTML: choosing an engine, a project sketch, headless capture to screenshots and video, and "the traps that fail without an error". `asset-gen` covers images and sprites via GPT-Image, textured, rigged and animated 3D, SFX and voice, free on an NVIDIA GPU via godogen_assets, plus Blender. Install: `npx skills add htdt/godogen`. Paid generation needs `OPENAI_API_KEY`, `XAI_API_KEY`, `GEMINI_API_KEY` or `TRIPO_API_KEY`. — [GitHub htdt/godogen](https://github.com/htdt/godogen)
- **OpenGame** (nexu-io/opengame): about 2,801 stars, Apache-2.0. A "Super Game Agent" with 25 playable templates, aimed at remixing and re-styling mini-games across 22 agents. Skill install: `npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame`. Needs Node 22.18+. — [GitHub nexu-io/opengame](https://github.com/nexu-io/opengame)
- **jammyfu/open-game-skills** (26 stars): skills for game feel, combat, camera and engine adapters. **Curiosity-Ai-BV/Babylonjs-Skill** (23 stars) is the only Babylon.js skill found, and it is small. — [GitHub open-game-skills](https://github.com/jammyfu/open-game-skills); [GitHub Babylonjs-Skill](https://github.com/Curiosity-Ai-BV/Babylonjs-Skill)
- A "develop-web-game" skill, originally from OpenAI's Codex curated skills and mirrored in davila7/claude-code-templates for Claude Code, prescribes a loop: small changes, deterministic time stepping, a live-browser test and a console-error check. — [playbooks.com develop-web-game](https://playbooks.com/skills/davila7/claude-code-templates/develop-web-game); [OpenAI Codex use case: browser games](https://developers.openai.com/codex/use-cases/browser-games)
- **op7418/guizang-game-skill** (about 529 stars) builds playable 3D action browser games (Chinese-first). — [GitHub](https://github.com/op7418/guizang-game-skill)

### Inferences
- For web games in Claude Code, a strong stack is the official Phaser or PixiJS skills, or threejs-game-skills for 3D, plus Playwright MCP for automated playtesting.
- Babylon.js is clearly under-served compared with three.js.

### Gaps
- I could not confirm the exact current count of Phaser's official skills, or an official `claude plugin` marketplace entry for Phaser.
- I found no dedicated physics-engine skills (Rapier, Matter.js, cannon-es) as standalone packs; they appear bundled inside the larger packs.

## Tools for game assets: sprite/image generation, audio, 3D models

### Takeaway
Asset tooling is the fastest-growing category. Scenario's skills plus hosted MCP (about 4.2k stars) cover images, video, audio, textures, skyboxes and 3D. Aseprite-driving MCPs and plugins handle pixel art, sprite-gen and SpriteCast generate animated sprite atlases, and Blender MCP, Meshy MCP or Tripo cover 3D. For audio, ElevenLabs moved to a hosted MCP. Most generators need paid API keys.

### Cited Findings
- **Scenario Agent Skills plus MCP** (scenario-labs/skills): about 4,192 stars, pushed 2026-11-27, MIT. Covers images, video, audio, textures, skyboxes, 3D assets and custom-trained models, with engine and DCC sub-skills for Unity, Unreal, Godot, Roblox Studio, Blender and Maya. Install: `npx skills add scenario-labs/skills`, plus the hosted MCP `claude mcp add --transport http scenario https://mcp.scenario.com/mcp` (OAuth or API key). It is a commercial, credit-based service. — [GitHub scenario-labs/skills](https://github.com/scenario-labs/skills)
- **Aseprite AI Artist** (with-pebbly/aseprite-ai-artist): about 758 stars, pushed 2026-11-24. An MCP server plus skills that paint in the live Aseprite window, with each step one Ctrl+Z. Install: `npx @pebbly/aseprite-ai-artist install-extension`, then in Claude Code `/plugin marketplace add with-pebbly/aseprite-ai-artist` and `/plugin install aseprite@aseprite-ai-artist`. Diagnostics: `npx @pebbly/aseprite-ai-artist doctor`. Requires an Aseprite licence. — [GitHub with-pebbly/aseprite-ai-artist](https://github.com/with-pebbly/aseprite-ai-artist)
- **Aseprite Pixel Art Plugin** (willibrandon/pixel-plugin, powered by willibrandon/pixel-mcp): about 436 and 163 stars, last pushes 2025-10-19 and 2025-10-18, so **stale**. Install is by git clone. — [GitHub pixel-plugin](https://github.com/willibrandon/pixel-plugin); [GitHub pixel-mcp](https://github.com/willibrandon/pixel-mcp)
- **sprite-gen** (aldegad/sprite-gen): about 4,355 stars, pushed 2026-11-27. "One drawing in. Game-ready sprites out": a component-row atlas pipeline with identity locking and chroma cleanup, plus video→transparent loops (needs ffmpeg and a Grok/xAI key). It is a Codex/Claude skill plus a Python CLI (`pip install -e .`). Inspired by the Apache-2.0 `hatch-pet` skill. — [GitHub aldegad/sprite-gen](https://github.com/aldegad/sprite-gen)
- **SpriteCast** (Sunghwan0112/spritecast): about 561 stars, pushed 2026-11-28. A Claude Code plugin for 2D sprites at the game's camera angle (isometric or side-scroller), 8-direction walks, actions, pixel art, shadows and props. It uses its own 3D mannequin so Tripo isn't required. Install: `/plugin marketplace add Sunghwan0112/spritecast`, then `/plugin install spritecast@spritecast`. — [GitHub Sunghwan0112/spritecast](https://github.com/Sunghwan0112/spritecast)
- Other 2D asset tools:
  - patch-gg/pixelfx: about 9,726 stars, "244 pixel art effects… Plus a Claude Code skill".
  - danielwh2/sprite-stacking: about 1,131, fake-3D spinning sprites.
  - ybuild-ai/ai-game-art-pipeline-skill: about 310, turns AI images and video into playable game art.
  - skulitom/Pixelbolt: about 150, JSON recipes → PNG, APNG and atlases via CLI and MCP.
  - Gamezxz/pixel-art-studio: about 130, pixel art with no MCP.
  - marmikshah/atelier: about 47, headless pixel-art studio.
  - LucasJRamos/spritekiln: about 184, 8-direction sprites from procedural 3D in YAML.
  
  Sources: [GitHub pixelfx](https://github.com/patch-gg/pixelfx); [GitHub sprite-stacking](https://github.com/danielwh2/sprite-stacking); [GitHub ai-game-art-pipeline-skill](https://github.com/ybuild-ai/ai-game-art-pipeline-skill); [GitHub Pixelbolt](https://github.com/skulitom/Pixelbolt)
- 3D generation:
  - meshy-dev/meshy-mcp-server: about 98 stars, active, official Meshy.
  - Tripo-Developer/tripo-mcp: about 237 stars, "Official MCP server for Tripo", but last push 2025-04-14, so **stale**.
  - IvanMurzak/Unity-AI-Meshy: 11 stars, Meshy inside Unity.
  - Snodrod/AstraForge: 66 stars, local image/text→rigged game-ready 3D.
  
  Sources: [GitHub meshy-mcp-server](https://github.com/meshy-dev/meshy-mcp-server); [GitHub tripo-mcp](https://github.com/Tripo-Developer/tripo-mcp); [GitHub AstraForge](https://github.com/Snodrod/AstraForge)
- Audio:
  - **ElevenLabs**: the local `elevenlabs/elevenlabs-mcp` (about 1,558 stars) is **deprecated** "in favor of the ElevenLabs hosted MCP server" at `https://api.elevenlabs.io/v1/mcp` with OAuth.
  - HamSanders/soundbox (about 251, active) is a free local alternative to ElevenLabs and Suno for SFX, music and TTS.
  - raomusic-plugin (0 stars) generates songs and SFX in Claude Code.
  
  Sources: [GitHub elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp); [GitHub soundbox](https://github.com/HamSanders/soundbox)
- **digitalsamba/claude-code-video-toolkit** (about 2,813 stars) covers scripts, AI voiceover, music and video for trailers. — [GitHub](https://github.com/digitalsamba/claude-code-video-toolkit)
- Game modding: **rehan-remade/universal-modder** (about 9,926 stars, pushed 2026-11-28) provides "Skills, tools and the fal MCP that let Claude Code mod almost any PC game you own". — [GitHub](https://github.com/rehan-remade/universal-modder)
- In this sandbox, Claude Code users also have first-party connectors with image generation (Canva `generate-image`, Figma `generate_image` and `create_shader`). This is observed from the available tool list here, not from an external source, and is not game-specific.

### Inferences
- A practical free path for pixel games is Aseprite AI Artist or Pixelbolt plus pixelfx. A paid, higher-fidelity path is Scenario MCP or sprite-gen (which needs a Codex/GPT-Image or xAI key) plus Meshy for 3D.

### Gaps
- No independent quality comparison of sprite generators was found.
- Licensing and commercial-use terms of generated assets vary by provider and were not audited.

## Which game-dev-focused agent collections/subagents exist?

### Takeaway
**Claude Code Game Studios** (Donchitos, about 41.3k stars) is the dominant "studio in a repo": 49 agents, 75 skills and 18 hook scripts, defaulting to web prototypes with Godot, Unity and Unreal routes. Many forks and ports exist (a Unity-specific one, DeepSeek ports). Skill frameworks per engine include GodotPrompter, Game-Dev-Agentic-Skills (Godot/Bevy) and GodotMaker.

### Cited Findings
- **Claude Code Game Studios** (Donchitos/Claude-Code-Game-Studios): about 41,272 stars, pushed 2026-11-09, MIT. "49 AI agents, 75 workflow skills, and a complete coordination system". The `.claude/` folder holds 49 agent definitions, 75 skills and 18 bash hook scripts (15 event hooks) with permissions and safety rules. The workflow is `/prototype <idea>`, then one round of questions, then `design/game-brief.md`, then a browser game in `prototypes/<name>/`, then an automatic headless-browser check (scripted key presses, console errors, overlapping or off-screen text, frozen screens, brief items marked built, missing or broken). The handover ends "Not yet played by a person". Later steps: a tweak panel with sliders, export for itch.io, growing it into Vite + TypeScript with tests and seeded-run regression replays, and `/cut` for scope and polish. Engines: `/setup-engine web` (three.js, Phaser or PixiJS starter), Godot 4, Unity or Unreal 5. Install: `git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game` and open Claude Code at the repo root; starting it in a subfolder skips the hooks. Caveat: hooks need Bash (Git for Windows on Windows), and commits staging data JSON are blocked without Python. — [GitHub Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
- Derivatives:
  - IdoCohen560/claude-unity-game-studio: 30 stars, last push 2026-07-08, Unity-focused with 49 agents and 120+ skills.
  - bullish0x/GameStudio: 28 stars, 55 agents and 182 skills, last push 2026-06-13.
  - HYClub/deepseek-harness-game-studios: 32 stars, a DeepSeek port of CCGS v1.1.2.
  - highho/dsh-game-studio-presets: 24 stars.
  
  Sources: [GitHub claude-unity-game-studio](https://github.com/IdoCohen560/claude-unity-game-studio); [GitHub GameStudio](https://github.com/bullish0x/GameStudio)
- **GodotPrompter** (jame581/GodotPrompter): about 1,002 stars, pushed 2026-11-14, MIT, Godot 4.3+, 59 domain skills. Install via git clone. — [GitHub jame581/GodotPrompter](https://github.com/jame581/GodotPrompter)
- **Game Dev Agentic Skills** (thedivergentai): about 1,005 stars, LGPL-3.0. Godot 4.7+ (99 skills, 27 genre blueprints) plus Bevy, 184 skills in total. Install one skill at a time, e.g. `npx skills add thedivergentai/Game-Dev-Agentic-Skills/skills/godot-master`. The README warns "NEVER use the `--all` flag", because loading 184 skills' metadata causes a "Context Storm". — [GitHub thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)
- **GodotMaker** (RandallLiuXin): about 567 stars, an "Autonomous text-to-game pipeline for Godot, powered by Claude Code, Codex, Opencode". **zenstory-ai/novel-to-game** (about 1,288) adapts novels into games, including WeChat, Douyin and TapTap mini-games. **chrisgliddon/bevy-skills** (37 stars) is unofficial Bevy skills modelled on PixiJS Skills. — [GitHub GodotMaker](https://github.com/RandallLiuXin/GodotMaker); [GitHub novel-to-game](https://github.com/zenstory-ai/novel-to-game); [GitHub bevy-skills](https://github.com/chrisgliddon/bevy-skills)
- General persona collections with a few game roles: Raheel2774/agency-agents (about 76 stars, 200+ personas). — [GitHub](https://github.com/Raheel2774/agency-agents)
- Lists: zhuyansen/awesome-3d-skills (11 stars) lists MCP servers and skills for Blender, Unity, Godot, Unreal, CAD and Three.js. — [GitHub](https://github.com/zhuyansen/awesome-3d-skills)

### Inferences
- CCGS's star count makes it the reference design, but it is heavy (49 agents). Lighter users may prefer Godogen (2 skills) or the awesome-gamedev router.

### Gaps
- No independent evaluation of CCGS's agent hierarchy was found. Ports with low stars have unknown quality.

## Practical tips from developers who built games with Claude Code

### Takeaway
The recurring lessons are four. Give Claude a way to *see and play* the game (Playwright MCP, headless engine capture, play-mode MCP tools). Use deterministic hooks (seeded RNG, fixed time step, test hooks). Keep an authoritative CLAUDE.md or design doc with engine-specific patterns. Review output like a junior dev's PRs. Engine knowledge varies: Phaser and web are strong, while Godot needs grounding to avoid Godot 3/4 and API hallucinations.

### Cited Findings
- **Playwright as a playtester**: a Memory card game experiment had Claude drive Chrome via the Playwright MCP server and fix bugs it found. The argument is that LLMs "could read code, but they couldn't experience the environment the code created", and Playwright MCP closes that gap. This comes from a search summary; the page was not reachable. — [Josh Proto, "Claude playtesting with Playwright MCP"](https://main--nextjs-olioapps.netlify.app/blog/claude-playtesting-with-playwright-mcp)
- The "develop-web-game" skill and the OpenAI Codex browser-games guide recommend writing down what the game should do, making small changes, using deterministic time stepping, testing in a live browser and checking for console errors. — [playbooks.com develop-web-game](https://playbooks.com/skills/davila7/claude-code-templates/develop-web-game); [OpenAI Codex: browser games](https://developers.openai.com/codex/use-cases/browser-games)
- CCGS bakes this in: scripted key presses in a headless browser, automatic fixes for illegible text and freezes, and seeded-run replay after every feature, plus an explicit "Not yet played by a person" label. — [GitHub Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
- threejs-game-skills generates games with "deterministic test hooks, a seeded RNG" and Playwright verification. — [GitHub majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills)
- Godogen emphasises headless capture to screenshots and video, and documenting "the traps that fail without an error". It explicitly does not plan for the agent or police it. — [GitHub htdt/godogen](https://github.com/htdt/godogen)
- Godot grounding: a Claude Code + Godot guide says Claude "doesn't deeply know Godot's 850+ API classes, the scene tree lifecycle, or engine-specific quirks" and will hallucinate. It recommends a CLAUDE.md with project patterns, explicit `res://` paths and vigilance about Godot 3 vs 4 signal syntax (from a search summary). — [quiccsite: Claude Code Godot](https://quiccsite.pages.dev/blog/claude-code-godot); see also [Claude Code as a Godot Editor](https://vivecuervo7.github.io/dev-blog/p/claude-code-godot)
- Headless Godot: "Godot's CLI-first design made full autonomy possible" (visual novel build). — [Brandon Wu, Headless Game Development with Claude Code and Godot](https://thebrandonwu.substack.com/p/building-a-visual-novel-with-claude)
- Counterpoint: one developer said Godot "struggled—Claude just didn't have enough grounding in Godot's quirks" and switched to MonoGame. An itch.io commenter argued that without coding and design understanding "AI will always create a buggy mess". Both come from search summaries. — [Lemmy mirror of Reddit post](https://lemmy.world/post/43675923); [itch.io post](https://itch.io/post/16607918)
- Code quality: a developer found Claude Code producing "dead code, unused variables, unreachable if-blocks" even when following directions, and advises treating each refactor as a code review. Another found that if the code doesn't represent the vision, "Claude may draw wrong conclusions", and markdown design files resolve the ambiguity (search summaries). — [Search result set: DEV Community game dev posts](https://dev.to/hamurda/what-cookie-clicker-taught-me-about-ai-assisted-development-3o25); [Mr Phil Games: Claude like a junior dev](https://mrphilgames.substack.com/p/how-i-use-claude-like-a-junior-dev)
- Context management: a roguelike vibe-coding series focuses on Claude Code context lessons. A 47-day Unity mobile production log covers 2,165 messages with quantitative data. — [Liminal Warmth: Week 3 Roguelike Vibecoding Tips](https://liminalwarmth.substack.com/p/claude-code-context-lessons); [Epheria: AI in Game Development, 47-Day Log](https://epheria.github.io/en/posts/ClaudeCodeInsights.en)
- Skill-loading pitfall: installing too many skills at once (e.g. `--all` on a 184-skill repo) floods context, so install narrowly. — [GitHub thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)
- MCP setup pitfalls: GUI-launched clients don't inherit PATH (`spawn uvx ENOENT`). Install uv with the official installer, not pip. Old and new Godot AI versions conflict with globally pinned client entries. — [GitHub ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender); [GitHub hi-godot/godot-ai](https://github.com/hi-godot/godot-ai)
- Security: Roblox warns that MCP clients can read and modify open places, so connect only trusted clients. EngineWire uses a capability token header. — [Roblox Studio MCP docs](https://create.roblox.com/docs/studio/mcp); [GitHub ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp)

### Inferences
- The best-supported loop for Claude Code games today is a web game (Phaser, PixiJS or three.js) with Playwright MCP, because it is fully headless, deterministic and screenshot-able. Engine games benefit most from MCPs that expose play mode, screenshots and logs (IvanMurzak Unity-MCP, Godot MCP Pro, Chrrxs Roblox MCP).

### Gaps
- Reddit r/ClaudeAI, r/gamedev, r/godot and HN threads were not directly retrievable (only via mirrors and summaries), so first-hand Reddit quotes are missing.
- dev.to, vivecuervo7.github.io and the olioapps netlify blog were blocked from this sandbox (DNS not allowed), so their details are second-hand from search snippets.
