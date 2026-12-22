# Racoon Text

A cyber-futuristic, vim-like terminal code editor made for **RoLang**.

## Install (terminal)

```bash
curl -fsSL https://raw.githubusercontent.com/Rolang-Programmimg/racoon-text/master/racoon-text -o ~/.local/bin/racoon-text && chmod +x ~/.local/bin/racoon-text
```

Make sure `~/.local/bin` is in your `PATH`, then run:

```bash
racoon-text
```

## Run

```bash
python3 racoon-text [file.ro]
# or
chmod +x racoon-text
./racoon-text
```

## Features
- RoLang syntax highlighting (`rolang::import`, `build->`, `stack->`, `let/mut`, `consultate`, `enum/class`, `prt_`, types, comments, strings)
- Vim-style modal editing (Normal/Insert/Command)
- Tokyo Night neon / cyber UI with blinking cursor
- Left file tree sidebar (`Ctrl+L`, Neovim-style, resizable with `+/-`)
- Built-in Linux terminal (`Ctrl+T` open/focus, `Ctrl+T+c` close terminal only)
- `Ctrl+F` new `.ro` file modal
- Save/search/undo/redo (`:w`, `:q`, `:wq`, `/search`, `dd/yy/p`, `u`)

## Keys
- `i/a/o/O` insert modes, `Esc` normal
- `Ctrl+S` or `:w` save
- `Ctrl+L` file tree
- `Ctrl+T` terminal, `Ctrl+T+c` close terminal
- `Ctrl+F` new RoLang file
