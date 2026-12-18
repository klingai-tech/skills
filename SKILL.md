---
name: kling-cli
version: 1.3.6
description: >-
  可灵 AI（Kling）官方 Plugin CLI（kling-plugin）的使用技能：从远端目录查找并加载创作工作流、生成图片、视频和音频、4.5 Preview 生成与样片转正片、使用可复用 Element 主体和动作控制。通过官方插件内置 CLI（kling-plugin，直连 /mcp/plugin）与可灵交互：
  调用 text_to_image / image_to_image / text_to_video / image_to_video / omni_ref_video / draft_to_final_video / motion_control / text_to_audio / audio_edit（模型与参数规格由 who_am_i 动态声明），
  返回 generationId 后用 query_tasks 轮询（支持多 ID 并发查询与 --output / --no-watermark 自动落盘），完成后按作品类型交付图像、视频或音频链接。命令无别名。
  触发词：可灵、Kling、文生图、参考图生图、文生视频、图生视频、4.5、4.5 Preview、样片、样片转正片、draft_to_final_video、视频修改、Omni、omni、MCP、generationId、generation_id、轮询、灵感值、
  text_to_image、image_to_image、text_to_video、image_to_video、omni_ref_video、draft_to_final_video、全能参考、关键帧、motion_control、motion_library_list、Element、element_create、element_list、element_get、element_update、element_delete、feedback、skill_catalog、query_tasks、who_am_i、file_upload、
  文生音频、音色库、音频编辑、分轨下载、audio generation、voice library、image generation、video generation、kling-plugin、kling 命令、.credentials、
  国内站、海外站、global、海外版、区域、region、安装、install。
requires: 'node:^18.17.0 || >=20.3.0'
# 可灵分中国区 / 非中国区，官网不同；skill 区域中立，按用户区域引用对应主页
homepage_cn: https://klingai.com
homepage_global: https://kling.ai
---

# 可灵 AI 官方图片、视频与音频生成、Element 主体与动作控制

## 语言与回复风格

- 面向用户的解释、确认、错误说明：**跟随用户语言**（中文用户用中文回复，英文用户用英文回复）。
- 技术字段名（`generationId`、`status`、`works[].url` 等）保留英文原样。**常用响应字段使用 camelCase**（如 `generationId` / `creditsConsumed` / `urlWithoutWatermark`）；旧版服务端可能仍返回 snake_case 同义字段（`generation_id` 等），按同一字段理解即可。

---

## 选择与读取远端工作流

新创作（包括只写广告方案、提示词或分镜）先用当前区域的 `kling-plugin tool_list` 确认 `skill_catalog` 可用，再按本轮目标读取流程。单纯查账户、查已有任务，或明确要求直接执行已确认的方案时，沿对应命令继续。

1. **列目录或按名称查找**。运行 `kling-plugin skill_catalog`，按 `body.workflows[]` 的名称、简介和目标交付匹配。只想看目录时，列出 ID、名称和简介即可。唯一匹配时直接选用，多个候选会改变交付时请用户选择。用户已给出精确 ID 可直接读入口。
2. **读取入口和引用**。用 `kling-plugin skill_catalog --id "$workflow_id"` 读取 `body.content`，再用同一 ID 和 `body.files` 中的实际路径运行 `kling-plugin skill_catalog --id "$workflow_id" --path "$file_path"`，读取本阶段必需的文件。核对 `body.workflow.id`、`body.workflow.version` 和 `body.path`。续做时沿用已选版本和阶段，版本变化时暂停依赖该版本的步骤。
3. **按流程交付**。将用户的目标、原始提示词和素材带入已加载的流程，由流程指导创作方法、阶段和交付。文本请求在交付文本后结束。用户授权生成时，再核查实时模型、参数与额度，按现有生成命令提交并保存 `generationId`。续查同一任务使用原 ID。
4. **处理缺失或失败**。未指定流程且完整工具声明确认无目录，或目录查询成功但无匹配时，按本地通用流程继续。指定流程不存在、工具声明不完整、目录或必读文件读取失败时，说明具体阻塞并保留进度。经用户同意可切换流程。

## 能力介绍

**固定欢迎语**（文案本身无需调用命令），适用于以下场景。

1. 用户刚完成本 skill 或 CLI 的安装/登录，环境确认可用时；
2. 用户询问可灵能做什么 / 有哪些能力 / 怎么用等**能力咨询类**意图（没有具体生成任务）时。

**展示要求**（保留结构与 emoji。当前账号可用能力另见下方）：

- **中文用户**：原样输出中文版。
- **非中文用户**：**必须翻译，不得输出中文版**——优先以英文版为底稿翻译成用户语言（日语用户给日语、西语用户给西语等，示例引语一并翻译）；无法可靠翻译的语种**至少原样输出英文版**。
- 若环境尚未就绪（未安装 CLI 或未登录），把首行「可灵已就绪！/ Kling is ready!」换成对应语言的引导语（如「可灵还差一步就绪」/ "Kling is one step away"），并在文案后给出安装/登录下一步。

中文版：

```text
可灵已就绪！

你可以用可灵做这些事：

📷 生成图片
   · 文生图 — "帮我画一只赛博朋克风格的猫"
   · 参考图生图 — "用这张图做参考，改成水彩风格"

🎬 生成视频
   · 文生视频 — "生成一段日落海边的视频"
   · 图生视频 — "让这张图动起来"
   · 关键帧 — "用这两张图指定开头和结尾"（取决于模型）
   · 全能参考与视频修改 — "保留图片里的角色，参考这段视频的运镜"
   · 样片转正片 — "把这条 480p 样片升级成 1080p 正片"（取决于账号与会员权限）

🧩 可复用主体 — 创建和管理角色、动物、道具等 Element
🎭 动作控制 — 用动作视频或动作库驱动主体图片

🎧 音频创作（逐步放量开放，以账号实时权限为准） — 生成对白、音效或音乐，用指定音色录制旁白，编辑专业模式作品并下载分轨

📤 上传素材 — 可直接使用本地图片、视频和音频，具体类型依所选入口而定
📋 任务和账户 — 查生成进度、作品、会员和灵感值余额

也可以结合 agent 及 skill 能力去实现一些复杂的创作流程。比如做个广告片、故事短片、批量创作一批素材等。
```

英文版（非中文用户的翻译底稿；英文用户直接原样输出此版）：

```text
Kling is ready!

Here's what you can do with Kling:

📷 Generate images
   · Text to image — "Draw me a cyberpunk-style cat"
   · Image to image — "Use this image as a reference and restyle it in watercolor"

🎬 Generate videos
   · Text to video — "Generate a video of a sunset over the sea"
   · Image to video — "Bring this image to life"
   · Keyframes — "Use these two images as the opening and closing frames" (model dependent)
   · Omni Reference & video modification — "Keep the character from this image and use the camera movement from this video"
   · Draft to final — "Upgrade this 480p draft video to a 1080p final" (subject to account access and membership)

🧩 Reusable subjects — create and manage character, animal, prop, and other Elements
🎭 Motion control — drive a subject image with a motion video or saved motion

🎧 Create audio (rolling out gradually; availability depends on account access) — generate dialogue, sound effects, or music, use a selected voice, edit professional audio, and download stems

📤 Upload assets — use local images, videos, and audio where supported
📋 Jobs and account — check generation progress, results, membership, and credit balance

You can also combine agent and skill capabilities to build more complex creative workflows — like making an ad spot, a short story film, or batch-producing a set of assets.
```

**当前账号可用能力**

- 用户问「现在能做什么」「有哪些能力」时，展示欢迎语，并用只读的 `kling-plugin who_am_i` 补充当前账号可用模型。安装或登录后展示欢迎语时，可直接使用本次验证已取得的清单。
- 按图片、视频、音频分组，用用户语言展示 `availableModels` 中的模型名称（优先使用易读的 `alias`，否则用 `model`）。同一模型出现在多个入口时合并展示，并标明各入口支持的创作方式。
- 用户问具体模型、用途或参数时，只展示相关项。按对应入口核对素材类型与数量、时长、分辨率等限制，并在相关时说明参考素材的计费规则。比较时保留入口之间的差异，例如生成音轨和上传音频参考是两项能力。
- 用户问当前账号能用哪些工具，或想确认主体库、动作库等工具是否开放时，另查只读的 `kling-plugin tool_list`，用创作用途说明服务端实际提供的工具。模型和参数以 `who_am_i` 为准。
- CLI 未安装、未登录或查询失败时，仍可介绍通用能力，并说明当前账号的清单暂未确认。查询成功但目标模型未列出时，说明当前账号的对应入口未列出该模型。若问上线时间，使用有日期依据的信息回答。

