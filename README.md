# DeepSeek Harness Whale Pet

English | [中文](README.zh.md)

A persistent 3D orca companion for DeepSeek Harness. It lives at the edge of the browser, reacts to your work, and can chat or dispatch real tasks through the host.

## Install

### Desktop: GitHub Release bundle

Download `deepseek-ai-dsh-client-ui-whale-pet-0.2.1-rc.3.tgz` from the [v0.2.1-rc.3 GitHub Release](https://github.com/rongzi5/dsh-whale-pet/releases/tag/v0.2.1-rc.3). In DeepSeek Harness Desktop, open **Plugins**, choose **Install bundle**, select the downloaded `.tgz`, and confirm. Restart Desktop if prompted. Desktop manages its reserved `desktop` profile; do not use the profile installer for it.

### CLI / Web profile

The repository includes prebuilt files in `lib/`. With Node.js 22 or newer on the machine running `dsh`, download or clone this repository and run:

```sh
node install-profile.mjs web
```

The installer copies the package into `$DSH_HOME/profiles/web/plugins/ui-whale-pet` and registers it in the profile. Then restart `dsh web` and hard-refresh the browser. To install another CLI/Web profile, pass its profile name instead of `web`. The helper intentionally refuses `desktop`.

## Use and interactions

| Action | Result |
| --- | --- |
| Hover | Orca looks toward the pointer and reacts with a heart. Hover or drag wakes it from sleep. |
| Click body | Cycles the name, days together, and recent session recap. |
| Click tail / dorsal fin / fin | Tail gives a heart and patrol; dorsal fin starts patrol; fin makes a bubble. |
| Right-click | Opens chat, remembered facts, rename, size, corner snap, return-to-corner, and hide controls. Enter/Space activates menu items; Escape or outside click closes the menu. |
| Drag | Shape-aware dragging; release glides toward the nearest corner when snapping is enabled. A forceful or prolonged drag causes a brief dizzy reaction. |
| `Ctrl`/`Cmd` + `Alt` + `W` | Toggles visibility, including while hidden. |

After 60 seconds of session inactivity, while the agent is idle and you are not typing, the orca sleeps: its eyes close and its body settles into a rounded, low, near-ground pose with slow breathing and gentle movement. The original floating `Zzz` sleep marks remain visible. Hover or drag wakes it immediately.

Name, position, size, hidden state, corner-snap preference, chat choices, and remembered facts persist in browser `localStorage`. Size ranges from 50% to 150%. Session reactions and progress require the DSH session integration.

## Session reactions, chat, and configuration

The pet follows the current DSH session: it swims faster while the agent works, focuses during long turns, reacts to tool errors, celebrates completed work and milestones, listens while you type, and signals when approval or an answer is needed. Clicking while the agent is busy shows a brief progress recap. These reactions are driven by session state; ordinary pet animation does not require an LLM.

Choose **Chat with the whale** from the right-click menu. The inline input accepts up to 200 characters; press Enter to send or Escape/outside-click to close. Replies appear in a speech bubble, streaming when the host supports SSE. The model and reasoning effort selectors use the DSH model service and remember your choices.

The browser calls the same-origin `/api/whale-pet` host route; the API key stays server-side. The plugin uses DSH's configured `ctx.llm` service when available. Direct upstream mode resolves its key in this order: plugin `config.apiKey`, `DSH_WHALE_API_KEY` (then `DEEPSEEK_API_KEY`), and the DSH credentials service. For direct mode only, `DSH_WHALE_API_BASE` defaults to `https://api.deepseek.com`, and `DSH_WHALE_API_MODEL` defaults to `deepseek-chat`. No additional key is needed when DSH's LLM or credentials service is already configured.

Long-term facts and a bounded recent conversation are stored locally. Use **What does the whale remember?** to inspect, remove, or add facts. Requests for work that needs real execution can be dispatched as a DSH subagent task; casual chat remains a direct reply. The progress probe is read-only and does not write to the conversation.

## Development and verification

This package builds independently of a DSH checkout. Use Node.js and npm:

```sh
npm install
npm run typecheck
npm test
npm run build
```

`npm run build` creates the host and browser artifacts in `lib/`. For a local CLI/Web install, run `node install-profile.mjs web` after building. For Desktop bundle testing, create an archive with `npm pack` and install it from the Plugins page. The package declares compatibility with DSH `>=0.2.0-rc.2 <0.3.0`.

## Model credit

The original orca model and visual reference come from [Bilibili BV17Buf69EVV](https://www.bilibili.com/video/BV17Buf69EVV/). Thanks to the original creator for sharing the demonstration and design reference. This project packages the model for DeepSeek Harness; the credit does not grant additional rights. Please follow the original creator's terms when redistributing or using the source model.
