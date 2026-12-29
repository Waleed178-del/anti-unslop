# anti-unslop

Google Antigravity plugin and skill adaptation of [unslop](https://github.com/heydamir/unslop), originally created by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), who started the [Unslopping series](https://x.com/heydamir/status/2115063463063998736) on X. More of his work lives at [heydamir.design](https://heydamir.design).

![A vibecoded dashboard unslopping itself, frame by frame](skills/unslop/references/refs/story-dashboard-frames.webp)

`anti-unslop` is a native **Google Antigravity** plugin and skill that turns vibecoded, AI-looking UI into a designed interface with its own character. It finds the slop first — purple gradients, glows, emoji labels, shouty copy and uneven spacing — then sets a direction from your product and fixes the screen pass by pass like a designer doing a redline review. It works in whatever your screen is built with (Next.js, React, Vue, Svelte, Tailwind, or plain HTML and CSS), on dashboards, apps, and landing pages, and even on a live site when all you have is a link.

## What's adapted for Antigravity

- **Native plugin manifest (`plugin.json`)** at the repository root and **`.agents/skills.json`** for automatic workspace discovery.
- **Built-in image generation (`generate_image`)** used by default for landing hero scenes and product objects — no external paid MCP server required (external MCPs like fal, Replicate, OpenAI images, or Higgsfield remain supported as an optional fallback).
- **Native browser inspection & confirmation** wired into the workflow via Antigravity's `browser` subagent, Chrome DevTools MCP (`navigate_page`, `take_screenshot`), and `ask_question`.

## Install

### Option 1: Install as a global Antigravity plugin (all projects)

Clone this repository into your global Antigravity plugins directory:

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Waleed178-del/anti-unslop ~/.gemini/config/plugins/anti-unslop
```

### Option 2: Install as a global skill only

If you only want the `unslop` skill without the plugin wrapper:

```bash
git clone https://github.com/Waleed178-del/anti-unslop
mkdir -p ~/.gemini/config/skills
cp -r anti-unslop/skills/unslop ~/.gemini/config/skills/
```

### Option 3: Install for a single project (team-shareable)

Copy the skill into `.agents/skills/` inside your project and commit it so everyone on the team gets it automatically:

```bash
git clone https://github.com/Waleed178-del/anti-unslop
mkdir -p .agents/skills
cp -r anti-unslop/skills/unslop .agents/skills/
```

Or copy the full repo into `.agents/plugins/anti-unslop`. Opening this repository itself in Antigravity automatically discovers `skills/unslop` via `.agents/skills.json`.

### Optional: Live-site snapshots & story videos

To snapshot a live URL or render a before-to-after story video, install Playwright and Chromium in the project where you run the skill:

```bash
npm install -D playwright
npx playwright install chromium
```

Story videos also require `ffmpeg` installed and available on your `PATH`.

## Use

Ask Antigravity in plain language and it automatically activates the `unslop` skill:

```text
Unslop this dashboard
Unslop the hero of https://example.com
Unslop my landing page and make the story video so I can post it
```

It audits the screen and proposes a direction before editing anything, so you can steer it early. If the screen is already good, it tells you so and suggests a few small refinements instead of redesigning it.

## What it does

- **Audit.** Lists every sign of slop with where it lives.
- **Direction.** Character, world, the one or two moments that carry the color, and a signature detail, all taken from your product.
- **Passes.** Spacing, color, icons, copy, type, layout, details, visuals and motion, in that order.
- **Visuals.** Shows your product instead of a glossy blob. When a hero needs a scene or an object, it generates one directly with Antigravity's built-in `generate_image` tool (or a connected image MCP server) and saves it into your project assets. Dashboards and apps rarely need one.
- **Story video.** A square video under 10 seconds of your screen unslopping itself, ready to post. Requires Playwright and `ffmpeg`.

Try it on the vibecoded screens in [examples](examples).

## Repository structure

```text
anti-unslop/
├── plugin.json                 # Native Antigravity plugin manifest
├── .agents/
│   └── skills.json             # Workspace auto-discovery config
├── skills/
│   └── unslop/
│       ├── SKILL.md            # Main skill instructions
│       ├── references/         # Design tokens, signs, RTL/CJK, visuals, effects, refs
│       └── scripts/            # Playwright snapshot & story video scripts
├── examples/                   # Sample vibecoded screens to test on
└── test/                       # Node test suite for the helper scripts
```

## Hire the unslopper

Would rather have a designer do it? Damir reviews your product for $199 or unslops one key screen in 3 days, built in your stack, at [heydamir.design/unslop](https://heydamir.design/unslop).

## License

[CC BY 4.0](LICENSE). Adapted from [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)). Use it, change it and share it, including commercially, as long as you credit Damir Sokolovsky ([@heydamir](https://x.com/heydamir)) and link back to [heydamir/unslop](https://github.com/heydamir/unslop).