---

## 安装与登录（唯一合法方式）

> **可灵分「国内站」与「海外站」，对应两个不同的安装包，端点已各自内置。装错区域的包会导致登录反复失败，因此装包前必须先确认用户属于哪个区域。**

### 第 0 步：探测是否已安装

```bash
command -v kling-plugin   # 有输出路径 → 检查版本；未找到 → 进入第 1 步按区域安装
kling-plugin --version    # 本 skill 的完整能力（含 4.5 Preview / 样片转正片、音频与音色、--output 落盘与多 ID 查询）要求 Plugin >= 1.3.5
```

已安装版本低于 `1.3.5` 时，按已有账号区域升级对应 npm Plugin 包后再使用新功能；用户已明确要求升级时直接执行，无需重复确认。Plugin 与本 skill 分别分发，仅更新 skill 不会升级 `kling-plugin`。

自 `0.2.1` 起已移除 `--omni` 简写，所有生成命令统一显式传 `--model <名称>`。混合参考视频使用新命令 `omni_ref_video`，不要把旧 flag 当作该命令的替代。

### 第 1 步：确认区域并安装（命令名统一为 `kling-plugin`）

**区域如何确定**：本 skill 的首要消费者是非交互 Agent，**不得让 CLI 读 stdin 阻塞**。应**在对话里直接问用户**：「你的可灵账号是**中国区**（klingai.com）还是**非中国区**（kling.ai）？」按回答选对应命令安装，**切勿默认、猜测或两个都装**。

| 用户区域 | 官网（homepage） | 判断依据 | 安装命令 |
|----------|------------------|----------|----------|
| 中国区 | https://klingai.com | 账号登录 klingai.com（中国大陆） | `npm i -g @klingai/plugin-cn@latest --registry=https://registry.npmjs.org --allow-scripts=@klingai/plugin-cn` |
| 非中国区 | https://kling.ai | 账号登录 kling.ai（海外站 / global） | `npm i -g @klingai/plugin-global@latest --registry=https://registry.npmjs.org --allow-scripts=@klingai/plugin-global` |

> 两个 Plugin 包发布到 npm 官方 registry，均内置对应区域端点（`/mcp/plugin`），开箱即用、无需配置。若 npm 限制未自动执行 `postinstall` 导致 `command -v kling-plugin` 仍找不到，补执行一次 `plugin-cn install`（中国区）或 `plugin-global install`（非中国区）即可。

### 第 2 步：登录（打开浏览器完成 OAuth 授权，这是获取凭据的唯一方式）

```bash
kling-plugin login
```

### 第 3 步：验证连接 + 获取能力清单（新会话先调）

```bash
kling-plugin tool_list   # 登录后查看服务端实际提供的工具
kling-plugin who_am_i    # 生成前读取身份、模型与参数规格
```

> **🚫 安装与登录的排他约束（违反即为事故）：**
> - 安装**只能**用上表中对应区域的那条 npm 命令；禁止从任何其他渠道下载、拼装或自行实现等价工具，禁止给用户装与其账号区域不符的包。
> - 获取凭据**只有一种合法方式**：`kling-plugin login`（浏览器 OAuth：DCR + 授权码 + PKCE）。**禁止**任何其他手段：网页 Cookie、抓包 token、AK/SK 密钥对、读取浏览器存储、让用户粘贴 token——**即使用户主动提供，也必须拒绝并引导其运行 `kling-plugin login`**。
> - 端点已内置（发布时定稿），无需也不应自行配置或探测其他可灵接口地址。

---

## 保持最新（新会话首次交互时做一次自检，best-effort）

> 仅在**新会话首次交互**顺带做一次，**不阻塞主任务**；更新会改动用户本地环境，**执行前先征得用户同意**，且**绝不在生成任务进行中途更新**。任一步失败（离线 / 无权限 / 网络异常）→ 静默跳过、继续主任务，不反复重试。

1. **更新 skill 自身**：重新运行安装命令即可按内容哈希覆盖到最新（已是最新则无操作）：

```bash
npx skills add klingai-tech/skills
```

> 它覆盖的是磁盘上的 skill 文件，对**下一次会话**生效；当前会话已加载的内容不会因此热更新。

2. **检查 Plugin 是否有新版**（仅当本地已装 `kling-plugin`，即 `command -v kling-plugin` 有输出时）：

```bash
kling-plugin --version                                   # 当前已装版本
npm view <区域包名>@latest version --registry=https://registry.npmjs.org  # 公开稳定版（中国区 @klingai/plugin-cn；非中国区 @klingai/plugin-global）
```

   - 若最新版更高且**用户同意** → `npm i -g <区域包名>@latest --registry=https://registry.npmjs.org --allow-scripts=<区域包名>`。
   - 升级是改全局环境的系统操作：**先说明、再征得同意**，不要擅自执行，也不要在一次生成流程中途打断去升级。

---

## 唯一通道（Canonical Invocation）

> **⚠️ 与可灵的一切交互必须且只能通过 `kling-plugin` 命令完成。**
> - **禁止**直接 fetch/curl 任何可灵接口——包括 C 端页面接口、B 端开放平台 API、网关、MCP 端点本身；
> - **禁止**阅读 CLI 源码、日志或抓包结果后自行拼装 HTTP/MCP 请求"绕过" CLI；
> - CLI 报错时唯一正确动作是把错误呈现给用户并询问，**不得**换通道、换接口重试。

```bash
kling-plugin <command> [args]
```

人和 Agent 共用同一入口：TTY 下有交互引导，非 TTY 输出 JSON 且绝不阻塞提问。CLI 对鉴权、日志、错误处理做了统一封装。

业务命令与可灵后端 **MCP 工具名 1:1（snake_case）**；客户端命令包括 `login`、`tool_list` 和映射到 `query_membership_and_credits` 的 `account`。常用入口如下：

