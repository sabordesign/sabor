# Sabor for your AI

Sabor saves reference images into folders on your computer. Each folder is an art direction. This plugin lets your AI read one and design to it:

> Use my "Warm editorial" direction on this landing page.

Your AI writes the direction down once in `DIRECTION.md`, which you can edit, and applies it. Your images stay on your computer and only the AI app you use sees them. Sabor has no account.

The Chrome extension and everything else about Sabor is at <https://sabordesign.app>.

## Before you start

1. Node.js 20 or newer. To check, open a terminal (Terminal on Mac, PowerShell on Windows) and type `node -v`. If you see "not found" or a number below 20, install the LTS version from <https://nodejs.org>.
2. A Sabor folder. The extension makes one called `Sabor` in your Downloads. You can also make your own, with one sub-folder per direction.

If your Sabor folder is somewhere else, tell your AI once ("my Sabor folder is at …") or run `npx -y sabordesign-mcp set-library "/path/to/Sabor"`.

## Install

### Claude Code

Inside Claude Code, type:

```
/plugin marketplace add sabordesign/sabor
/plugin install sabor@sabor
```

Restart Claude Code, then ask it to "use my Warm editorial direction".

For the connector without the plugin: `claude mcp add sabor -- npx -y sabordesign-mcp`

### Claude desktop app

Open Settings, then Developer, then Edit Config. This opens `claude_desktop_config.json` (on Mac in `~/Library/Application Support/Claude/`, on Windows in `%APPDATA%\Claude\`). Add this, keep any entries already there, then quit and reopen Claude.

```json
{
  "mcpServers": {
    "sabor": { "command": "npx", "args": ["-y", "sabordesign-mcp"] }
  }
}
```

### Cursor

Open or create `~/.cursor/mcp.json` (Windows: `%USERPROFILE%\.cursor\mcp.json`), add the same `mcpServers` block and restart Cursor.

### Codex

```
codex mcp add sabor -- npx -y sabordesign-mcp
```

## Check that it works

```
npx -y sabordesign-mcp doctor
```

It lists what it found and tells you what to fix.

## ChatGPT, Gemini and other chats

Make a pack, which is one picture and one block of text:

```
npx -y sabordesign-mcp pack "Warm editorial"
```

Two files appear in a `_pack` folder inside your Sabor folder:

- `Warm editorial-sheet.jpg`: a numbered contact sheet of up to 12 of your images.
- `Warm editorial-prompt.md`: a prompt to paste, which includes your `DIRECTION.md` if you have one.

Attach the picture to your chat, paste the prompt and say what you want designed.

## What your AI can do

Your AI can find your Sabor folder, list your directions and read one: its `DIRECTION.md`, colours measured from your images and a contact sheet, 12 images to a page. It can look closer at one image, save `DIRECTION.md` (the previous version is kept in `.sabor/`) and save a correction like "less orange" for the next session. It can also make the pack described above. With a licence it also fetches Sabor's guidance for each stage and can export colours and type as `tokens.json` or CSS variables.

## Free version and licence

Saving images is free, and so is using your three oldest direction folders with your own AI. Sabor never hides or deletes the others. It marks them as not usable and says so if your AI asks for one.

A licence adds Sabor's guidance: what your AI reads at each stage of the work (studying a folder, writing the direction, applying it and checking the result). It is meant to beat what an AI does unaided, and it is updated regularly with no new install. A licence also removes the folder limit and turns on the token export. It costs $29 once, or $19 during launch, with no subscription.

Without a licence your AI still reads your folders, lists your directions and saves `DIRECTION.md`, and works from its own judgement. It is told that the guidance is part of the licence. The guidance is free for one folder, your oldest, so you can see what it does.

Sabor checks your key on your computer, then sends it to Sabor's server with each request for guidance. If the Sabor extension is open in the browser where you pay, it unlocks by itself. Otherwise press Copy key on the page you reach after paying, then tell your AI "I copied my Sabor key": the connector saves it from your clipboard, so the key never goes into the chat. From a terminal:

```
npx -y sabordesign-mcp licence --clipboard
npx -y sabordesign-mcp licence "<your key>"
```

Or paste the key into the extension's Settings, which saves it where the connector looks.

## Good to know

- Sabor writes `DIRECTION.md`, `tokens.json`, a `.sabor/` cache folder, the `_pack/` folder and, if you save a licence key, one line in its own settings. It does not change or delete your images.
- It reads only inside your Sabor folder, plus its own settings, and refuses a folder that links to somewhere outside.
- Nothing leaves your computer except the request for Sabor's guidance. It carries the stage name (study, write, apply, check or tools) and your licence key, or the word `trial` on the free trial. It never carries an image, a folder name or any text from your directions. Your internet address reaches Sabor's server, as it reaches any website you visit, and the server keeps nothing from these requests. If the server cannot be reached, your AI is told, and everything except the guidance still works. The clipboard is read only when you ask to add your key, and only the key is kept. Buy links name the kind of app they came from, such as `connector-claude`, so sales can be counted by source; they say nothing about you.
- JPEG, PNG and WebP work. GIF uses its first frame. AVIF works for most files. If an image cannot be read, your AI is told which and carries on.
- Settings live in `~/Library/Application Support/Sabor` on Mac, `%APPDATA%\Sabor` on Windows and `~/.config/sabor` on Linux.
