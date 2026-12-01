# Obsidian + DeepSeek setup

## Three layers (do not confuse them)

1. Teaching skill: this repository, updated in place. Install in the Codex/OpenCode personal skills directory described in README.
2. Agent file-format skills: official Obsidian skills, https://github.com/obsidianmd/obsidian-skills. Run `npx skills add https://github.com/obsidianmd/obsidian-skills` and select the desired agents and skills. Essential: obsidian-markdown, json-canvas. Optional: obsidian-cli (requires working local Obsidian CLI and desktop), obsidian-bases (dashboard later). No extra AI visualization skill required. Skills are instructions, not grants of filesystem permissions.
3. Obsidian UI: enable core Canvas and Files; file sorting by name A→Z. Mermaid is native. Install community Excalidraw (obsidian-excalidraw-plugin) for hand drawing. Optional Advanced Canvas only after native Canvas is insufficient. No requirement to install sorting plugins.

## DeepSeek in Obsidian

First identify the currently installed AI plugin, not the model alone. Preserve its existing provider/model/API key. If it supports a custom system prompt, copy the entire content of deepseek-system-prompt.md into that field (e.g. Smart Composer Custom System Prompts). If it supports reusable prompts but no system prompt, use the file as the first message in each new lesson or a reusable template. If it supports Agent Skills and filesystem tools, install/load problem-driven-learning using its documented method and verify access to references; do not assume that a generic DeepSeek chat plugin scans ~/.agents/skills. For Copilot versions using AGENTS.md, follow its current documentation and scope the teaching instructions to the learning folder where supported. Do not replace unrelated global assistant rules or expose credentials.

If the existing plugin has no appropriate prompt feature, Smart Composer is one verified alternative with DeepSeek support and custom system prompts; do not install a second AI plugin unnecessarily. Chat-only plugin: it teaches and outputs Markdown/Mermaid; Codex/OpenCode in the Vault performs the real file and Canvas writes. Use one writer at a time to avoid conflicts. For full local agent operation, grant only the intended Vault workspace access.

## Smoke test

Open a new chat, ask "用目标驱动问题递归教学法教我计算机组成原理；先画完整范围内的问题树，等我画完再讲。". Expect question-only tree, numbered route and redraw gate. Say "继续，讲寄存器；说人话" and check for a concrete explanation (e.g. intermediate value of (1+2)×3), then accurate technical detail. Ask a follow-up and complete the node; check original question appears in its note, Canvas opens, map links exist, route order matches and your manual drawing is unchanged. No real Vault access means report unsaved. Record actual model/plugin/version and test outcome before claiming success.

Official docs: https://obsidian.md/help/plugins/canvas ; https://jsoncanvas.org/spec/1.0/ ; https://community.obsidian.md/plugins/obsidian-excalidraw-plugin ; https://community.obsidian.md/plugins/smart-composer ; https://docs.obsidiancopilot.com/settings/