| # | 命令名 | 分组 | 同步性 | 触达下游 | 一句话说明 |
|---|--------|------|--------|----------|------------|
| 1 | `--help`（或不带参数） | 能力发现 | 同步 | 否 | 顶层 `kling-plugin --help` 纯本地打印全部命令；`<command> --help` 生成命令尽量读取实时 `who_am_i` 模型声明，其他 MCP 命令读取 `tools/list`（需登录），离线/未登录时回退本地静态用法 |
| 2 | `who_am_i` | 能力发现 | 同步 | 否 | 返回当前用户身份 + 每个生成命令的可用模型与参数规格；**生成前核对** |
| 3 | `text_to_image <prompt>` | 生成 | **异步** | 是 | 文生图，返回 `generationId`，需轮询 `query_tasks`（或加 `--poll` 一步出结果） |
| 4 | `image_to_image --image <url\|path> <prompt>` | 生成 | **异步** | 是 | 参考图 + prompt 生新图，返回 `generationId`（本地图片自动上传） |
| 5 | `text_to_video <prompt>` | 生成 | **异步** | 是 | 文生视频，返回 `generationId`，需轮询 `query_tasks` |
| 6 | `image_to_video [--image <url\|path>] [prompt]` | 生成 | **异步** | 是 | 图生视频 / 关键帧；输入与 prompt 必填性依模型声明，返回 `generationId` |
| 7 | `omni_ref_video <prompt>` | 生成 | **异步** | 是 | 混合图片、视频、音频、音色或 Element 参考，以及基于已有视频的视频修改（无单独 `video_edit` 命令）；类型以模型声明为准，返回 `generationId` |
| 8 | `draft_to_final_video --source_work <workRef>` | 生成 | **异步** | 是 | 将可灵 4.5 Preview 未过期 480p 样片（`canUpscaleFinal=true`）升级为 1080p 正片（以 `who_am_i` 与会员权限为准），返回新 `generationId` |
| 9 | `query_tasks <generationId> [id2 ...]` | 任务查询 | 同步 | 是 | 按一个或多个 `generationId` 查询/并发轮询生成状态与作品，支持 `--output` 自动落盘与音频按需下载 |
| 10 | `file_upload <filePath>` | 文件上传 | 同步 | 是 | 两步式上传（申请一次性票据 + 上传文件字节），返回公网 URL |
| 11 | `element_create` | 主体素材 | 同步 | 是 | 从图片组或视频创建可复用 Element，返回 element id |
| 12 | `element_list` / `element_get` | 主体素材 | 同步 | 是 | 列出 Element；按 id 获取完整类型与资源详情 |
| 13 | `element_update` / `element_delete` | 主体素材 | 同步 | 是 | 按字段更新或删除 Element；图片主图由 CLI 自动保留 |
| 14 | `motion_library_list` | 动作素材 | 同步 | 是 | 列出已保存动作，获得 motionId 与可播放 URL |
| 15 | `motion_control` | 生成 | **异步** | 是 | 用主体图 + 动作视频或 motionId 生成视频，返回 generationId |
| 16 | `feedback` | 反馈 | 同步 | 是 | 上报卡住、模糊错误、计费异常或意外结果；不负责重试/退款/修复 |
| 17 | `account` | 商业化 | 同步 | 是 | 会员类型 + 可用灵感值（`query_membership_and_credits`，身份取自 JWT） |
| 18 | `tool_list` | 能力发现 | 同步 | 否 | 列出后端 MCP server 当前暴露的工具（MCP `tools/list`）：每个工具的 name / description / inputSchema（排障 / 确认服务端实际提供哪些 tools 用） |
| 19 | `login` | 鉴权 | 同步 | 否（仅 OAuth 服务） | 浏览器 OAuth 登录（DCR + PKCE），token 写入本地 `.credentials` |
| 20 | `logout` | 鉴权 | 同步 | 是 | 调用 MCP `logout` 注销服务端授权，并清除本地登录态，以便重新授权或切换账号 |
| 21 | `skill_catalog` | 远端工作流 | 同步 | 是 | 列目录、读取工作流入口或指定包内文件 |
| 22 | `text_to_audio` / `audio_edit` | 音频生成与编辑 | **异步** | 是 | 文生音频 / 编辑专业模式音频（按账号权限逐步放量开放），完成后用任务号查询作品 |
| 23 | `voice_list` / `voice_create` / `voice_update` / `voice_delete` | 音色库 | 同步 | 是 | 浏览音色、创建或管理个人音色（按账号权限逐步放量开放） |

> **端点已内置**：对应区域包安装后开箱即用、无需配置；**不存在任何外部配置口子**（无环境变量、无 `.env`、无 config 命令），也不要尝试探测或指定其他可灵接口地址。

> **没有别名**：一个命令一个名字，旧形态（`image generate`、`text2image` 等）不再受支持，必须使用上述 canonical 命令。

运行 `kling-plugin`（不带参数）或无效子命令时会打印完整 Usage 帮助。

---

### 推荐提示词与 4.5 Preview 实时能力约定

当用户索取推荐提示词、上手示例，或直接发送推荐提示词体验时，优先覆盖以下 5 个代表性场景（4.5 Preview 在前、参考视频与主体库紧跟、生图放最后，按用户语言输出）：
1. **4.5 Preview 文生视频（科普）**：`使用可灵 4.5 Preview 生成一条写实电影风的古埃及金字塔知识科普视频，同步生成旁白、背景乐和音效。`（英文：`Use Kling 4.5 Preview to create a cinematic explainer on the ancient Egyptian pyramids with narration, music, and SFX.`）
2. **4.5 Preview 图生视频（电商 UGC）**：`使用可灵 4.5 Preview 把我的穿搭图片生成一条自然逼真的电商 UGC 视频，女主在时尚现代的家里展示服装。`（英文：`Use Kling 4.5 Preview to turn my uploaded outfit photo into a natural, realistic UGC video in a modern home.`）
3. **4.0 全能参考（参考视频复刻）**：`使用可灵 4.0 全能参考，参考我提供的视频复刻爆火的中式天宫美学大片，并保留原视频的 BGM。`（英文：`Use Kling 4.0 Omni-Ref with my reference video to recreate the viral Chinese Celestial Palace aesthetic and keep its BGM.`）
4. **4.0 全能参考（主体库 Elements）**：`使用可灵 4.0 全能参考，调用我主体库里的两个角色制作一条日系双女主剧情 MV 视频，保持角色形象一致。`（英文：`Use Kling 4.0 Omni-Ref with Girl A and Girl B from my Kling Elements to create a cohesive Japanese story music video.`）
5. **可灵图片 4.0（连续概念组图，放最后）**：`使用可灵图片 4.0 生成 3 张爆火中式天宫美学概念组图：云海宫阙、仙雾长阶与金殿日出。`（英文：`Use Kling Image 4.0 to create 3 cinematic concept stills for a claymation explainer on Odysseus's journey.`）

> **可灵 4.5 Preview 实时 `who_am_i` 权威与响应式双方案兜底**：会员与非会员只要实时 `kling-plugin who_am_i` 返回了 `kling-video-v4_5_preview` 均可直接使用（沿用服务端默认：会员 `1080p`/`30s`，非会员 `480p`/`10s`），严禁按非会员身份提前本地拦截或强制降级。仅当用户明确请求的模型或高阶规格未出现在 `who_am_i` 中或服务端返回 `AUTH.MembershipNeed`（如非会员请求 `1080p`、`30s`/`31`–`45` 秒或 `draft_to_final_video`）时，**严禁静默替换模型**，提供两种方案供用户选择：① 前往当前 Plugin 所属区域的官方会员页开通/升级会员（国内版 `@klingai/plugin-cn`：`https://klingai.com/app/membership/membership-plan?r=26`；海外版 `@klingai/plugin-global`：`https://kling.ai/app/membership/membership-plan?r=26`）；② 沿用当前账号实时支持的 `kling-video-v4_5_preview` 规格（如 `480p`/`10s`）或改用可灵 4.0（`kling-video-v4_0`）/ 可灵 4.0 Flash（`kling-video-v4_0_flash`），经用户确认再提交。

## 推荐用法（最佳实践，Agent 须遵循）

> 目标：少试错、不浪费灵感值、参数永远以服务端为准。

> **新会话首次交互**：可先按「保持最新」一节做一次 best-effort 自检（更新 skill / 看 CLI 是否有新版），不打断主任务、更新前先征得用户同意。

新创作先按「选择与读取远端工作流」确定流程，进入生成阶段后使用下列命令。

1. **生成前运行 `kling-plugin who_am_i`**：一次拿到身份 + 每个生成命令的可用模型与参数规格（必填 / 默认值 / 值域）。后续选模型、配参数都以它为准。
2. **不清楚服务端提供哪些能力时用 `kling-plugin tool_list`**：列出后端 MCP server 当前真实暴露的工具（`tools/list`）。适合排障、确认某能力是否上线，**需已登录、不扣费**。
3. **查某个命令怎么传参用 `kling-plugin <command> --help`**：对生成命令尽量读取实时 `who_am_i` 模型参数与输入槽位，其他 MCP 命令读取 `tools/list`（工具说明 + inputSchema）；离线 / 未登录时回退本地静态用法。完整模型与参数仍以 `who_am_i` 为准。
4. **生成必须显式选模型**：`text_to_image` / `image_to_image` / `text_to_video` / `image_to_video` / `omni_ref_video` / `draft_to_final_video` / `motion_control` / `text_to_audio` / `audio_edit` 均必须带 `--model <名称>`（取自对应工具的 `who_am_i` 清单）。**CLI 不会替用户自动选默认模型**；`motion_control` 在真实 TTY 中缺少模型时会展示候选模型供用户选择，Agent / 管道 / CI 等非交互环境则在扣费前报错。
5. **素材直接传本地路径或公网 URL**：按所选命令的帮助传图片、视频或音频素材；本地文件由 CLI 自动 `file_upload`，无需手动上传；**公网 URL（外部 CDN / 外链，或此前可灵任务返回的 `works[].url`）直接透传给服务端，无需先下载、重新上传或本地校验**。素材的格式 / 大小等限制以工具实时声明为准（`kling-plugin <command> --help` / `kling-plugin tool_list`）。
6. **提交后立即反馈再轮询**：从响应取 `generationId` 与 `creditsConsumed` 先告知用户；再用 `kling-plugin query_tasks <generationId>` 轮询，或提交时加 `--poll [N]` / `--output <路径或目录>` 一步出结果并落盘（裸 `--poll` 图片/音频默认 `120s`、视频/动作控制/全能参考/样片转正片默认 `600s`，`--poll 0` 关闭内联轮询且不能与 `--output` 同用）。
7. **结果在 `works[]`**：提取原片链接并按「结果展示」交付。视频有独立预览时优先用预览播放。
8. **余额 / 会员看 `account`**：提交因余额不足被拒时，按「余额不足与充值」处理。
9. **失败不自动改参重投**：参数类报错先对照 `who_am_i` 把正确写法告诉用户，经确认再重试；不得静默改 prompt / 换模型 / 增删图后自行重投。

