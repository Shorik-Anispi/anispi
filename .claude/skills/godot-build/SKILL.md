---
name: godot-build
description: Set up Godot 4.7.2 in a fresh container, import and export a Godot project for the web, test it headless with Playwright, and pack it for a claude.ai artifact preview. Use for any Godot project build or test.
argument-hint: "<path to Godot project folder> [<output folder>]"
---

# Godot build and test

Read `.claude/godot/README.md` first for our defaults and lessons.

## 1. Install (the container loses it between sessions)
godotengine.org is blocked; use GitHub releases:
```
V=4.7.2-stable; B=https://github.com/godotengine/godot/releases/download/$V
mkdir -p ~/godot && cd ~/godot
curl -sLO $B/Godot_v${V}_linux.x86_64.zip && unzip -oq Godot_v${V}_linux.x86_64.zip
curl -sLO $B/Godot_v${V}_export_templates.tpz
mkdir -p ~/.local/share/godot/export_templates/4.7.2.stable
unzip -oq Godot_v${V}_export_templates.tpz -d /tmp/tpl && mv /tmp/tpl/templates/* ~/.local/share/godot/export_templates/4.7.2.stable/
G=~/godot/Godot_v${V}_linux.x86_64
```
Check `$G --version` prints 4.7.2. If the project pins another version, use that one instead.

## 2. Import and check scripts
`$G --headless --path <project> --import`. Treat any `SCRIPT ERROR` or `Parse Error` as a failure and fix it.

## 3. Export for the web
The project needs a "Web" preset with `variant/thread_support=false` and the GL Compatibility renderer.
`$G --headless --path <project> --export-release "Web" <out>/index.html`

## 4. Test
Serve `<out>` locally (`python3 -m http.server 8765 -d <out>`), then Playwright from
`/opt/node-tools/node_modules/playwright` with WebGL through SwiftShader:
`chromium.launch({args:['--use-gl=angle','--use-angle=swiftshader','--enable-unsafe-swiftshader','--autoplay-policy=no-user-gesture-required']})`,
phone viewport 420x860. Wait for the game's `window.__gs` state, play the paths the change touched
(by touch: D-pad, A/B, taps), collect page errors and console errors, take screenshots.
Report each check PASS, FAIL or NOT RUN. Example scripts: `godot-test/tools/play.js` in the project files.

## 5. Preview
For a claude.ai artifact: `python3 godot-test/tools/pack.py <out> <packed>` (artifacts do not serve
`.pck`/`.gz` and cap files at 32 MiB), then publish the packed folder. Republish only changed files.
Previews stay private unless Riccardo asks to share them.
