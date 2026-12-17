# Security

## Reporting a problem

Please report security problems privately, not in a public issue: use **[Report a vulnerability](https://github.com/Adineh55/RunRook/security/advisories/new)** on the RunRook repository. If you can't use GitHub, email [security@runrook.app](mailto:security@runrook.app). Include the RunRook version (shown in **Settings › About**), what you did, and what happened. Please don't include real keys, passwords or private conversations. You'll get a reply within a week, and a fix or a plan within 30 days. Once a fixed release is out, you're welcome to publish your findings, and you'll be credited unless you'd rather not be.

Supported: the latest release. Updates install automatically, so fixes reach everyone through the normal update.

## What's in scope

- The RunRook app and its service on the Mac, including viewer links and the read-only access you can give your agents.
- The helper RunRook installs on your other computers and servers, and the setup commands it shows.
- [runrook.app](https://runrook.app) and RunRook's own services under it, such as the licence service (`licence.runrook.app`) and the naming service for network links (`names.runrook.app`).
- The update feed, the release files and the Homebrew cask.

Test only with your own Mac, your own data and your own licence. Problems in the agents and apps RunRook reads (such as Claude Code, Codex, OpenCode, Antigravity, Cursor, Ollama or LM Studio), or in services we use such as Paddle, belong with their makers.

## How RunRook protects your data

- **Your sessions stay on your Mac.** There's no account, no analytics and no crash reporting. Every request the app makes is listed under [What leaves your Mac](https://github.com/Adineh55/RunRook#what-leaves-your-mac).
- **Nothing is read until you connect a source.**
- **Kept history is encrypted** with a key in your Mac's Keychain. It never includes the agent's thinking, and values that look like keys, passwords or card numbers are removed before saving. No filter catches everything, so treat your history as private. You can turn it off or delete it in Settings.
- **Viewers never receive message text.** They see only the computers and fields you share, and stop receiving updates when you revoke them.
- **Agents you connect can only read,** and only the projects you allow. What an agent reads goes to that agent's model provider.
- **An approval shows what it approves.** When RunRook asks you to allow a command, characters that don't print are shown as their code, and a command too long to show in full isn't put up for approval.
- **Your other computers connect over encrypted links** to your Mac, after you compare a code, or over your own SSH setup, after you compare the server's fingerprint.

## How releases are protected

- Every release is signed with Developer ID (Horizon Path SPC, team B96DZZW55C) and notarized by Apple.
- Updates are signed with a separate key that isn't stored on GitHub. The app refuses an update that this key didn't sign, even one served from our releases.
- Each release's `MANIFEST.txt` lists the SHA-256 of every file. Published releases can't be changed.
- If you install with Homebrew (`brew install --cask adineh55/tap/runrook`), the cask in [`Adineh55/homebrew-tap`](https://github.com/Adineh55/homebrew-tap) pins each release's SHA-256, so Homebrew refuses a download that isn't the published file, and refuses an app that isn't signed by the team above. Report a problem with the cask the same way.