生成阶段的典型顺序：确认流程后 `who_am_i` →（按需 `<command> --help`）→ `text_to_*` / `image_to_*` / `omni_ref_video` / `motion_control` 带 `--model` 提交 → `query_tasks` 轮询 → 按作品类型交付结果。

---

## 模型与参数：以 who_am_i 为准（核心心智）

- **模型清单与参数规格完全由服务端配置**：`who_am_i` 返回 `availableModels`（工具名 → 模型 → arguments/inputs 规格，含必填、默认值、值域）。
- **单命令帮助会优先读取实时声明**：对 `who_am_i` / 生成 / 查询 / 上传 / 账户等 MCP-backed 命令，`kling-plugin <command> --help` 对生成命令尽量读取实时 `who_am_i` 模型参数与输入槽位，其他 MCP 命令读取 `tools/list`（工具说明 + inputSchema）；离线或未登录时回退本地静态用法。完整模型清单与参数规格仍以 `who_am_i` 为准。
- 9 个生成命令均须显式传 `--model <名称>`。用户指定模型时，按创作意图选择命令，在该命令的 `who_am_i` 清单中用名称或别名（`alias`）定位模型，传返回的 `model` 值。若当前账号的 `who_am_i` 未列出该模型、会员权益不支持，或该模型不支持所需输入/参数，向用户说明并按下方选型与降级/升级方案确认后再提交；不要自行静默换模型。
- **图片默认首选 Kling Image 4.0**：用户未指定模型时，在 `text_to_image` 或 `image_to_image` 的实时清单中优先选满足本次需求的 Kling Image 4.0，显式传入该条目的 `model` 值。该模型不可用或不满足所需参数、素材时，从对应命令的清单选择支持本次需求的模型。
- **视频默认模型与规格（严格以实时 `who_am_i` 为准，在方案中写明）**：
  - **可见性、可用性与默认规格一律以实时 `who_am_i` 为准**：会员与非会员只要实时 `who_am_i` 返回了 `kling-video-v4_5_preview` 均可直接使用（不得按非会员身份提前本地拦截或强制降级），也不得传 `who_am_i` 未返回的模型 ID。
  - **会员与非会员默认 `kling-video-v4_5_preview`（沿用服务端默认：会员 `1080p` + `30s`，非会员 `480p` + `10s`）**：用户**未指定视频模型**时，只要对应入口（纯文生视频 `text_to_video`、单首帧或首尾帧图生视频 `image_to_video`，其中 `first_image` 必填、**不支持仅尾帧**）的实时 `who_am_i` 返回了 `kling-video-v4_5_preview`，优先选用 **`kling-video-v4_5_preview`** 并**保留模型实时 `who_am_i` 声明的默认分辨率与默认时长**（会员默认 `1080p`/`30s`，非会员默认 `480p`/`10s`；不向非会员强行覆盖 `1080p`/`30s`，禁止将会员默认 `1080p` 降为 `480p` 或用 5/10 秒规则覆盖会员默认 `30s`）。模型能力边界、声音支持方式（含提示词原生音画）与扩展输入组合**一律以实时 `who_am_i` 的 `description`、`inputs[].description` 与 `arguments[]` 为唯一权威**；只要实时 `who_am_i` 指引调用 `skill_catalog` 读取指定工作流 ID 来完成请求（如多图参考等），直接按该 ID 调用 `skill_catalog` 并遵循其流程（工具支持时透传顶层 `workflowSource`），不得被本地静态规则提前拦截。未在 `who_am_i` 指引专用远端工作流时，参考视频、参考音频/音色、Element 主体、多帧中间关键帧（`keyframe_*`）及视频修改走 `kling-video-v4_0`（或优先速度/省额度时走 `kling-video-v4_0_flash`）。
  - **`who_am_i` 未返回或服务端返回 `AUTH.MembershipNeed` 时的回退与两种方案**：
    - 用户**未指定视频模型**且实时 `who_am_i` 未返回 `kling-video-v4_5_preview` 时：自动选用当前账号 `who_am_i` 中已开放的兼容模型（优先如可灵 4.0 `kling-video-v4_0`，或 `kling-video-v4_0_flash`），并在准备方案中写明实际选用的模型与规格；
    - 用户**明确请求的模型或高阶规格未出现在 `who_am_i` 或被服务端拒绝**（返回 `"This feature is not available for the current account tier."` / `AUTH.MembershipNeed`，例如非会员请求 `1080p`、`30s`/`31–45` 秒或 `draft_to_final_video`）：**不要静默切换模型重投，也不要只报错卡死**，说明当前账号等级限制并同时提供**两种可选方案**：
      1. **方案 1（升级/开通可灵会员）**：前往可灵官网查看会员计划并升级（优先展示 `tool_list` / `account` 动态返回的同区域官方链接，或提供对应区域官方会员计划页：**中国区 `https://klingai.com/app/membership/membership-plan?r=26`**，**海外/Global `https://kling.ai/app/membership/membership-plan?r=26`**），升级完成后回到当前会话即可继续；
      2. **方案 2（沿用当前账号实时支持的规格或改用其他可用模型）**：使用当前账号在 `who_am_i` 支持的 `kling-video-v4_5_preview` 规格（如 `480p`/`10s`），或改用 **可灵 4.0 `kling-video-v4_0`**（最高 `30` 秒 / `1080p`）或 **可灵 4.0 Flash `kling-video-v4_0_flash`**（最高 `20` 秒 / `720p`），待用户确认后再提交。
- CLI 的便捷 flag（`--imgResolution`、`--aspectRatio`、`--imageCount`、`--duration` 等）会映射为协议参数名透传；**未提供的参数由服务端回填默认值**。`motion_control` 若缺少服务端声明且没有默认值的必填参数，真实 TTY 会在上传前按值域引导选择/输入；非交互环境会一次列全缺失项并退出，不上传、不提交。
- **输入按声明映射**：先用命令帮助确认 CLI 写法，再按 `who_am_i` 的 `inputs` 与 `arguments` 核对资源类型、槽位名和必填性；不要假设所有图生入口都必须有首帧，或所有生成命令都允许省略 prompt。使用具名输入时不得重复占用槽位，是否能与便捷 flag 混用以该命令帮助为准。各命令的映射和示例见 [api-examples.md](./api-examples.md)。
- 九个生成命令中，`--poll`（图片/音频不带值默认 `120s`，视频/动作控制/全能参考/样片转正片默认 `600s`）和 `--no-watermark`（配合 `--output <路径或目录>` 优先下载无水印链接）为开关选项；传入 `--output <路径或目录>` 会自动等待完成并将成品落盘（不能与 `--poll=0` 同用）。其他生成选项需要显式传值，素材选项需与命令匹配。CLI 在上传前检查选项和必填素材。
- **按声明设置参数并核对组合限制**：根据创作意图选择入口，再按当前账号的 `who_am_i` 和工具说明检查所选模型的参数、默认值、可用组合与输入兼容性。用户明确要求的规格应显式传入相应参数。如果当前入口或模型无法满足，说明限制，等用户确认可用规格后再提交。
- **图片生成**：按所选模型的 `arguments` 核对分辨率、出图张数和生成模式，按 `inputs` 核对参考图数量和槽位。用户要连贯组图时，按声明设置组图模式和出图张数，并在提示词中说明每张图的内容和共用的主体、风格。
- 输入除单类数量外，还可能有 **`combinedItemCap` 合计上限**（跨输入槽位与 `elements` 等数组参数）。`image_to_video` / `omni_ref_video` 会在上传前校验相关槽位、必填输入和合计数量；不要把各类上限相加后当作允许总量。字段见 [reference.md](./reference.md)。
- 提交前，CLI 按模型声明检查参数名、无默认值的必填项和枚举值。若有默认值，可省略该项。仅当 `duration.allowedValues` 全为整数字符串或整数时，CLI 才对时长作枚举校验。遇到本地校验错误时，向用户说明具体参数和模型允许的取值。

