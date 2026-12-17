<p align="center">
  <img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/logo-mark.svg" width="88" alt="RunRook logo">
</p>

<h1 align="center">RunRook</h1>

<p align="center">
  See every AI agent running on your computers in one native Mac app.<br>
  Know what each agent is doing, what it did, and when it needs you.
</p>

<p align="center">
  <a href="https://github.com/Adineh55/RunRook/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-release-dark.svg"><img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-release-light.svg" height="20" alt="Latest release"></picture></a>
  <a href="#install"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-macos-dark.svg"><img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-macos-light.svg" height="20" alt="macOS 14 or later on Apple silicon"></picture></a>
  <a href="#verifying-a-download"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-notarized-dark.svg"><img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-notarized-light.svg" height="20" alt="Signed and notarized by Apple"></picture></a>
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-free-dark.svg"><img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-free-light.svg" height="20" alt="Free to use, under RunRook's licence"></picture></a>
  <br>
  <a href="#cross-platform-context-retrieval"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-mcp-dark.svg"><img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-mcp-light.svg" height="20" alt="MCP server built in"></picture></a>
  <a href="#privacy"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-privacy-dark.svg"><img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-privacy-light.svg" height="20" alt="Local-first: your sessions stay on your Mac"></picture></a>
  <a href="#install-with-homebrew"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-homebrew-dark.svg"><img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/badge-homebrew-light.svg" height="20" alt="Install with Homebrew"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/Adineh55/RunRook/releases/latest"><b>Download</b></a> ·
  <a href="https://runrook.app">Website</a> ·
  <a href="https://runrook.app/docs/">Docs</a> ·
  <a href="https://runrook.app/benchmarks/context-retrieval/">Benchmark</a> ·
  <a href="#install-with-homebrew">Homebrew</a> ·
  <a href="mailto:support@runrook.app">Support</a>
</p>

---

