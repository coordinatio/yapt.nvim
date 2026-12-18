# yapt.nvim

![A Neovim sports car with a cross-shaped YAPT adapter and three plugs matching the sockets at three charging stations.](docs/images/yapt-cross.webp)

**Write prompts in Neovim. Send them to the AI CLI you already use.**

Select a function, paste a reference to its lines into a Markdown prompt, and send it to OpenCode, Claude Code, Cursor Agent, or Aider. Press **F12** in the terminal to edit your last prompt while the CLI keeps running.

[Install](#install) · [Try it](#ask-about-a-function) · [Commands and keys](#commands-and-keys) · [Configuration](#configuration)

## Install

You need **Neovim 0.11+** and a CLI you can run from your shell. For [lazy.nvim](https://github.com/folke/lazy.nvim), set `command` to the executable you use.

```lua
{
  "coordinatio/yapt.nvim",
  opts = { command = "opencode" }, -- or "claude", "cursor-agent", "aider"
}
```

Run `:PTT` in Normal mode to open your CLI. Once it starts, press <kbd>Alt</kbd> + <kbd>`</kbd> to hide the split. Press the same keys again to return to the running session.

<details>
<summary>Other plugin managers and default command</summary>

With [packer.nvim](https://github.com/wbthomason/packer.nvim), add the following to your plugin list.

```lua
use {
  "coordinatio/yapt.nvim",
  config = function()
    require("yapt").setup({ command = "claude" })
  end,
}
```

With [vim-plug](https://github.com/junegunn/vim-plug), put `Plug 'coordinatio/yapt.nvim'` inside your plug block.

YAPT loads automatically. If you omit `command`, YAPT prefers `cursor-agent` when available and otherwise runs `opencode`.

</details>

## Ask about a function

![YAPT in Neovim. Copy a range from retry.lua, send a Markdown prompt, switch sessions with F6, and reopen the prompt with F12.](docs/yapt.gif)

*The demo uses Space as `<leader>`, Telescope for session previews, and a local demo CLI that runs a Lua test.*

Start in a saved source file. Here’s the prompt from the demo. You can build it without Telescope.

```text
@/tmp/shop/src/retry.lua:3-11
Can a timeout charge a customer twice?
```

1. **Select the lines** in Visual mode and press `<leader>ac`. YAPT copies the absolute path and line range to Neovim’s unnamed register.
2. **Write the question.** Press `<leader>ah` (`:PTPrompt`), then `p` to paste the reference. Press `o` to write your question on the next line and `Esc` when you’re done.
3. **Send the prompt** with `<leader>ae` (`:PTSend`). YAPT saves the Markdown file under `.nvim-yapt/history/`, sends its contents to the last session (starting one if needed), and closes the prompt buffer.
4. **Follow up.** Press `F12` in Terminal mode or run `:PTLast` from your code. Append `Add a regression test.` and send the revised prompt.

YAPT sends the reference as text. Your CLI decides how to interpret it. If you want to send just the reference, press <kbd>Alt</kbd> + <kbd>`</kbd> with the lines still selected.

> [!IMPORTANT]
> `:PTSend` and `:PTNew` save and send the **entire current file** when it contains text. Use `:PTT` in Normal mode to open the terminal without sending anything.

## Keep reviews and implementation separate

In the terminal, press `F2` to name the session **Review**. Press `F7` to start a fresh session and name it **Implementation**. Switch between them with `F6`. You can hide either session while it works.

[Telescope](https://github.com/nvim-telescope/telescope.nvim) adds output previews to `F6` and lets you rename a session with `Ctrl-r` in the picker. Without it, YAPT uses `vim.ui.select` for sessions, commands, and presets.

## Share a review prompt with your team

Save a reusable prompt as `.nvim-yapt/prompts/review.md` in your project.

```markdown
Review the staged diff for changes to retry behavior.
For each possible duplicate write, cite the file and line.
Suggest a failing test before proposing a fix.
```

Run `:PTPresets` and press `Enter`. YAPT opens a copy in history, so you can tailor the request without editing the shared file.

To give the agent a place to write a report, type `Write the review to` and run `:PTArtefact review` at the end of the line. YAPT creates the directory and inserts a path like `.nvim-yapt/artefacts/2026-10-26_11-15-03_review.md`. The agent writes the file.

To commit shared prompts while keeping drafts and reports out of Git, add these rules to `.gitignore`.

```gitignore
.nvim-yapt/*
!.nvim-yapt/prompts/
!.nvim-yapt/prompts/**
```

<details>
<summary>Preset libraries and Telescope shortcuts</summary>

Project presets live under `.nvim-yapt/prompts/` in the current working directory. Personal presets live under `stdpath("config")/yapt/prompts/` (usually `~/.config/nvim/yapt/prompts/`). Both support nested folders. Project entries appear first. Identically named presets from both sources remain available.

`Enter` opens a copy in the current window when possible. YAPT opens a split for protected windows such as sidebars, previews, and pinned buffers. Telescope adds these actions.

| Key | Action |
| --- | --- |
| `Ctrl-x` / `Ctrl-v` / `Ctrl-t` | Open a copy in a horizontal split, vertical split, or new tab |
| `Ctrl-s` | Send immediately and keep a history copy |
| `Ctrl-y` | Insert the preset at the cursor in the current file |

</details>

<details>
<summary>History and report files</summary>

- YAPT autosaves modified prompt drafts when you leave them. Set `history.autosave = false` to disable this. Sending still saves your changes.
- You can write a prompt in an unnamed buffer with `:enew`. Sending saves it to history. Sending an ordinary named file saves it in place.
- `:PTArtefact weekly report` turns spaces into hyphens, replaces unsafe filename characters, strips leading dots, and adds `.md` unless you provide a short extension such as `.json`. A numeric suffix resolves collisions.
- Relative report paths assume the CLI and Neovim share a working directory. Use an absolute `artefacts.dir` if they differ. YAPT expands `~/` and environment variables. Avoid spaces in the directory if your CLI splits paths on whitespace.
- `:PTArtefacts` lists non-hidden files newest first, using the timestamp in the name or the modification time. Reopen the picker to refresh a cached preview.

</details>

## Commands and keys

### From a file

| Key | Command | Action |
| --- | --- | --- |
| <kbd>Alt</kbd> + <kbd>`</kbd> | `:PTT` | Toggle the last session in a split |
| `Alt-=` | `:PTFullscreen` | Toggle the terminal in the current window |
| `F6` | `:PTSelect` | Switch sessions |
| `<leader>ar` | `:PTRename [name]` | Rename the active session |
| `<leader>ac` | — | Copy a file reference in Normal mode or a line range in Visual mode |
| `<leader>ah` | `:PTPrompt` | Start a Markdown prompt |
| `<leader>ae` | `:PTSend` | Send the current buffer to the last session |
| `<leader>an` | `:PTNew [name]` | Start a new session and send the buffer if nonempty |
| `<leader>al` | `:PTLast` | Reopen the most recent prompt |
| `<leader>aH` | `:PTHistory` | Browse saved prompts with Telescope |
| `<leader>ap` | `:PTPresets` | Choose a reusable prompt |
| `<leader>aa` | `:PTArtefact [name]` | Insert a timestamped output path |
| `<leader>aA` | `:PTArtefacts` | Browse reports with Telescope |

In Visual mode, both terminal toggles also send the selected line range as an `@file:start-end` reference.

<details>
<summary>Fullscreen, ranges, and utility commands</summary>

| Command | Action |
| --- | --- |
| `:PTSendFullscreen` (`<leader>aE`) | Send the buffer and show the session fullscreen |
| `:PTNewFullscreen [name]` (`<leader>aN`) | Start fullscreen and send the buffer if nonempty |
| `:10,20PTCopyLink` | Copy a reference to lines 10–20. `:PTCopyLink` alone uses the current line |
| `:PTSay <text>` | Send text to the active terminal |
| `:PTList` | List sessions and their status |
| `:PTVersion` | Show the plugin version |

</details>

### From the terminal

| Key | Action |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>`</kbd> | Hide the terminal |
| `Alt-w` | Return to another window and leave the terminal visible |
| `Alt-=` | Show the session fullscreen or return to the file |
| `F2` / `F6` / `F7` | Rename, switch, or start a fresh session |
| `F12` | Hide the terminal and open the latest prompt |

In the terminal buffer’s **Normal mode**, press `<leader>i` to pass the next key directly to the running program. To end a session, quit the program inside it.

## Configuration

Use a list of commands to choose a CLI each time you start a session. Here is a [lazy.nvim](https://github.com/folke/lazy.nvim) example with a narrower split.

```lua
{
  "coordinatio/yapt.nvim",
  opts = {
    command = {
      { "OpenCode", "opencode" },
      { "Claude Code", "claude" },
    },
    split = { position = "right", size = 0.4 },
  },
}
```

<details>
<summary>Key mappings, directories, and hooks</summary>

Pass these options in `opts` or to `require("yapt").setup()`. See [config.lua](lua/yapt/config.lua) for all defaults.

```lua
{
  command = { "opencode", "claude", "aider" },
  split = { position = "bottom", size = 0.35 }, -- left, right, top, bottom
  keybindings = { toggle = "<C-a>", select = "<leader>as" },
  terminal_keybindings = { hide = "<C-a>", new = "<F7>" },
  history = { dir = ".nvim-yapt/history", autosave = true },
  prompts = { project_dir = ".nvim-yapt/prompts" },
  artefacts = { dir = ".nvim-yapt/artefacts" },
  terminal = { default_name = "Session", trim_yank_trailing_whitespace = true },
  term_opts = {
    on_open = function() end,
    on_close = function(exit_code) end,
  },
}
```

- Commands can also use `{ label = "Claude Code", command = "claude" }`.
- Set `prompts.dir` to change the global library. An empty string disables either preset source. Set `artefacts = false` to disable report paths.
- By default, yanking terminal output trims trailing spaces on each line. Disable `trim_yank_trailing_whitespace` to preserve intentional spaces.

</details>

<details>
<summary>Lua API</summary>

```lua
local yapt = require("yapt")

for _, session in ipairs(yapt.tabs.list_terminals()) do
  print(session.id, session.name)
end

local id = yapt.tabs.get_active()
if id and yapt.terminal.is_running(id) then
  yapt.terminal.send_text("Review the staged diff.", id)
end
```

See [session management](lua/yapt/tabs.lua) and [terminal controls](lua/yapt/terminal.lua) for more.

</details>

## Troubleshooting

- **The terminal closes immediately.** Run the configured command in your shell, check `:echo executable('opencode')` with your CLI name, and inspect `:messages`.
- **A shortcut does nothing.** Try the corresponding command. Use `:verbose nmap <leader>ae` or `:verbose xmap <leader>ac` to see which plugin owns the mapping.
- **The prompt is empty.** `:PTSend` skips blank buffers. Use `:PTT` to launch the CLI on its own.
- **History or reports won’t open.** Install Telescope for `:PTHistory` and `:PTArtefacts`. You can always open the files directly or use `:PTLast` for the latest prompt.

## Credits and license

YAPT began as a fork of [felixcuello/neovim-cursor](https://github.com/felixcuello/neovim-cursor). Licensed under [GPLv3](LICENSE).