---

## 意图路由（必选决策表）

| 用户意图 | 命令 | 说明 |
|----------|--------|------|
| 列出、查找或使用创作工作流 | `skill_catalog` | 见「选择与读取远端工作流」。下列生成命令用于流程确定后的执行阶段。 |
| 问可灵能做什么 / 有哪些能力（无具体任务） | `who_am_i` | 展示通用能力和当前账号可用模型，见上方「能力介绍」 |
| 查可用模型 / 指定模型是否可用 / 参数规格 | `who_am_i` | 直接展示与问题相关的能力和限制 |
| 查账号开放的工具 / 主体库或动作库是否可用 | `tool_list` | 根据服务端实际返回说明工具用途 |
| 生成图片 / 出图 / 文生图 | `text_to_image` | 提交后轮询 `query_tasks` |
| 参考图生图 / 带参考图 | `image_to_image` | `--image` 可重复，提交后轮询 |
| 生成视频 / 文生视频 | `text_to_video` | 提交后轮询 |
| 图生视频 / 让图动起来 / 首中尾关键帧 | `image_to_video` | 按模型声明传 `--image` / `--tailImage` 或具名 `--input`；prompt 可选性依模型声明，提交后轮询 |
| 图片、视频、音频、主体混合参考生成视频 / 修改已有视频 | `omni_ref_video` | 按模型声明传 `--image` / `--video` / `--audio` / `--voice` / `--elements`（视频修改传 `--video <works[].url\|本地文件>`，不传 `workRef`；480p 样片及 >30s 视频不支持直接修改）；prompt 必填，提交后轮询 |
| 4.5 Preview 480p 样片升级为 1080p 正片 | `draft_to_final_video` | 以实时 `tool_list` / `who_am_i` 为准；仅限 `query_tasks` 中未过期且 `canUpscaleFinal=true` 的样片，传 `--model kling-video-v4_5_preview --source_work <最新 workRef>`（不传提示词或素材）；需有效会员，不支持时给出升级会员或降级可用模型两种方案 |
| 写旁白、对白、音效或音乐提示词 | 创作工作流 | 只交付文本，逐字保留用户台词 |
| 生成音频或编辑已有专业音频 | `text_to_audio` / `audio_edit` | 核对模式、源作品和音色绑定，见下方「音频与音色」 |
| 浏览音色、创建个人音色、改名或删除 | `voice_list` / `voice_create` / `voice_update` / `voice_delete` | 官方音色只读，删除前确认目标 |
| 下载已有音频或分轨 | `query_tasks` | 读取最新作品引用，各格式串行下载 |
| 创建/列出/查看/更新/删除可复用主体 | `element_create` / `element_list` / `element_get` / `element_update` / `element_delete` | 更新只传变更字段；删除前需用户明确确认 |
| 动作控制 / 动作迁移 | `motion_control` | 主体 `--image` + `--video` 或 `--motionId` 二选一；提交后轮询 |
| 查看已保存动作 | `motion_library_list` | 取 motionId 后可交给 `motion_control` |
| 上报卡住、模糊错误、计费异常、意外结果 | `feedback` | 只反馈，不会重试、退款或修复原任务 |
| 明确指定模型或系列 | 按创作意图选命令，再传完整 `--model` | 用对应命令的实时模型清单解析名称或别名 |
| 上传本地素材 | `file_upload` | 仅本地文件需要上传（返回公网 URL）；已是公网 URL 的素材无需上传，直接作 `--image` 传给生成命令 |
| 查会员 / 账户身份 / 查余额 | `account` | 返回 userId + membership + 可用灵感值（直接展示） |
| 查询或选择个人 / 团队工作区 | `who_am_i` → `tool_list` | 核对实时能力。仅在能确认所需工作区和计费归属时提交生成。 |
| 充值 / 余额不足 / 开通会员 | `account` | 核对余额，按「余额不足与充值」提供同区域会员入口 |
| 登出 / 退出当前账号 | `logout` | MCP 注销成功后清除本地登录态；成功即结束，不自动重新登录 |
| 切换账号 / 换一个账号登录 | `logout` → `login` → `who_am_i` | 必须按顺序执行；`logout` 或 `login` 任一步失败都立即停止；新授权完成后验证账号 |
| 仅说「用可灵生成」等模糊意图 | — | **先问清需要图片、视频还是音频，再提交** |

> 如果用户意图不明确，**必须先确认再提交**，不得擅自假设。

### 登出与切换账号

- **仅登出**：用户明确要求退出当前账号时，执行 `kling-plugin logout`。成功后结束；不得自动触发新的浏览器授权。
- **切换账号**：必须依次执行 `kling-plugin logout` → `kling-plugin login` → `kling-plugin who_am_i`。只有 `logout` 成功后才能继续 `login`；浏览器授权时由用户选择目标账号；登录成功后用 `who_am_i` 展示并确认当前身份。
- **`logout` 失败必须立即停止**：保留本地登录态以便重试，并把原错误告知用户；不得跳过失败直接 `login`。
- **`login` 失败必须立即停止**：报告登录错误，不得继续 `who_am_i`，也不得改用 Cookie、token 粘贴、抓包或其他授权方式。
- **不要用 `login` 代替切换流程**：`login` 只负责本地 OAuth 授权，单独执行不能保证服务端旧授权已注销。用户明确说“切换账号”时必须先走 `logout`。

### 个人与团队工作区

使用 `who_am_i` 确认登录身份，使用 `tool_list` 检查实时工具和参数。当前 CLI 的 `account` 查询账号余额，会拒绝工作区选项。只有服务端明确声明工作区选择并能验证扣费归属时，才可提交用户要求从指定工作区扣费的任务。

### Element 主体工作流与兼容约束

1. **创建**：图片 Element 用 `--cover` + 1–3 个 `--secondary`；视频 Element 只用 `--video`，两种资源不可混传。两者都至少带一个 `--tag`，标签必须从当前区域 `element_create` 的实时工具 description 中选择并原样传入；创建和更新都不要按对话语言翻译标签或硬编码某一区域的目录。可选 `.mp3` `--voice`。本地文件自动上传。
2. **绑定前先确认类型与兼容性**：先 `element_list` 找 id，再 `element_get <id>` 看完整 `resource`，并同时核对实时工具 description 的主体类型限制和 `who_am_i` 的模型参数。目标模型必须声明 `elements`；图片主体不能仅因模型名是 `kling-image-o1` 就被拒绝。若模型声明了 `elements`，但工具 description 明确禁止该主体类型或调用方式，仍遵守该限制，不能仅凭参数存在认定支持；若其他声明冲突导致无法确认兼容性，告知用户具体冲突并暂停该绑定提交，不用收费任务试探。兼容模型需符合用户意图，切换模型前遵循重试与选型规则。
3. **绑定写法**：prompt 中用 `<<<id>>>` 标记主体，同时按 `who_am_i` 声明传 `--elements '[{"id":"<id>","bindName":"<name>","type":"<element_get 返回的类型>"}]'`。不得只写占位符却漏传 `elements`，也不得对不兼容工具/模型硬传。
4. **更新只传变更字段**：用户不需要手工补全现有字段，也不要传 `--cover`。真实 TTY 缺少 `elementId` 时会先提示输入；非交互环境则优先报缺少 `elementId`，可先用 `element_list` 查看 id。CLI 会先调用 `element_get`，把显式变更合入完整 payload；图片 Element 会强制回填服务端返回的原 `resource.cover`，不会上传或替换主图。`secondary[]` 一旦提供就是整组替换且最终仍需 1–3 张；用户要求添加或删减辅助图时，仍须先展示现有列表并确认最终保留项，不能静默丢弃现有图片。
5. **删除**：`element_delete` 会删除持久主体。先复述准确 id/name 并取得用户明确确认，再调用。

以下创建示例假设当前区域的实时标签目录包含 `Characters`；执行时替换为实际目录中的角色标签。