**[Download the latest RunRook](https://github.com/Adineh55/RunRook/releases/latest)** (more at **[runrook.app](https://runrook.app)**) — open the DMG and drag RunRook to Applications. macOS 14 or later on Apple silicon. Free to use; Pro removes the limits. Updates install automatically. Prefer the terminal? See [Install with Homebrew](#install-with-homebrew).

This repository holds RunRook's releases only. The app's source is private.

## What RunRook does

Your agents run in terminals, in desktop apps and on servers, and each one stops now and then to wait for you. RunRook is one native Mac app for all of them, and it does two things:

- **[AI agent monitoring](#ai-agent-monitoring):** know what every agent is doing, and when one needs you.
- **[Cross-platform context retrieval](#cross-platform-context-retrieval):** pick up where any session left off, whichever agent ran it.

## AI agent monitoring

**Stop checking terminals. Get told when an agent needs you.**

You start a migration on a server, a refactor on the Mac mini and a test run on the Windows PC, then go and do something else. A while later one of them has stopped to ask whether it may run a command, and it will wait until you notice.

RunRook notices for you. It reads each session's transcript, on your Mac or through a small helper on your other computers, and works out whether the agent is working, waiting for you, finished or failed. When one waits, you get a notification and the menu bar shows it. Click it to open the session: what it asked, what it ran and what failed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/diagram-monitoring-dark.svg">
  <img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/diagram-monitoring-light.svg" width="100%" alt="A Mac mini, a Windows desktop, a cloud server and a Linux workstation each run an AI agent. When one waits for you, RunRook on your Mac sends a notification and shows which computer it is on.">
</picture>
<p align="center"><sub>Example computers and sessions.</sub></p>

- **Every session in one list:** Claude Code and Codex (live, started before RunRook opened, and the last 30 days), agents built on the Claude Agent SDK, local models in Ollama and LM Studio, and Cursor, OpenCode and Antigravity (preview). Open one for its story: your messages, the agent's replies, the commands it ran and what failed.
- **"Needs you" alerts** in Notification Center and the menu bar when an agent waits for you.
- **Answer and follow up:** pick an answer to an agent's question, send a follow-up, or continue a closed Claude Code or Codex session inside RunRook, with Allow and Deny for its permission prompts. Only you can reply.
- **Your other computers:** add a Mac, Linux or Windows computer with one setup command and a matching code. Add a Linux server over SSH with the setup you already use: RunRook shows its fingerprint to compare, keeps its helper up to date and finds agents in containers under your account. <!-- feature: server-history -->
- **Viewers:** invite someone to see status from their own device. Viewers never see message text. With Pro, viewers on your network open your invite links without a browser warning. <!-- feature: trusted-links -->

[More in the docs](https://runrook.app/docs/features/)

## Cross-platform context retrieval

**Pick up where any session left off, even one from a different agent.**

Last week you and Claude Code settled why billing keeps the old invoice IDs. Today you're in Codex, and the reason is buried in a transcript that Claude Code deletes after 30 days, if compaction hasn't squeezed it out first.

RunRook keeps its own encrypted copy, on your Mac, of your Claude Code, Codex, OpenCode (preview) and Antigravity (preview) sessions: your prompts, the replies, commands, plans and errors. It never keeps the agent's thinking, and it removes anything that looks like a key or password. Search it yourself, hand it to another chat, or let an agent ask.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/diagram-context-dark.svg">
  <img src="https://raw.githubusercontent.com/Adineh55/RunRook/main/assets/diagram-context-light.svg" width="100%" alt="Sessions from Claude Code, Codex, OpenCode and Antigravity go into RunRook, which keeps its own encrypted copy on your Mac. A connected agent that asks about earlier work is answered from that copy, even when another agent ran the session.">
</picture>
<p align="center"><sub>Example sessions.</sub></p>

- **Search:** press ⌘K to search everything RunRook kept.
- **Copy context:** get a summary of a session to paste into another chat or agent.
- **Agent access** (`Pro`): connect Claude Code, Codex, Antigravity CLI or another MCP app (Claude desktop chat, Cursor and LM Studio in preview), and it searches your past sessions itself, read-only, in the projects you allow. What an agent reads goes to its own model provider.
- **Server history, even while your Mac sleeps:** tick **Kept here** to copy a server's Claude Code and Codex history to your Mac, encrypted. Watch mode saves what its agents do, sealed with your Mac's key, until your Mac collects it. <!-- feature: watch -->

### Does retrieval work?

We measured agents answering questions from RunRook's history.

| What we measured | Result |
| --- | --- |
| Correct answers on test cases: 12 cases, 3 runs each, with Claude, Codex and Gemini 4 Neon<sup>1</sup> | **108 of 108** |
| Correct answers on long real sessions: 5 cases, 3 runs each, with Claude | **14 of 15** |
| Security checks: scope, redaction, plan gate, revocation | **6 of 6** |
| Search across 1,000 sessions, 95th percentile | **14 to 210 ms** |
| Tokens an agent reads from long sessions, since search inside a session was added | **19% fewer** |

<sup>1</sup> Used to run the benchmark; not a supported connection. Method, limits and the one miss: [runrook.app/benchmarks](https://runrook.app/benchmarks/context-retrieval/).

## Integrations

**Supported** means checked on real sessions. **Preview** means RunRook reads real data, but the format is undocumented or not everything has been checked end to end.

### Coding agents

| Agent | Status | Sessions | "Needs you" | Kept history |
| --- | --- | --- | --- | --- |
| Claude Code, in the terminal and the Claude app | Supported | Yes | Yes | Yes |
| Codex, in the terminal, `codex exec`, the SDK and the app | Supported | Yes | Yes, some inferred | Yes |
| Claude Agent SDK, Python and TypeScript | Supported | Yes, read-only | Yes | Yes |
| OpenCode 2.x, desktop app and CLI | Preview | Yes | Yes | Yes <!-- feature: opencode --> |
| Antigravity CLI (`agy`) | Preview | Yes | Questions only | Yes <!-- feature: antigravity --> |
| Antigravity in the Gemini app | Preview | Yes | Questions only, while the app is open | Yes <!-- feature: antigravity-app --> |
| Cursor and `cursor-agent` | Preview | Yes | Question cards only | No |
| Pi | Preview | Status only | No | No |

Any other agent, cron job or long script can report its runs and questions with `runrook event`: see the [events guide](EVENTS.md). <!-- feature: events -->

### Agents that can search your history (Pro)

| Status | Agent or app |
| --- | --- |
| Supported | Claude Code, Codex, Antigravity CLI, other MCP apps |
| Preview | Claude desktop chat, Cursor, LM Studio |

### Local models

RunRook shows what is loaded. It never loads, unloads or prompts a model.

| Program | Status | What RunRook shows |
| --- | --- | --- |
| Ollama | Supported | Loaded models and memory; `ollama run` chats as status only |
| Ollama's Mac app chats | Preview | Prompts and replies <!-- feature: ollama-app --> |
| LM Studio | Supported; chats in preview | Loaded models; chat titles, prompts and replies |
| llama.cpp, vLLM, LocalAI, Jan, GPT4All, MLX LM, Msty | Preview | Loaded models only |

### Computers

| Computer | Status |
| --- | --- |
| Mac with Apple silicon, macOS 14 or later (runs the app) | Supported |
| Linux, x86_64 or arm64, over SSH or your network | Supported |
| Windows 10 or 11, x64, over your network | Supported for Claude Code and Codex |
| Another Mac, over SSH or your network | Not tested yet |

Intel Macs and WSL aren't supported.

### Cloud (Preview)

Each is off until you turn it on, and lives on the **Cloud** page.

- Claude Code on the web: continue a session in the cloud, or bring a cloud session back. <!-- feature: claude-cloud -->
- GitHub Copilot: its coding agent tasks, and which are waiting for you. <!-- feature: copilot -->
- GitHub activity: the pull requests agents opened in repositories you choose. <!-- feature: github-activity -->

## Install

Download the DMG from the [latest release](https://github.com/Adineh55/RunRook/releases/latest), open it and drag RunRook to Applications. It needs macOS 14 or later on Apple silicon, and updates itself.

### Install with Homebrew

If you manage your Mac's apps with [Homebrew](https://brew.sh), copy this into Terminal:

```bash
brew install --cask adineh55/tap/runrook
```

That installs the same signed and notarized RunRook as the DMG, into your Applications folder. It needs macOS 14 or later on Apple silicon.

- **Type the whole name** (`adineh55/tap/runrook`), as above. Homebrew 6 and later won't use a third-party tap until you trust it, and installing by the full name trusts just this one app. If you ran `brew tap adineh55/tap` first, or Homebrew says the tap isn't trusted, run this once and then install again:

  ```bash
  brew trust --cask adineh55/tap/runrook
  ```

- **Check that it worked:** open RunRook from Applications, or run `runrook version` in Terminal.
- **Updates:** RunRook updates itself, so you don't need `brew upgrade`. If you'd rather have Homebrew do it, `brew upgrade --cask --greedy runrook` does.
- **Already installed from the DMG?** Drag RunRook to the Trash first (your data stays), then run the install command.
- **Uninstall:** `brew uninstall --cask runrook` removes the app and the `runrook` command and keeps your sessions and settings. To remove those too, use **Settings › Remove RunRook data** in the app before you uninstall.
- **Is it safe?** Homebrew checks the download against the SHA-256 published for that release, and the cask refuses an app that isn't signed by RunRook's Developer ID team (Horizon Path SPC). The cask is a single file in [Adineh55/homebrew-tap](https://github.com/Adineh55/homebrew-tap).

### The `runrook` command

Installing with Homebrew also puts a `runrook` command on your PATH (from version 0.3.1; the DMG doesn't add it):

```bash
runrook version   # which version is installed
runrook doctor    # what RunRook finds on this Mac, with private details redacted
```

- `runrook doctor` is the one to paste into an [issue](https://github.com/Adineh55/RunRook/issues) when something isn't found.
- `runrook event` reports a script, cron job or agent hook to RunRook: see the [events guide](EVENTS.md). <!-- feature: events -->
- `runrook open` starts a separate local copy of RunRook in your browser. It's a developer path; for everyday use, open the app.

## Plans

**Free** connects 2 other computers and shares with 3 viewers. **Pro** ($39 once, 12 months of updates, for one Mac) removes the limits and adds agent access. **Upgrade** in the app opens the checkout on [runrook.app](https://runrook.app), where Paddle takes the payment. Pro then turns on in RunRook by itself, with no key to copy. The licence key is also emailed: paste it in **Settings › Plan and licence** on a new Mac, after a reinstall, or if you bought on the website. The key works on one Mac at a time: before moving to another Mac, or erasing this one, choose **Remove key**.

## Privacy

**Your chats, code and sessions stay on your Mac.** We don't store them, we can't see them and we have no access to them: nothing you or your agents write is sent to us or kept in any database or cloud of ours. There's no account and no analytics. A few features you turn on yourself send something to a place you choose (an agent's own provider, a cloud environment you connect), and when a conversation passes through a RunRook service on the way (cloud saving), it's sealed with a key we don't have.

The rest of this section is the detail, so you can check that promise: what RunRook reads, what it keeps, and every request that leaves your Mac. When RunRook starts sending anything new, it's added to the table below in the same release.

- RunRook watches, and acts only when you ask: it can deliver a message, an answer or an Allow/Deny you choose to a Claude Code or Codex session, through the runtime's own documented route. It never starts, stops or changes your agents on its own.
- Nothing is read until you connect a source. RunRook reads the transcripts of the agents you connect to work out their status and show you their story. Conversation text stays on your Mac and is never sent to viewers.
- Kept session history, on by default: Claude Code deletes its transcripts after 30 days and compacts long sessions, so RunRook keeps an encrypted copy of what matters (prompts, replies, commands, plans, summaries, errors, and the start and end of what commands printed, successful ones too; never the agent's thinking) on your Mac. Values that look like keys or passwords are removed before saving. It stays for a year or up to a size you choose, to search later. The key stays in your Mac's keychain. **Settings › Kept session history** turns it off and deletes it.
- Agent access (Pro) is read-only and off until you connect an agent. What an agent reads from RunRook goes to that agent's model provider, like the rest of its chat.
- Everything RunRook keeps is in `~/Library/Application Support/RunRook`. Sessions not seen for a year are forgotten. **Settings › Remove RunRook data** deletes it and undoes anything RunRook set up.

### What leaves your Mac

| What | When | Goes to | Carries |
| --- | --- | --- | --- |
| Update check | Every few hours, unless automatic update checks are off in Settings | GitHub, which hosts RunRook's releases | Nothing about you or your agents. GitHub sees the request, like any download |
| Daily count | The first automatic update check of each day | GitHub | A download of a copy of the update feed, so Macs can be counted. No ID |
| Plan limits | While Codex or Cursor is connected. Claude Code checks when requested or when a session page shows an old reading (automatic checks at most once per 15 minutes) | OpenAI through Codex, Cursor through your Cursor sign-in, and Anthropic through Claude Code | Account usage requests. Claude Code sends the fixed prompt “Reply with the word ok.” to Haiku in an empty folder with tools and MCP disabled. This counts toward your usage |
| Antigravity plan limits | When Antigravity limits are enabled in Sources and RunRook refreshes the reading | Google through your signed-in Antigravity CLI | `agy usage --json` asks for the account’s model quotas and reset times <!-- feature: antigravity --> |
| Network port 47821 | On by default (**Settings › Access from other devices**). Open while another computer is linked, a viewer has access or an invite, a script sends events, and for 15 minutes after you open Computers, so a new computer can find this Mac. Turn it off there to keep RunRook to this Mac | Your local network | Encrypted with this Mac's own key. While computers are linked, a network announcement named only "RunRook" helps them find this Mac; this Mac's name appears only while you add a computer |
| Linked computers | While linked | This Mac only, over the encrypted connection that trusts this Mac's key | Their sessions and status, and a session's story only when you open it |
| Trusted network links (Pro) | Only with Pro, and only while you share with viewers on your network (a viewer has access or an invite is open) | RunRook's naming service (`names.runrook.app`, hosted on Cloudflare), which publishes the name in public DNS; Let's Encrypt, which issues the certificate; Cloudflare's public DNS (`cloudflare-dns.com`, over HTTPS), which this Mac asks whether its new names are published yet | A random ID for this Mac and its addresses on your local network (for example `192.168.1.20`), never its name or anything about your agents. Certificates are public, so the random ID appears in Certificate Transparency logs; the addresses don't. The certificate's key stays on this Mac. The names are removed when sharing stops <!-- feature: trusted-links --> |
| Viewers | While they have access | Their own browser | The computers and fields you share. Never message text |
| Your replies | Only when you send a message or answer from a session page | The computer that holds the session, then that agent's own provider (Anthropic or OpenAI) as when you type in it. Your own agents fetch theirs from RunRook | Your message, answer or Allow/Deny, to that session only. RunRook keeps nothing, except a message for your own agent until it fetches it (at most 24 hours) |
| Buying and activating Pro | Only when you enter your licence key, or press **Upgrade** or **Restore purchase**, in RunRook, and only on that Mac: entering the licence key from your purchase email asks RunRook's licence service (licence.runrook.app) to make it work on this Mac, and after **Upgrade** RunRook asks it, at most every few seconds for up to 15 minutes, whether the purchase for this Mac is paid | RunRook's licence service; the payment itself goes to Paddle, which sells RunRook licences, and the key email is sent through Resend | The licence key you entered, or a random install ID. Never this Mac's name, your email address or anything about your agents. **Upgrade** opens runrook.app/checkout in your browser, where Paddle takes the payment; the app itself never talks to Paddle |
| Licence check | Only while a Pro licence is active on this Mac: about once a week, when it's online | RunRook's licence service (licence.runrook.app) | The licence's ID and the random install ID; the answer says whether the licence is still this Mac's (it ends after a refund, or once the key has gone to another Mac). With no answer nothing changes, and Pro keeps working offline |
| Removing a licence key | Only when you press **Remove key** or **Remove RunRook data** on a Mac with a Pro licence | RunRook's licence service (licence.runrook.app) | The licence's ID and the random install ID, so the key can be used on another Mac. With no answer the key stays on this Mac |
| Claude cloud saving | Only for the Claude cloud environments you connect in Cloud. While one is connected, this Mac checks the drop box every 30 seconds to 2 minutes | From the cloud machine to RunRook's drop box (`drop.runrook.app`, hosted on Cloudflare), then to this Mac | Each session's conversation, sealed with this Mac's key before it leaves the cloud machine, so the drop box can't read it. It sees sizes and times, and deletes each record once this Mac collects it, or after 7 days. Connecting creates a drop box with a random name, never anything about you <!-- feature: claude-cloud-save --> |
| Project history for Claude cloud | Only after you choose a project in Cloud › Claude cloud › Project history. While this Mac is awake it publishes again when that project's history changes, at most every 30 minutes | From this Mac to RunRook's drop box (`drop.runrook.app`), then to the cloud machines of that environment | That one project's kept session history (already redacted), sealed with a key kept in the environment's `RUNROOK_CLOUD` variable. The drop box can't read it; anyone who can use that environment, and Anthropic, can. It stays until you choose another project or none, or remove the environment <!-- feature: claude-cloud-save --> |
| Codex cloud saving | Only for the Codex cloud environments you connect in Cloud › Codex cloud, and only when a task's agent runs the save step at its end (best effort). This Mac checks the drop box as for Claude cloud saving | From the cloud machine to RunRook's drop box (`drop.runrook.app`), then to this Mac | The task's Codex transcript if the cloud machine has one, otherwise the agent's own summary (a title, what was asked, what it did and decided, what's next, the names of changed files), sealed with this Mac's key before it leaves the cloud machine, so the drop box can't read it. Deleted from the drop box once this Mac collects it, or after 7 days <!-- feature: codex-cloud-save --> |
| Continue in Claude cloud, bring a session in | Only when you click it | Anthropic, through your own Claude Code | The brief you previewed, or the cloud session's ID. The conversation comes back to this Mac <!-- feature: claude-cloud --> |
| Codex cloud tasks | While Codex cloud is on in Cloud | OpenAI, through your own Codex app | The same request Codex makes to list your cloud tasks <!-- feature: codex-cloud --> |
| Copilot agent tasks | While GitHub Copilot is on in Cloud | GitHub, through your own GitHub CLI (`gh`) | The same request `gh agent-task list` makes to list your Copilot coding agent tasks <!-- feature: copilot --> |
| GitHub activity | Only for the repositories you choose in Cloud › GitHub activity, while it's on: a few repositories every 2 minutes | GitHub, through your own GitHub CLI (`gh`) | The repository names and the pull request lookups `gh pr list` makes for them. Nothing from your computer <!-- feature: github-activity --> |
| Devin sessions | While Devin is on in Cloud: every 2 minutes, and once when you connect a key | Devin (`api.devin.ai`) | Your Devin API key (kept in this Mac's Keychain) and requests for your own sessions' status <!-- feature: devin-cursor --> |
| Cursor cloud agents | While Cursor cloud agents is on in Cloud: every 2 minutes, and once when you connect a key | Cursor (`api.cursor.com`) | Your Cursor API key (kept in this Mac's Keychain) and a request for your cloud agents' status <!-- feature: devin-cursor --> |
| A message to a Devin session or Cursor agent | Only when you send one from that session's page | Devin (`api.devin.ai`) or Cursor (`api.cursor.com`) | Your message, your API key, and a request to see that it arrived (Devin: the session's messages; Cursor: the new run) <!-- feature: devin-cursor --> |
| Agents on your servers asking RunRook | Only for the servers and agents you connect in Settings › Agents | Nowhere new: the question travels over the SSH connection RunRook already uses, and is answered from that server's kept history | The question and the part of kept history that answers it, then that agent's model provider as part of its chat <!-- feature: server-agents --> |
| Server watch mode | Only for the Linux servers you turn it on for in Sources (Keep reading while this Mac is away) | Nowhere new: it stays on that server until this Mac collects it over the SSH connection it already uses | What that server's Claude Code and Codex sessions did while this Mac was away, sealed with this Mac's key on the server, so the server can't read it back. At most 256 MB there; deleted from the server once this Mac has it <!-- feature: watch --> |

Nothing else leaves your Mac. No analytics, crash reports or account.

## Verifying a download

Each release is signed with Developer ID (Horizon Path SPC, team B96DZZW55C) and notarized by Apple. Its `MANIFEST.txt` lists the SHA-256 of every file. To check a download:

```bash
shasum -a 256 ~/Downloads/RunRook-*.dmg
```

```bash
spctl -a -vv -t open --context context:primary-signature ~/Downloads/RunRook-*.dmg
```

## Help and feedback

Guides and news: [runrook.app](https://runrook.app), with the [docs](https://runrook.app/docs/) and [benchmarks](https://runrook.app/benchmarks/). Open an [issue](https://github.com/Adineh55/RunRook/issues) for bugs and ideas, or write to [hey@runrook.app](mailto:hey@runrook.app); for help, [support@runrook.app](mailto:support@runrook.app). Report a security problem privately: see [SECURITY.md](SECURITY.md). You can support development on [Ko-fi](https://ko-fi.com/adineh) or [PayPal](https://paypal.me/adineh55).

## License

© 2026 Horizon Path SPC. All rights reserved. RunRook is free to use under the terms in [LICENSE](LICENSE); Pro features follow the terms shown at purchase. It includes open-source components under their own licenses, listed inside the app. Product names and logos belong to their owners; RunRook isn't affiliated with or endorsed by them.
