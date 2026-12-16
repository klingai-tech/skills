# Kling AI Skills and developer integrations

[![skills.sh installs](https://skills.sh/b/klingai-tech/skills)](https://skills.sh/klingai-tech/skills)

Install the official Kling CLI Skill in a compatible coding agent:

```bash
npx skills add klingai-tech/skills
```

The Skill covers image, video, and audio generation (including Kling 4.5 Preview with 480p draft-to-1080p final upgrades, Audio 1.0, voice library, professional audio edits, and MP3/WAV stem downloads as they roll out by account access and membership). After login, run `kling skill_catalog` to browse creative workflows, and `kling tool_list` / `kling who_am_i` to inspect models and tools available to your account. [CLI examples](./api-examples.md)

Choose the package for the region of your Kling account; the Global and China accounts, credits, and tasks are separate.

| Region | Official plugin source | Copilot CLI | VS Code | Standalone CLI | Plugin MCP endpoint |
| --- | --- | --- | --- | --- | --- |
| Global (`kling.ai`) | [Kling AI Global Plugin](https://github.com/klingai-tech/claude-plugin) · [npm package](https://www.npmjs.com/package/@klingai/plugin-global) | `copilot plugin install kling-ai@klingai` | [Install in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dklingai-tech%252Fclaude-plugin%26plugin%3Dkling-ai) | `npm i -g @klingai/cli-global@latest --registry=https://registry.npmjs.org` | `https://kling.ai/mcp/plugin` |
| China (`klingai.com`) | [Kling AI China Plugin](https://github.com/klingai-tech/claude-plugin-cn) · [npm package](https://www.npmjs.com/package/@klingai/plugin-cn) | `copilot plugin install kling-ai-cn@klingai-cn` | [Install in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dklingai-tech%252Fclaude-plugin-cn%26plugin%3Dkling-ai-cn) | `npm i -g @klingai/cli-cn@latest --registry=https://registry.npmjs.org` | `https://klingai.com/mcp/plugin` |

## Recommended prompts

- **Image series (Kling Image 4.0):** `Use Kling Image 4.0 to generate a series of three images in one request. Show the same red panda in a vintage spacesuit exiting a space station, drifting past a viewport, and turning to look at the blue Earth.`
- **30s 1080p cinematic video (Kling 4.5 Preview, active members only):** `Use Kling 4.5 Preview to generate a 30-second, 1080p cinematic video: a mech warrior slams down from height onto the ground, sending out a shockwave that blasts apart rubble and dust as the camera rapidly pushes in.`
- **First-frame product video (Kling 4.0 Flash):** `Use Kling 4.0 Flash to turn my sneaker product photo into a 20-second, 720p video. Start from the photo, slowly orbit the shoe, and end on a close-up of the upper.`
- **Draft-to-final upgrade (Kling 4.5 Preview, active members only):** `Upgrade my completed Kling 4.5 Preview 480p draft video (<workRef>) to a 1080p final video with draft_to_final_video after confirming eligibility.`
- **Multi-track audio (Kling Audio 1.0):** `Browse my Kling voice library, then prepare a Kling Audio 1.0 pro-mode radio intro with gentle piano music.`

> **Kling 4.5 Preview member-only policy:** `kling-video-v4_5_preview` and `draft_to_final_video` require an active Kling membership and live `who_am_i` availability. When an account is not an active member or `who_am_i` does not expose Kling 4.5 Preview, the Skill does not silently swap models—it offers two options: (1) subscribe or upgrade membership on the regional official page (Global: `https://kling.ai/app/membership/membership-plan?r=26`, China: `https://klingai.com/app/membership/membership-plan?r=26`), or (2) confirm a downgrade to an available live model in `who_am_i` such as Kling 4.0 (`kling-video-v4_0`) or Kling 4.0 Flash (`kling-video-v4_0_flash`).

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

Install the regional Kling CLI package and sign in as described above before using the Skill. See the [Hermes skills guide](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills).

## Use Kling in Manus

### Import the official Kling CLI Skill

In Manus, open **Skills → + Add → Import from GitHub** and enter the official repository URL:

`https://github.com/klingai-tech/skills`

The repository has a root `SKILL.md`. This Skill guides the Kling CLI workflow; install the CLI package for your account region as described above and authorize that regional Kling account.

### Connect Kling MCP

In Manus, open **Connectors → Create → Add MCP by URL** and use the endpoint for your Kling account region:

- Global: `https://kling.ai/mcp`
- China: `https://klingai.com/mcp`

Complete OAuth with the matching regional Kling account. This creates a user-configured Custom MCP connection. Manus Skill import and MCP connection are separate setup paths; neither is a prebuilt Manus connector listing or bundled Manus Plugin.

See the [Manus Skill sharing guide](https://help.manus.im/en/articles/14753565-how-to-share-and-use-skills-in-manus) and [Manus MCP connector guide](https://www.manus.im/features/connectors).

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