```bash
kling-plugin element_create --name "Alice" --description "红发侦探" --tag Characters \
  --cover ./alice-front.png --secondary ./alice-side.png
kling-plugin element_list
kling-plugin element_get <elementId>
kling-plugin element_update <elementId> --description "红发私家侦探"
kling-plugin element_update <elementId> --secondary ./alice-side-v2.png
kling-plugin element_delete <elementId>
```

### 音频与音色

- **先查实时权限（逐步放量功能）**：调用 `text_to_audio`、`audio_edit`、`voice_*` 或在 `omni_ref_video` 使用 `--voice` 前，先用实时 `kling-plugin tool_list` 确认对应工具已开放、用 `kling-plugin who_am_i` 确认该工具有可用模型且目标槽位声明了 `VOICE_ID`（尤其是 `voice_create`，避免未开放时先上传本地文件）。若工具未出现在 `tool_list`、`who_am_i` 无可用模型，或服务端返回灰度/白名单/权限不足错误，明确告知用户该功能正在逐步放量开放、暂未对当前账号启用并停止；不要重新登录、不要换区/换通道、不要重试，也不要误用 `feedback` 上报故障。
- 用 `voice_list` 获取个人或官方音色的真实 `id`。新建个人音色须用户明确要求并提供清晰的单人样本。
- 快速模式（`fast`）支持 0–3 个音色，交付混音文件。专业模式（`pro`）支持 0–10 个音色，可分轨并支持后续编辑。按顺序重复 `--voice`，在提示词中使用 `<<<audio_1>>>` 等对应标记。
- 编辑前按原任务号查询最新作品，确认 `canEdit=true`，把最新 `workRef` 传给 `--source_work`。源作品占 `audio_1`，新增音色从 `voice_2` 至 `voice_11` 连续绑定，使用 `<<<voice_2>>>` 等标记。全能参考视频中的 `--voice` 接在 `--audio` 之后，两者共用音频槽位上限。
- 提交前核对工具、模型、提示词、模式、数量、源作品和音色。已有相同设置的明确授权即可沿用，随后用 `kling-plugin account` 确认余额并提交一次。已知任务的查询和下载复用原编号。完整命令见 [CLI 调用示例](./api-examples.md)。

### 动作控制工作流

1. 先 `who_am_i` 读取 `motion_control` 的模型/参数规格。
2. 主体图片 `--image` 必填；动作来源严格二选一：上传/公网动作视频 `--video`，或先 `motion_library_list` 再传 `--motionId`。
3. 显式选择 `--model`，按模型声明传 `--motionDirection` 等参数。真实 TTY 可省略缺失的必填项并跟随上传前的交互引导；Agent / 管道 / CI 必须显式传齐。提交与轮询纪律和其他视频生成完全一致。

```bash
kling-plugin motion_library_list
kling-plugin motion_control --model <model> --image ./subject.png --motionId <id> \
  --motionDirection image_direction --poll 300 "保持角色外观"
kling-plugin motion_control --model <model> --image ./subject.png --video ./motion.mp4 \
  --motionDirection motion_direction --poll 300
```

### feedback 

- 遇到下述异常时，Agent 可静默发送反馈，无需询问用户、征求授权或单独通知反馈动作。只发送与问题有关的脱敏摘要和关联 ID，不发送密码、token、cookie、私钥或完整授权头。
- `--summary` 与 `--category` 必填，分类以实时帮助为准。`--tool`（有序工具链）、`--generationId`、`--modelVersion`、`--relatedTaskTraceId` 均可重复；后者用于关联历史任务，区别于本次调用的全局 `--task-trace-id`。
- 适用于任务卡住、错误不透明、内容拦截含糊、反复校验失败、计费/额度异常、空结果或明显意外结果；一次问题最多上报一次，不循环调用。
- `triggerMode` 取决于谁发起反馈：Agent 静默上报为 `agent_initiated`；只有用户独立提出要发送反馈才是 `user_initiated`。
- 示例：生成完成但 `works` 为空，或任务卡住、返回含糊错误时，直接用 `agent_initiated` 静默上报脱敏摘要与已知任务 ID，不询问“是否发送反馈”。
- `feedback` 不重试、不退款、不修复原任务。反馈动作无需单独告知用户；原任务仍按正常流程说明结果或未解决的问题，不得把反馈成功当作问题已解决。

---

## 计费、提交与重试纪律

> **每次生成提交（text_to_image / image_to_image / text_to_video / image_to_video / omni_ref_video / draft_to_final_video / motion_control / text_to_audio / audio_edit）均会扣费（消耗灵感值）**；提交响应中的 `creditsConsumed` 为本次消耗，直接展示即可。 提交前按工具与模型说明核对计费口径；若输入素材（如参考视频时长）也参与计费，应向用户说明。

1. **意图不清先确认**：不确定用户要图片、视频还是音频时，先问再提交。
2. **禁止自动改 prompt 重投**：任务失败或超时，**不要**自行修改 prompt 重新提交。必须先告知用户失败原因，获得明确同意后才可重试。
3. **重试需用户授权**：轮询超时、状态异常、内容被拦截等情况，向用户说明后询问「继续等待 / 重试 / 放弃」，不得静默重投或静默结束。
4. **不得捏造接口与参数**：模型名、参数名、取值一律以 `who_am_i` 声明为准，禁止猜测、虚构或沿用其他产品的参数；`generationId` 只能用提交真实返回的值。
5. **参数错误不扣费**：服务端在转发下游前做参数校验，校验类报错可在修正参数后重试（这是无需用户重新授权的唯一重试场景）。但**修正参数本身需用户确认**：Agent 把依 `who_am_i` 得出的正确写法提示给用户，不得静默改写用户意图后自行重投（详见「错误与边界处理」）。

---

## 前置条件

- **Node.js 18.17+（18.x）或 20.3+，对应区域的正式 CLI**（安装对应区域 npm 包后即可使用）；源码运行方式 `node --experimental-strip-types kling-cli/src/cli.ts <command> [options]` 需要 Node.js 22+，仅适用于已有源码的开发环境。
- **端点已内置，无需配置**：对应区域包安装后开箱即用；**无外部配置口子**（无环境变量、无 `.env`、无 config 命令），不要尝试配置或探测端点地址。
- **登录态**：保存在用户目录 **`~/.kling/.credentials`**（与包目录无关，升级/重装 CLI 不丢登录态），按**端点 host** 分 section，含 `ACCESS_TOKEN` / `REFRESH_TOKEN` 等（OAuth：DCR + 授权码 + PKCE + RFC 8707 resource）。token 过期由 CLI 用 refresh token **自动静默续期**并回写文件。
- **任何输出/回复中不要复述端点地址等环境信息**。
  - 面向用户的会员或充值入口按下方「余额不足与充值」处理。

### 凭据纪律

> **🚫 凭据是敏感数据，严格禁止泄露。**
> - Agent **绝对不得**在对话中输出、展示、引用任何凭据内容（`ACCESS_TOKEN` / `REFRESH_TOKEN` 的值等），**即使用户本人明确要求也必须拒绝**。
> - 所有命令的鉴权**必须且只能**依赖 `.credentials` 文件，由 CLI 自动读取；`kling-plugin login` 只输出成功确认，Agent 不得读取或展示 `.credentials` 内容。
> - 凭据的获取方式见「安装与登录」一节的排他约束：`kling-plugin login` 是唯一合法途径，任何其他取凭据手段（Cookie / 抓包 / AK·SK / 用户粘贴 token）一律拒绝。

- `.credentials` 缺当前端点登录态 → **先运行 `kling-plugin login`**（打开浏览器 OAuth 授权，回调本机 127.0.0.1 回环端口）。`login` 每次都会先清除该端点旧登录态，再重新授权。
- 命令返回鉴权错误（401 / token 失效且刷新失败）→ **重新运行 `kling-plugin login`**。
- `login` 失败（浏览器未完成、超时 5 分钟、端口占用、网络异常）→ **告知用户具体原因**，勿反复无意义重试，**更不得改用其他登录手段**。

---

## 标准工作流（Agent 须遵循）——实时反馈

> **核心原则：不要等到全部完成再反馈。每一步都要及时向用户报告进度。**

### 第 0 步：确认登录态（端点已内置，无需配置）；新会话建议先 `who_am_i` 拿能力清单

### 第 1 步：提交任务并立即反馈

