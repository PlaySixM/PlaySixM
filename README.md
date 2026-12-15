# SixM

SixM is an independent project building tools for community-run multiplayer servers, in public
alpha. Players join servers from a Windows launcher. Communities run their own dedicated server on
Linux, Windows or a Pterodactyl panel. Developers write the game rules as server **resources** in
Lua 5.4, much like FiveM resources, and build menus and HUDs in HTML. **SixM Online** is SixM's own
freeroam server.

Website: **[sixm.win](https://sixm.win)** · Discord: [discord.gg/SJ6qagzNJ2](https://discord.gg/SJ6qagzNJ2) ·
Fluxer: [fluxer.gg/cNnlkKYl](https://fluxer.gg/cNnlkKYl) · X: [@PlaySixM](https://x.com/PlaySixM)

## Start here

| I want to | Go to |
|---|---|
| **Play** | Download the launcher from [sixm.win/download](https://sixm.win/download/) or [launcher releases](https://github.com/PlaySixM/launcher/releases), then follow the [player guide](https://github.com/PlaySixM/docs/blob/main/getting-started/players.md) |
| **Host a server** | [PlaySixM/server](https://github.com/PlaySixM/server): one-line Linux install, the Windows archive and the Pterodactyl egg. Then the [server manual](https://github.com/PlaySixM/docs/blob/main/hosting/README.md) |
| **Write resources** | [Getting started for script developers](https://github.com/PlaySixM/docs/blob/main/getting-started/script-developers.md), then start a repository from [resource-template](https://github.com/PlaySixM/resource-template) |
| **Coming from FiveM** | [What carries over and what is different](https://github.com/PlaySixM/docs/blob/main/developers/from-fivem.md) |
| **Ask a question** | [Q&A discussions](https://github.com/PlaySixM/docs/discussions/categories/q-a) or the Discord |

## Repositories

| Repository | What it is |
|---|---|
| [docs](https://github.com/PlaySixM/docs) | All documentation: playing, the server manual, the scripting manual and reference, the cookbook |
| [sdk](https://github.com/PlaySixM/sdk) | Lua annotations for VS Code, the offline test kit, the API as JSON, and the client for in-game UI pages |
| [resources](https://github.com/PlaySixM/resources) | Example and starter resources: chat, freeroam, jobs, a shop with a page, races, a roleplay base, and the server modes |
| [resource-template](https://github.com/PlaySixM/resource-template) | A template repository: a resource with tests, editor setup and CI, ready to rename |
| [server](https://github.com/PlaySixM/server) | Server downloads and installers, the Pterodactyl egg and release notes |
| [launcher](https://github.com/PlaySixM/launcher) | The Windows installer and updater source (MPL-2.0) and launcher releases |

The server, the launcher application and the game runtime are distributed as binaries.

## Good to know

- **Alpha.** Expect bugs and breaking changes between versions. Each release lists its known
  issues.
- **No game files.** SixM ships none. You need your own copy of the game.
- **Not affiliated.** SixM is an independent project. It is not affiliated with, endorsed by or
  sponsored by any game publisher or platform holder, and it is not related to other projects that
  use the name "SixM". This one lives at sixm.win. [Where SixM stands](https://sixm.win/about/).
- **Security problems:** report them privately, see the [security policy](https://github.com/PlaySixM/.github/blob/main/SECURITY.md).
