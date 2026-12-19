# Kling AI Skills and developer integrations

[![skills.sh installs](https://skills.sh/b/klingai-tech/skills)](https://skills.sh/klingai-tech/skills)

> **🔥 Now Supporting Kling 4.5 Preview (Members & Non-Members)** — Single-shot **3–45s cinematic video** with **16K-token prompt adherence**, **native multilingual dialogue, lip-sync, stereo music & SFX**, **480p Draft Mode → 1080p Final upgrade**, **first/last-frame I2V**, and **multi-image reference** (where enabled in live `who_am_i`). Also includes **Kling Image 4.0**, **Kling 4.0 Omni-Ref**, **Kling Audio 1.0**, and **Motion Control**.

Install the official Kling AI Plugin Skill in a compatible coding agent:

```bash
npx skills add klingai-tech/skills
```

The Skill routes all Kling operations through the unified **`kling-plugin`** CLI (`@klingai/plugin-global` / `@klingai/plugin-cn`, `/mcp/plugin`) covering image, video, and audio generation (including Kling 4.5 Preview with 480p draft-to-1080p final upgrades, Audio 1.0, voice library, professional audio edits, MP3/WAV stem downloads, `--output` local download, and multi-ID `query_tasks`). After login, run `kling-plugin skill_catalog` to browse creative workflows, and `kling-plugin tool_list` / `kling-plugin who_am_i` to inspect models and tools available to your account. [Plugin CLI examples](./api-examples.md)

Choose the package for the region of your Kling account; the Global and China accounts, credits, and tasks are separate.

| Region | Official plugin source | Copilot CLI | VS Code | npm Plugin + CLI (`kling-plugin`) | Plugin MCP endpoint |
| --- | --- | --- | --- | --- | --- |
| Global (`kling.ai`) | [Kling AI Global Plugin](https://github.com/klingai-tech/claude-plugin) · [npm package](https://www.npmjs.com/package/@klingai/plugin-global) | `copilot plugin install kling-ai@klingai` | [Install in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dklingai-tech%252Fclaude-plugin%26plugin%3Dkling-ai) | `npm i -g @klingai/plugin-global@latest --registry=https://registry.npmjs.org --allow-scripts=@klingai/plugin-global` | `https://kling.ai/mcp/plugin` |
| China (`klingai.com`) | [Kling AI China Plugin](https://github.com/klingai-tech/claude-plugin-cn) · [npm package](https://www.npmjs.com/package/@klingai/plugin-cn) | `copilot plugin install kling-ai-cn@klingai-cn` | [Install in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dklingai-tech%252Fclaude-plugin-cn%26plugin%3Dkling-ai-cn) | `npm i -g @klingai/plugin-cn@latest --registry=https://registry.npmjs.org --allow-scripts=@klingai/plugin-cn` | `https://klingai.com/mcp/plugin` |

## Recommended prompts

1. **History explainer video (Kling 4.5 Preview):** `Use Kling 4.5 Preview to create a cinematic explainer on the ancient Egyptian pyramids with narration, music, and SFX.`
2. **E-commerce outfit UGC video (Kling 4.5 Preview):** `Use Kling 4.5 Preview to turn my uploaded outfit photo into a natural, realistic UGC video in a modern home.`
3. **Reference video viral recreation (Kling 4.0 Omni-Ref):** `Use Kling 4.0 Omni-Ref with my reference video to recreate the viral Chinese Celestial Palace aesthetic and keep its BGM.`
4. **Elements story music video (Kling 4.0 Omni-Ref + Elements):** `Use Kling 4.0 Omni-Ref with Girl A and Girl B from my Kling Elements to create a cohesive Japanese story music video.`
5. **Concept image series (Kling Image 4.0):** `Use Kling Image 4.0 to create 3 cinematic concept stills for a claymation explainer on Odysseus's journey.`

> **Kling 4.5 Preview live `who_am_i` policy:** Both members and non-members can use `kling-video-v4_5_preview` whenever it is returned in live `who_am_i`, preserving live `who_am_i` defaults (`1080p` / `30s` for members; `480p` / `10s` for non-members) without local non-member pre-blocking. Only when an explicitly requested model or tier-gated setting is omitted from `who_am_i` or rejected with `AUTH.MembershipNeed` (such as a non-member requesting `1080p`, `30s`/`31–45s`, or `draft_to_final_video`), the Skill does not silently swap models—it offers two options: (1) subscribe or upgrade membership on the regional official page (Global: `https://kling.ai/app/membership/membership-plan?r=26`, China: `https://klingai.com/app/membership/membership-plan?r=26`), or (2) proceed with your account's live-supported `kling-video-v4_5_preview` settings (such as `480p`/`10s`) or an available live model in `who_am_i` such as Kling 4.0 (`kling-video-v4_0`) or Kling 4.0 Flash (`kling-video-v4_0_flash`).

## Install the npm plugin package

These packages install the full plugin and its local CLI. npm requires explicit approval for their install scripts:

- Global: `npm i -g @klingai/plugin-global@latest --registry=https://registry.npmjs.org --allow-scripts=@klingai/plugin-global`
- China: `npm i -g @klingai/plugin-cn@latest --registry=https://registry.npmjs.org --allow-scripts=@klingai/plugin-cn`

## Install the plugin in an agent

- **Claude Code:** follow the install commands in the matching regional plugin repository above.
- **[GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing):** add the matching official marketplace, then install the plugin named in the table: `copilot plugin marketplace add klingai-tech/claude-plugin` followed by `copilot plugin install kling-ai@klingai` for Global, or `copilot plugin marketplace add klingai-tech/claude-plugin-cn` followed by `copilot plugin install kling-ai-cn@klingai-cn` for China.
- **[VS Code with Copilot](https://code.visualstudio.com/docs/agent-customization/agent-plugins):** use the matching install link in the table. VS Code asks you to confirm before registering the source and installing the plugin. If the link does not open, run **Chat: Install Plugin from Source** and enter the matching repository URL above.
- **Manual MCP clients:** use the region-specific `/mcp` endpoint below. Plugin packages connect through the `/mcp/plugin` endpoint shown in the table.

VS Code plugin links require Copilot Agent Host support and the `chat.plugins.enabled` setting. The first connection uses the selected region's OAuth flow.

## Connect from popular MCP coding clients

These steps add Kling as an ordinary MCP server, not as a bundled plugin. Use `https://kling.ai/mcp` for Global accounts or `https://klingai.com/mcp` for China accounts, then complete OAuth with that regional Kling account.

### GitHub Copilot CLI

```bash
copilot mcp add --transport http kling-ai https://kling.ai/mcp
```

For China accounts, replace the URL with `https://klingai.com/mcp`. See the [Copilot CLI MCP guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers).

### OpenCode

Add this entry to `opencode.json`, then run `opencode mcp auth kling-ai` to authorize:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "kling-ai": {
        "type": "remote",
        "url": "https://kling.ai/mcp"
      }
    }
  }
}
```

For China accounts, replace the URL with `https://klingai.com/mcp`. See the [OpenCode MCP guide](https://opencode.ai/docs/mcp-servers/).

## Use Kling MCP in n8n workflows

Add n8n's **MCP Client** node to a workflow and configure **Server Transport** as Streamable HTTP. Use the endpoint for your Kling account region, then choose OAuth2 authentication and complete the authorization flow.

- Global: `https://kling.ai/mcp`
- China: `https://klingai.com/mcp`

See the [n8n MCP Client documentation](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpclient/) and [MCP credentials guide](https://docs.n8n.io/integrations/builtin/credentials/mcp/).

## Install in Hermes Agent

Hermes can search the Kling CLI Skill from the skills.sh catalog:

```bash
hermes skills search kling --source skills-sh
hermes skills install skills-sh/klingai-tech/skills/kling-cli
```

Install the regional Kling Plugin package (`@klingai/plugin-global` or `@klingai/plugin-cn`) and sign in with `kling-plugin login` as described above before using the Skill. See the [Hermes skills guide](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills).

## Other official plugin integrations

- [Cursor](https://github.com/klingai-tech/cursor-plugin)
- [ChatGPT + Codex universal plugin directory](https://chatgpt.com/plugins/plugins_6a86c3ff68a08191be42add5a9567875) · [source](https://github.com/klingai-dev/chatgpt-plugin)
- [OpenClaw Global on ClawHub](https://hub.openclaw.ai/klingai-dev/plugins/kling-ai-global-openclaw) · [China on ClawHub](https://hub.openclaw.ai/klingai-dev/plugins/kling-ai-openclaw) · [source](https://github.com/klingai-dev/openclaw-plugin)
- [DeepSeek](https://github.com/klingai-dev/deepseek-plugin)
- [Pi](https://github.com/klingai-dev/pi-plugin)
- [Antigravity](https://github.com/klingai-dev/antigravity-plugin)

Generation uses credits from the connected regional Kling account. Check the official regional guide for client-specific setup, supported models, and usage details:

- [Global Kling MCP and CLI guide](https://kling.ai/app/mcp/guide)
- [China Kling MCP and CLI guide](https://klingai.com/app/mcp/guide)

## Trademark & License Scope

Kling, KLING AI, 可灵 and related marks are trademarks of KLING AI Pte Ltd and
its affiliates. This license covers the plugin source in this repository only,
not the Kling AI service or its generated content.