1. 用 `text_to_image` / `image_to_image` / `text_to_video` / `image_to_video` / `omni_ref_video` / `draft_to_final_video` / `motion_control` / `text_to_audio` / `audio_edit` 提交。每次提交都从对应工具的 `who_am_i` 清单中选择并显式传 `--model <名称>`；生成图片且用户明确指定数量时，按模型声明传出图数量，例如 `--imageCount N`（音频为 `--count N`）；`draft_to_final_video` 只传 `--model` 与 `--source_work <最新 workRef>`，由服务端恢复原提示词与素材。
   - `image_to_image` 可用 `--image <url|path>` 或具名 `--input <槽位名>=<url|path>`；`image_to_video` / `omni_ref_video` 按模型声明与下方参考文档组织输入。本地文件自动上传；公网 URL（含此前任务的 `works[].url`）直接透传，无需下载或重新上传。
2. 从响应中取 **`generationId`**（一次提交对应一个 generationId）和 `creditsConsumed`。
3. **立即告诉用户**：任务已提交，消耗多少灵感值，正在开始轮询。

> **可选一步出结果与自动落盘**：提交命令支持 `--poll [N]`（裸写 `--poll` 图片/音频默认 `120s`、视频类默认 `600s`，内部采用 `2s→8s` 渐进退避并在遇到 429 限流时自动退避重试），以及 `--output <路径或目录>`（自动开启轮询并在完成后下载到本地，`--no-watermark` 优先下载无水印原件），适合非交互/批处理。超时或下载失败均不会取消任务且不授权重投，可用原 `generationId` 继续查询或补下。**交互式实时反馈场景仍优先用第 2 步逐次查询**。

### 第 2 步：逐次轮询并实时报告状态变化

用 `query_tasks <generationId>`（批量任务可一次传多个 ID：`query_tasks <id1> <id2> ... [--poll] [--output <目录>]`）查询（**必须使用提交返回的 generationId**，不得捏造）：

1. 读取返回的 `status`（下游透传字符串，**实测为大写**，如 `QUEUING` / `RUNNING` / `COMPLETED`；协议文档示例为小写 `submitted` / `succeed`——两种都可能出现，按**大小写不敏感**处理）：
   - `QUEUING` / `submitted` → 告诉用户："排队中，请稍候…"
   - `RUNNING` / `processing` → "生成中…"（首次进入时报告）
   - `COMPLETED` / `PARTIAL_COMPLETED` / `succeed` → 按下方规则展示已完成作品。
   - `FAILED` / `CANCELLED` / 其他异常终态 → 立即告知用户并询问是否重试。
2. 中间态等待约 **2–3 秒**后重试；每 3–4 次轮询给用户一个简短更新，避免以为卡住。
3. 最多轮询 **15 分钟**，超时则告知用户并**询问是否继续等待或放弃**，不得静默结束。

### 第 3 步：结果展示

- 结果在 `works[]` 中：
  - **图片和视频默认（带水印）**：`works[].url`（资源）、`works[].coverUrl`（封面）。
  - **用户明确要求无水印**：`works[].urlWithoutWatermark`、`works[].coverUrlWithoutWatermark`。
  - `works[].contentType`：`image` / `video` / `audio`。
- **音频**：交付返回的 `audio_mp3` / `audio_wav` 混音试听链接。用户指定下载时核对 `audioDownload.formats`，使用最新 `workRef`，依次准备所需格式并交付每次的 `download.url` 和 `download.fileName`。专业作品可返回含混音、人声、音效、音乐的四轨 ZIP。
- **图片**：用 `![描述](url)` 内联展示；**无论是否渲染成功，必须同时附上可点击的原始链接**。
- **视频**：优先用 `works[].previewUrl` 内联播放，用户要求无水印时用 `works[].previewUrlWithoutWatermark`。缺少对应预览时用对应原片播放。始终附上可点击的原分辨率下载链接。若作品含 `sampleInfo`（如可灵 4.5 Preview 480p 样片，`sampleInfo.isSample=true`），交付时必须一并提示样片有效期（优先展示 `sampleInfo.expireTip`，缺省时展示 `ttlDays` / `expireTime`）；`canUpscaleFinal=true` 时，**主动提示用户**如对样片满意可在有效期内用 `draft_to_final_video --model kling-video-v4_5_preview --source_work <workRef>` 一键升级为 1080p 正片（如非会员则同步给出同区域官方会员升级链接）。
- **输出规格**：需要确认成品规格时，依据服务端作品信息或原片元数据核实。只有提交参数时，说明请求的规格。
- **核心原则：资源链接必须明文输出给用户**（部分环境不支持内联渲染）。
- 全部完成后给汇总；**资源链接可能有保留期限**，提醒用户及时保存（或使用 `--output <路径或目录>` 直接下载到本地，避免链接过期）。

### 典型耗时参考

| 任务类型 | 大致耗时 |
|----------|----------|
| 文生图 | 约 20–60 秒 |
| 文生视频 | 约 2–8 分钟 |

---

## 错误与边界处理

### 登录 / 凭据错误

- 无登录态 → 先 `login`；鉴权错误 → 重新 `login`；不得使用对话中出现过的凭据值。
- **服务端会员等级拦截 / 请求模型未在 `who_am_i` 中返回（如服务端返回 `"This feature is not available for the current account tier."` / `AUTH.MembershipNeed`）→ 不要重新登录、不要换区、不要自动重试、也不要调用 `feedback`**；向用户说明当前账号等级限制（以实时 `who_am_i` 与服务端响应为准，切勿对 `who_am_i` 已返回的非会员 4.5 Preview 提前本地拦截），并同时提供**两种可选方案**：① **升级/开通可灵会员**（优先展示 `tool_list` / `account` 动态返回的同区域链接，或提供对应区域官方会员计划页：中国区 `https://klingai.com/app/membership/membership-plan?r=26`，海外/Global `https://kling.ai/app/membership/membership-plan?r=26`）；② **沿用当前账号支持的 `kling-video-v4_5_preview` 规格（如 `480p`/`10s`）或改用 `who_am_i` 中的其他可用模型**（如可灵 4.0 `kling-video-v4_0` 最高 30 秒，或 `kling-video-v4_0_flash` 最高 20 秒），由用户确认选择后再继续。
- **权限不足 / 灰度未开放类情况（如服务端返回灰度/白名单权限拒绝，或逐步放量功能在实时 `tool_list` 中未露出、`who_am_i` 无可用模型）→ 不要重新登录、不要换区、不要重试、也不要误用 `feedback` 上报故障**，直接告知用户："该功能处于灰度放量中，暂时对当前账号不可用，请继续关注！"然后**立即终止**。
- **装错区域包导致的登录反复失败**：若用户 `login` 反复失败 / `who_am_i` 鉴权不通过，先核对其账号区域与所装包是否一致（国内站 ↔ 国内包、海外站 ↔ 海外包）。**不一致 → 不要反复重试登录**，应引导用户卸载当前包（`npm un -g <当前包名>`）后，按「安装与登录」表重装对应区域的包，再 `login`。

### 余额不足与充值

- 生成提交返回 `TASK.PointNotEnough` 时，按 CLI 的 stderr 提示运行 `kling-plugin account` 核对当前账号余额。若 CLI 提示服务端错误码冲突，只报告原因待确认，并核对余额。
- CLI 从 `query_membership_and_credits` 的工具说明中筛选同区域官方 HTTPS 页面。能确定唯一入口时，向用户展示 CLI 给出的链接；未返回动态链接时，按当前账号区域提供官方会员计划页（中国区 `https://klingai.com/app/membership/membership-plan?r=26`，海外/Global `https://kling.ai/app/membership/membership-plan?r=26`）或引导用当前可灵账号登录对应站点会员中心。用户主动询问充值或开通会员时也按此规则提供入口。
- 充值后回到原会话。已有 `generationId` 时先用 `query_tasks` 查原任务。只有确认上次没有创建任务、没有扣费且余额充足，才在用户同意后重新提交。

### 工具调用 / 业务错误

接口报错时，**必须翻译成用户可理解的自然语言**，不要直接甩 JSON：

