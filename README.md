# DotCloak — Secure .env File Editor for VS Code

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/wagekusuma.dotcloak?label=Marketplace&logo=visualstudiocode&color=007ACC)](https://marketplace.visualstudio.com/items?itemName=wagekusuma.dotcloak)
[![Open VSX](https://img.shields.io/open-vsx/v/wagekusuma/dotcloak?label=Open%20VSX&logo=eclipseide&color=6C63FF)](https://open-vsx.org/extension/wagekusuma/dotcloak)
[![License: Proprietary](https://img.shields.io/badge/license-proprietary-red)](LICENSE)

A free VS Code extension for viewing and editing `.env` files with privacy and security as the default. It automatically masks secrets — API keys, database URLs, tokens, and passwords — so credentials stay hidden during screenshares, livestreams, and screen recordings. Lightweight: only **40 KB** packaged, with zero network calls and no telemetry.

![DotCloak Preview](images/screenshot.png)

## Why this exists

`.env` files contain secrets — API keys, database URLs, tokens. Standard text editors leave them fully visible. DotCloak masks values by default so you can work without exposing credentials on screen, during screenshares, or in recordings.

## Features

- **Opens `.env` files** in a custom editor with a table layout
- **Masks all values** (`***`) by default when locked
- **One-click unlock** to reveal values when you need them
- **Inline editing** — add, edit, rename, delete keys
- **Search & sort** keys client-side (nothing leaves your machine)
- **Section headers** from `# Comment` lines displayed as visual groups
- **Auto-lock on exit** — switching to plain text mode unlocks first so no stray masking leaks into your editor

## Security guarantees

| Concern                                | How DotCloak handles it                                                                                                                      |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Data sent to servers**               | Never. All processing is local. No telemetry, no analytics, no network calls. The only external link is an optional Ko-fi button (donation). |
| **Secrets in screenshots/recordings**  | Masked by default (`***`). Values only visible when explicitly unlocked.                                                                     |
| **Credentials in editor chrome**       | No sidebar, no tree view, no emoji — just a clean table.                                                                                     |
| **Accidental exposure during editing** | Lock mode prevents value visibility. Unlock is per-session and resets when switching files.                                                  |
| **Vendor lock-in**                     | DotCloak is proprietary (All Rights Reserved). Your `.env` files stay standard — no custom format or metadata injected.                      |

## Installation

- **VS Code Marketplace**: search for **DotCloak** in the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`)
- **Open VSX** (VSCodium, Gitpod, etc.): search **DotCloak** in the Extensions view
- **VSIX**: download the `.vsix` from [Releases](https://github.com/WageSapta/DotCloak/releases) and run `code --install-extension dotcloak-*.vsix`

## Quick start

1. Open any `.env` file
2. If using the default text editor, click the **DotCloak: Open in DotCloak Mode** CodeLens above the editor
3. Or right-click the file → **Open with** → **DotCloak Custom Editor**
4. Use the toolbar to lock/unlock, add keys, or exit back to plain text

### Commands

| Command                 | Description                              |
| ----------------------- | ---------------------------------------- |
| `DotCloak: Toggle Lock` | Switch between masked and visible values |
| `DotCloak: Add Key`     | Add a new environment variable           |
| `DotCloak: Edit Key`    | Modify an existing key or its value      |
| `DotCloak: Delete Key`  | Remove an environment variable           |
| `DotCloak: Search`      | Filter the key table                     |
| `DotCloak: Toggle Mode` | Switch between DotCloak and plain text   |
| `DotCloak: Refresh`     | Reload the `.env` file from disk         |

## Links

- [VS Code Marketplace listing](https://marketplace.visualstudio.com/items?itemName=wagekusuma.dotcloak)
- [Open VSX listing](https://open-vsx.org/extension/wagekusuma/dotcloak)
- [Landing page](https://dotcloak.wagekusuma.my.id)
- [Report a bug or request a feature](https://github.com/WageSapta/DotCloak/issues)

## Transparency

- **No background processes** — the extension only activates when you open an `.env` file
- **No file modification** beyond what you explicitly edit through the UI
