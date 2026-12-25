# Hibira agent plugin

Hibira for AI coding agents: the [Hibira MCP server](https://hibira.io/mcp-server) plus skills that teach your agent to wire Hibira realtime channels, push notifications, AI streaming, human approvals, in-app chat (Chat API) and virtual waiting rooms into your app; the Hibira Live Chat MCP server and skills for the chat widget, its knowledge base and single sign-on; and the Gaya MCP server for a second opinion from a group of AI personas.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=hibira&config=eyJ1cmwiOiJodHRwczovL2hpYmlyYS5pby9tY3AifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Hibira_MCP-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=hibira&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fhibira.io%2Fmcp%22%7D)

## Install

| Client | Skills | MCP | How |
|---|---|---|---|
| Claude Code | ✅ | ✅ | [Marketplace](#claude-code) |
| Codex CLI | ✅ | ✅ | [Marketplace](#codex-cli) |
| GitHub Copilot CLI | ✅ | ✅ | [Marketplace](#github-copilot-cli) |
| Gemini CLI | ✅ | ✅ | [Extension](#gemini-cli) |
| Antigravity (CLI, IDE, app) | ✅ | ✅ | [Plugin](#antigravity) |
| Cursor | ✅ | ✅ | [Plugin or one click](#cursor) |
| VS Code (Copilot Chat) | ✅ | ✅ | [Plugin or one click](#vs-code) |
| OpenCode | ✅ | ✅ | [Config](#opencode) |
| Zed | ✅ | ✅ | [Settings](#zed) |
| Windsurf, Cline, Kilo, Amp, Continue, … | ✅ | ✅ | [`npx skills` + MCP URL](#other-agents) |
| ChatGPT | ✅ | ✅ | [Plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6af301f5f7c08191b8b2f2581e9bb44d) |
| Claude.ai | — | ✅ | [Custom connector](https://hibira.io/mcp-connectors) |
| Gemini app, Gemini Enterprise | — | ✅ | [Custom app or MCP data store](https://hibira.io/mcp-connectors#gemini) |

The MCP server signs in with OAuth. There is no API key to paste: the first Hibira tool call (or the client's MCP login command) opens a Hibira consent page, where you choose read only or read and write, and which apps the agent may use.

### Claude Code

```sh
claude plugin marketplace add hibira-io/agent-plugin
claude plugin install hibira@hibira
```

Then run `/mcp`, pick `hibira` and sign in.

### Codex CLI

```sh
codex plugin marketplace add hibira-io/agent-plugin
codex plugin add hibira@hibira
codex mcp login hibira
```

Or run `codex`, type `/plugins` and install **Hibira** from there.

### GitHub Copilot CLI

```sh
copilot plugin marketplace add hibira-io/agent-plugin
copilot plugin install hibira@hibira
```

### Gemini CLI

```sh
gemini extensions install https://github.com/hibira-io/agent-plugin
```

Then run `gemini`, type `/mcp auth hibira` and approve on the Hibira page that opens. The extension adds the three MCP servers, the skills and `GEMINI.md`, which tells Gemini when to use which Hibira tool and how to keep app secrets out of code. It is also listed in the [Gemini CLI extensions gallery](https://geminicli.com/extensions/).

MCP only, without the extension:

```sh
gemini mcp add --transport http --scope user hibira https://hibira.io/mcp
```

### Antigravity

Antigravity CLI, the Antigravity IDE and the Antigravity app install the same plugin:

```sh
agy plugin install https://github.com/hibira-io/agent-plugin/tree/antigravity
```

Then type `/mcp`, pick `hibira` (marked **Auth Needed**), choose **Authenticate** and approve on the Hibira page. The `antigravity` branch is built from `main` by `.github/workflows/antigravity.yml`: the plugin alone, with `plugin.json`, `mcp_config.json`, `rules/hibira.md` and the skills. If you already installed the Gemini CLI extension, `agy plugin import gemini` converts it.

MCP only: `agy mcp add hibira https://hibira.io/mcp`, or add `{ "mcpServers": { "hibira": { "serverUrl": "https://hibira.io/mcp" } } }` to `~/.gemini/config/mcp_config.json`.

### Cursor

Whole plugin (skills and MCP):

```sh
git clone https://github.com/hibira-io/agent-plugin.git ~/.cursor/plugins/local/hibira
```

and restart Cursor. MCP only: click **Add to Cursor** above, or add to `.cursor/mcp.json`:

```json
{ "mcpServers": { "hibira": { "url": "https://hibira.io/mcp" } } }
```

### VS Code

Whole plugin: clone this repository, open the Chat view, go to **Plugins** and add the folder. MCP only: click **Install in VS Code** above, or add to `.vscode/mcp.json`:

```json
{ "servers": { "hibira": { "type": "http", "url": "https://hibira.io/mcp" } } }
```

### OpenCode

```sh
npx skills add hibira-io/agent-plugin -a opencode
```

and in `opencode.json`:

```json
{ "mcp": { "hibira": { "type": "remote", "url": "https://hibira.io/mcp" } } }
```

Then `opencode mcp auth hibira`.

### Zed

Zed connects to remote MCP servers itself and signs in with OAuth. Open **Settings → AI → MCP Servers → Add Server**, or add this to `settings.json`:

```json
{
  "context_servers": {
    "hibira": { "url": "https://hibira.io/mcp" }
  }
}
```

Then press **Authenticate** next to `hibira` in the Agent Panel settings. To use a personal access token instead of OAuth, add `"headers": { "Authorization": "Bearer hkb_pat_..." }`. Add the skills with `npx skills add hibira-io/agent-plugin`.

### Other agents

Any agent that reads `SKILL.md` folders can take the skills with [`skills`](https://github.com/vercel-labs/skills), and any MCP client can use the server URL:

```sh
npx skills add hibira-io/agent-plugin          # add -a <agent> for one client, -g for global
npx add-mcp https://hibira.io/mcp
```

Clients that read the [Agent Plugins](https://agent-plugins.org) manifest (`plugin.json`, `mcp.json`) can load a clone of this repository directly.

## What you get

**MCP servers**

- `hibira` (`https://hibira.io/mcp`): list and create apps, read usage, get the setup guide for your SDK with your app's values filled in, send a test event and watch the debug console, see who is on which channel, configure and test webhooks, rotate a secret or delete an app (each only after you confirm the app's name), publish events, send push notifications, ask a person for approval, and run waiting rooms (create, open, pause, close, admit).
- `hibira-live-chat` (`https://api.hibira.io/live-chat/mcp`): for [Hibira Live Chat](https://hibira.io/live-chat) owners and admins. Read the workspace's single sign-on setup, get the signing code for your stack with your workspace filled in, check the tokens your code signs (without signing anyone in), list agents and turn on "only single sign-on". It never sees your SSO secret.
- `gaya` (`https://gaya.hibira.io/mcp`): ask a [Gaya](https://gaya.hibira.io) group of AI personas a question and get their verdict back, then follow up in the room. Rooms use your own Gaya account's AI replies.

Each server signs in separately, the first time you use it.

**Skills**

| Skill | Use it for |
|---|---|
| `get-started` | First run: sign in, pick or create an app, send a first test event |
| `hibira-mcp-usage` | When and how to call the MCP tools safely |
| `realtime-integration` | Channels in web, mobile and backend projects (pusher-js, Laravel, Flutter, server SDKs) |
| `migrate-from-pusher` | Moving a Pusher Channels or Beams project to Hibira |
| `push-notifications` | Hibira Push for iOS, Android and browsers |
| `ai-streaming` | Resumable Vercel AI SDK chat with `@hibira-io/ai-sdk` |
| `agent-approvals` | Human-in-the-loop approvals for agents and workflows |
| `approval-before-risky-actions` | A second person's approval before the agent itself deletes files, force-pushes, deploys, runs `terraform apply`, publishes or writes to a database; what to do when the approval hook blocks a command |
| `chat-api` | In-app chat with stored history, unread counts and read receipts (Chat API, beta) |
| `chat-own-database` | Chat whose messages stay in your own database (Laravel, Livewire, Filament, Django, Rails, Express, Fastify, NestJS); Hibira carries only hints |
| `waiting-room` | A virtual waiting room (queue) in front of a ticket drop or flash sale, in any framework |
| `livechat-sso` | Staff open the Hibira Live Chat inbox from your own admin panel (single sign-on) |
| `livechat-widget` | The Hibira Live Chat widget on your site, in any framework, opened from your own buttons |
| `livechat-knowledge` | A Live Chat knowledge base file written from your FAQ and help pages, imported in one click |
| `livechat-api` | Live Chat's REST API and signed webhooks: CRM sync, bots, and settings as code |
| `gaya-ask-group` | A second opinion from a Gaya group of AI personas, with the verdict and room link |
| `gaya-review` | A Gaya panel's reaction to your copy, naming, pricing or plan, turned into edits |

Try: *"Add live order updates to this app with Hibira"*, *"Move this project from Pusher to Hibira"* *"Put a waiting room in front of our ticket drop page"* *"Connect our admin panel to Hibira Live Chat single sign-on"*, *"Add Hibira Live Chat to this site and fill its knowledge base from our FAQ"* or *"Ask Gaya which of these two headlines works better"*.

**For store and event teams**

A second plugin in this marketplace, `hibira-merchant-ops` ([`plugins/merchant-ops`](plugins/merchant-ops)), is for the people who run the sale rather than build the site: a sale-day runbook (waiting room setup, the live panel, rate changes, notices, sold out, the Live Chat queue) and a daily Live Chat support digest as a sheet. Install it with `claude plugin install hibira-merchant-ops@hibira`.

**Approval before risky commands**

`hibira-approval-hooks` ([`plugins/approval-hooks`](plugins/approval-hooks)) adds a hook to Claude Code, Codex and Cursor: `rm -rf`, `git push --force`, deploys, `terraform apply`, package publishing and database writes wait until someone in your [Hibira Approvals](https://hibira.io/approvals) workspace approves them on their phone; everything else runs as usual. Connect once with `npx -y @hibira-io/mcp-approval-gate login --label "coding agent"`, then `claude plugin install hibira-approval-hooks@hibira`.

**Images, video and game art**

`hibira-illusion` ([`plugins/illusion`](plugins/illusion)) connects your assistant to [Hibira Illusion](https://illusion.hibira.io): ask in plain words for campaign scenes with your real product kept pixel-exact, game art that drops into Tiled, Godot or Unity (8-direction characters, effects, UI kits, item sets, autotiles, whole level maps), clips and vertical Shorts, and the finished files land in your project. `claude plugin install hibira-illusion@hibira`, then sign in on the page that opens the first time (no token to copy).

No plugin? Paste the short rules snippet from [hibira.io/mcp-server](https://hibira.io/mcp-server#rules) into `CLAUDE.md`, `AGENTS.md` or a Cursor rule.

## Repository layout

| Path | For |
|---|---|
| `skills/` | The skills, shared by every client |
| `plugins/merchant-ops/` | The `hibira-merchant-ops` plugin (its own manifest, MCP servers, skills and commands; versioned separately) |
| `plugins/illusion/` | The `hibira-illusion` plugin: the Illusion MCP server (OAuth sign-in), skills for the studio, game art and ad creatives, and the `/game-art` and `/ad-set` commands; versioned separately |
| `plugins/approval-hooks/` | The `hibira-approval-hooks` plugin: hook configs only (`hooks/hooks.json` for Claude Code and Codex, `hooks/cursor.json` for Cursor) that run `npx @hibira-io/mcp-approval-gate hook`; versioned separately |
| `.mcp.json` | MCP server (Claude Code, Codex, Cursor, Copilot, VS Code) |
| `.claude-plugin/` | Claude Code plugin and marketplace (also read by Copilot CLI and VS Code) |
| `.codex-plugin/`, `.agents/plugins/` | Codex plugin and marketplace |
| `.cursor-plugin/` | Cursor plugin |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension and its context file |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Antigravity plugin (the `antigravity` branch is built from these, `GEMINI.md` and `skills/`) |
| `plugin.json`, `mcp.json` | Agent Plugins manifest |
| `openai/submission.json` | ChatGPT plugin directory review data (test cases, release notes, translations) |
| `openai/approvals/` | The separate Hibira Approvals plugin for the ChatGPT plugin directory: manifest, review data, icons and skills; versioned separately |
| `lobehub/lhm.plugin.json` | [LobeHub MCP marketplace](https://lobehub.com/mcp) listing (`npx -y @lobehub/market-cli plugin publish https://github.com/hibira-io/agent-plugin --dir lobehub`) |

The `check` workflow (`.github/workflows/check.yml`) checks on every push that each manifest carries the same version and MCP URLs (the merchant ops, approval hooks and Illusion plugins are checked against their own versions; Illusion's customer text is also checked for words that would reveal how it is built), and validates every plugin. The repo ships no script files, because the Claude plugin directory refuses them from publishers that are not Verified.

For the ChatGPT plugin directory, the same workflow builds `hibira-chatgpt.zip` and attaches it to the run as an artifact (run it by hand from the Actions tab to set a demo video URL): the Codex manifest plus `openai/submission.json`, the `hibira` MCP server only (the directory takes one server per plugin) and every skill except the Live Chat widget, SSO and knowledge base, Gaya and coding-agent approval hook ones. It also builds `hibira-approvals-chatgpt.zip` from `openai/approvals/`, with the Approvals MCP server (`https://api.hibira.io/approvals/mcp`) and its own skills. Upload them at platform.openai.com/plugins. The published listing is [Hibira in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af301f5f7c08191b8b2f2581e9bb44d).

## License

MIT

---

### 中文摘要

Hibira 的 AI 編程助手外掛：接上 Hibira MCP 伺服器（OAuth 登入，不需 API key），並附 17 個技能，讓助手能在你的專案裡接上即時頻道、推播、AI 串流、人工審核、聊天（Chat API，或用 `chat-own-database` 技能把訊息留在你自己的資料庫）與排隊等候室（建立、開放、暫停、售罄、放行，並在任何框架裡驗證 pass），也能協助從 Pusher 遷移。另含 Hibira 即時客服的 MCP 伺服器（`https://api.hibira.io/live-chat/mcp`），可幫你把自家後台接上即時客服的單一登入，讓客服從後台直接打開收件匣；它看不到你的 SSO 密鑰。新技能可把即時客服小工具裝到任何網站，並把你的 FAQ 和說明頁整理成知識庫 JSON 檔一鍵匯入；`livechat-api` 技能教助手用即時客服的 REST API 與帶簽章的 Webhook 串接 CRM、機器人，並用程式碼管理設定。也含 Gaya 的 MCP 伺服器（`https://gaya.hibira.io/mcp`），可請一群 AI 角色討論問題或評估文案、命名與定價，帶回結論和房間連結。另有 `hibira-approval-hooks` 外掛：讓 Claude Code、Codex、Cursor 執行 `rm -rf`、`git push --force`、部署、`terraform apply`、發佈套件、資料庫寫入等不可逆指令前，先送到 Hibira Approvals 工作區等另一個人在手機上核准；新技能 `approval-before-risky-actions` 教助手何時該先請人核准、被擋下時該怎麼做。另有 `hibira-illusion` 外掛：接上 Hibira Illusion，用一句話做出商品情境圖（商品像素不變）、可直接放進 Tiled／Godot／Unity 的遊戲美術、短片與直式短影音，成品直接存進你的專案；第一次使用時在開啟的頁面登入並允許即可，不用權杖。沒有外掛的話，可到 hibira.io/mcp-server 複製一段規則貼進 CLAUDE.md、AGENTS.md 或 Cursor 規則。支援 Claude Code、Codex、Copilot CLI、Gemini CLI（擴充功能已附 `GEMINI.md`，並列在 Gemini CLI 擴充功能目錄）、Antigravity（CLI、IDE、App；`agy plugin install https://github.com/hibira-io/agent-plugin/tree/antigravity`，`antigravity` 分支由 CI 從 main 產生）、Cursor、VS Code、OpenCode、Zed（在 `context_servers` 填 MCP 網址即可，Zed 會用 OAuth 登入），其他工具可用 `npx skills add hibira-io/agent-plugin` 加上 MCP 網址 `https://hibira.io/mcp`。Hibira 已上架 ChatGPT 外掛目錄（https://chatgpt.com/plugins/plugin_asdk_app_6af301f5f7c08191b8b2f2581e9bb44d）；上傳用 ZIP 由 GitHub Actions 的 check 工作流程產生（只含 `hibira` 一個 MCP 伺服器）；Hibira Approvals 是另一個獨立外掛，原始檔在 `openai/approvals/`，ZIP 為 `hibira-approvals-chatgpt.zip`。`lobehub/lhm.plugin.json` 是 LobeHub MCP 市集的上架資料。