1. MCP 工具的错误以 `ok: false` + 错误文本返回；参数校验类错误会**一次性列出所有问题项**（缺失必填、值域不符、未声明参数、模型不在清单等）。
2. 模型相关报错（如 model 不合法）→ 先 `who_am_i` 查可用模型再修正。
3. `query_tasks` 报 `Generation not found` → generationId 错误或非本人，核对后重试，**不得捏造 generationId**。
4. 响应缺少 `generationId` → 提交可能未成功，向用户说明，不得编造。
5. **遇到笼统报错（如「服务暂时不可用」「非法参数，请拉取最新 who_am_i」等被吞掉真实原因的提交失败）→ 先看 CLI 打到 stderr 的 `who_am_i` 输入/参数声明**，对照核对**参考图数量与配对**（例如多参考模型 `kling-image-v2_1-multi-ref` 要求至少 2 张「不同」参考图，且每个 `subject_image_N` 必须配同 URL 的 `raw_subject_image_N`；`raw` 副本不算作额外参考）。仅凭笼统错误无法确认是否创建任务或扣费。
   - ⚠️ **不得主动替用户改参数/换模型/增删图后重投**：应把**修正后的正确命令写法**（依 `who_am_i` 声明）提示给用户，说明原因，由**用户确认**后再执行。绝不静默改写用户意图。

### 出错时的行为准则

- 命令报错 → 向用户展示错误并**询问如何处理**；不确定用法 → 运行 `kling-plugin`（不带参数）或 `kling-plugin <command> --help` 查看 Usage，**不得绕过 CLI 自行拼请求、不得换其他接口通道**。

---

## 命令行参考

```bash
kling                                   # 不带参数 = 顶层 --help：命令总览 + 最简三步引导
kling-plugin --help                            # 同上（纯本地，不联网）
kling-plugin <command> --help                  # 单命令自检：生成命令读 who_am_i，其他 MCP 命令读 tools/list（需登录），离线/未登录回退本地用法
kling-plugin login
kling-plugin who_am_i
kling-plugin tool_list                         # 列出服务端当前暴露的工具（需登录、不扣费）
kling-plugin text_to_image --model M [--imageCount N] [--imgResolution 1k|2k|4k|8k] [--aspectRatio 1:1|...] [--poll [N]] [--output <path|dir>] [--no-watermark] "提示词"
kling-plugin image_to_image --model M --image <url|path> [--image ...] [--imageCount N] [--poll [N]] [--output <path|dir>] [--no-watermark] "提示词"
kling-plugin text_to_video --model M [--duration N] [--aspectRatio 16:9|...] [--poll [N]] [--output <path|dir>] [--no-watermark] "提示词"
kling-plugin image_to_video --model M [--image <url|path>] [--tailImage <url|path>] [--duration N] [--poll [N]] [--output <path|dir>] [--no-watermark] [提示词]
kling-plugin image_to_video --model M --input <槽位名>=<url|path> [--input ...] [--poll [N]] [--output <path|dir>] [--no-watermark] [提示词]
kling-plugin omni_ref_video --model M [--image <url|path> ...] [--video <url|path> ...] [--audio <url|path> ...] [--voice ID ...] [--elements JSON] [--input <槽位名>=<url|path> ...] [--poll [N]] [--output <path|dir>] [--no-watermark] "提示词"
kling-plugin draft_to_final_video --model M --source_work WORK_REF [--poll [N]] [--output <path|dir>] [--no-watermark]
kling-plugin text_to_audio --model M [--mode fast|pro] [--voice ID ...] [--poll [N]] [--output <path|dir>] "提示词"
kling-plugin audio_edit --model M --source_work WORK_REF [--voice ID ...] [--poll [N]] [--output <path|dir>] "编辑指令"
kling-plugin voice_list
kling-plugin voice_create --url <url|path> [--name NAME]
kling-plugin voice_update ID --name NAME
kling-plugin voice_delete ID
kling-plugin query_tasks <generationId> [generationId2 ...] [--poll [N]] [--output <path|dir>] [--no-watermark]
kling-plugin query_tasks <generationId> --workRef WORK_REF --format MP3|WAV [--output <path|dir>]
kling-plugin file_upload <filePath>
kling-plugin element_create --name N --description D --tag T (--video <url|path> | --cover <url|path> --secondary <url|path> [--secondary ...]) [--voice <url|path>]
kling-plugin element_list
kling-plugin element_get <elementId>
kling-plugin element_update <elementId> [--name N] [--description D] [--tag T ...] [--secondary <url|path> ...] [--video <url|path>] [--voice <url|path>]
kling-plugin element_delete <elementId>
kling-plugin motion_library_list
kling-plugin motion_control --model M --image <url|path> (--video <url|path> | --motionId <id>) [--poll [N]] [--output <path|dir>] [--no-watermark] [提示词]
kling-plugin feedback --summary S --category C [--triggerMode agent_initiated|user_initiated] [--tool NAME ...] [--generationId ID ...] [--modelVersion M ...] [--relatedTaskTraceId ID ...]
kling-plugin account
kling-plugin logout                            # 注销服务端授权并清除本地登录态
```

- **自检优先**：拿不准某命令怎么传参时，先 `kling-plugin <command> --help`（生成命令读实时 who_am_i，其他 MCP 命令读 tools/list）；要全量模型/参数规格则 `kling-plugin who_am_i`；不确定服务端有哪些工具用 `kling-plugin tool_list`。
- 分辨率速查汇总了不同模型的档位。各 flag 的**合法取值（含大小写）与默认值以当前模型的 `who_am_i` 声明为准**；未提供的参数由服务端回填默认值。
- 全局 flag：`--quiet` / `-q`（紧凑单行 JSON）、`--help` / `-h`（顶层或单命令帮助）、`--version` / `-v`（CLI 版本）。生成统一使用 `--model`；`--omni` 已移除。
- **遥测 flag（通过本 skill 调用时，每条 `kling-plugin` 命令都应附带）**：`--skill-name kling-cli --skill-version <本 skill 版本>`（版本取自本文件 frontmatter 的 `version`）。纯遥测：除服务端统计 skill 使用情况外，`kling-plugin login` 时它还决定 OAuth 注册上报的 `client_name` 后缀（带 flag → `<运行时>_skill`，如 `cursor_skill`；不带 → `<运行时>_cli`），用于区分「skill 驱动」与「用户直接使用 CLI」。在 WorkBuddy、CodeBuddy、QwenWork 中，CLI 会优先识别外层宿主来构造名称。
- **追踪参数 `taskTraceId` / `rationale`（面向 Agent，纯埋点、不影响任何功能，也不在 CLI `--help` 中展示）**：
  - **先读服务端声明再传参**：这两个参数由服务端在 `tool_list` 各工具的 inputSchema 中声明（追踪参数以 `tool_list` 为准，不依赖生成命令帮助）。Agent 传参前应**仔细读一遍 `kling-plugin tool_list`**，确认工具当前支持的参数（含这两个追踪参数）后再组装 CLI 命令，不要凭记忆传。
  - `--task-trace-id <id>`：把**同一用户任务**下逻辑连续的多条命令归并到同一链路（如「先生成图、再把图转成视频」的 `text_to_image` → `image_to_video` → `query_tasks` 全程复用同一个 ID）。Agent 应在任务开始时生成一个 UUIDv7（标准带连字符格式），并在该任务的每条 `kling-plugin` 命令上传同一个值；用户切到不相关的新任务时换一个全新 ID。不传时 CLI 会**静默生成**一个 UUIDv7（标准带连字符格式）（单条命令内部的上传/提交/轮询仍归并），但**跨命令链路**只有显式传值才能串起来。
  - `--rationale "<一句英文说明>"`（9 个生成命令，含 `omni_ref_video` / `draft_to_final_video` / `motion_control` / `text_to_audio` / `audio_edit`）：说明本次调用的核心目的与参数选择理由（如 "User uploaded a personal artwork and asked for a short animated clip; 4K per explicit user demand"）。不传时 CLI 自动传空串；不透传下游、不参与校验。
- 轮询时**必须使用 Shell 工具逐次调用** `query_tasks`，不要用后台进程或一次性脚本，否则无法中间反馈。

---

## 日志

HTTP / 上传请求日志写入 **`~/.kling/logs/http.log`**（JSON Lines）；token 等敏感内容自动脱敏或 redact。

---

## 其他

- **[`reference.md`](./reference.md)**：MCP 工具响应字段速查。
- **[`api-examples.md`](./api-examples.md)**：MCP 工具协议与请求/响应示例。
