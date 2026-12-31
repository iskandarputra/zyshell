# zy

**A Linux shell with the tools you would otherwise install next to it.** Full name: `zyshell`. Written in C. MIT licensed.

[![Release](https://img.shields.io/github/v/release/iskandarputra/zyshell?color=f6c177)](https://github.com/iskandarputra/zyshell/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-3da639.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux-4c8bf5.svg)](#install)
[![Architecture](https://img.shields.io/badge/arch-amd64-845ec2.svg)](#install)

zy keeps the shell you know: pipes, redirections, globs, functions, jobs, history. On top of that it has pipelines that carry real data, a prompt you shape from one TOML file, and a file manager, a fuzzy finder and a directory jumper built in. It is one program, and none of this needs a plugin.

![zy welcome banner](assets/1-zyshell-main.png)

- [Try it](#try-it)
- [Install](#install)
- [What it looks like in use](#what-it-looks-like-in-use)
- [What is built in](#what-is-built-in)
- [A closer look](#a-closer-look)
- [Coming from another shell](#coming-from-another-shell)
- [Policy, audit and privacy](#policy-audit-and-privacy)
- [Move your setup to another machine](#move-your-setup-to-another-machine)
- [Uninstall](#uninstall)
- [Credits](#credits)

## Try it

```sh
docker run --rm -it ghcr.io/iskandarputra/zyshell:latest
```

This opens zy in a container. Type `exit` when you are done, and the container is gone.

The prompt uses symbols from a Nerd Font. If you see boxes in their place, install one with the line below and choose "MesloLGL Nerd Font" in your terminal's settings:

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/iskandarputra/zyshell/main/setup-font.sh)
```

## Install

zy is a `.deb` package for Debian, Ubuntu and systems based on them, on amd64. Download the latest one from the [Releases page](https://github.com/iskandarputra/zyshell/releases/latest), then:

```bash
sudo apt install ./zy_*_amd64.deb
```

`apt` installs the libraries zy needs. It also recommends `git` for the git parts of the prompt and of `explore`, and `tzdata` for time zones. To upgrade, download the new package and run the same command.

After the install, a short setup in the same terminal offers to restore a backup, install a Nerd Font, install Neovim, install the preview tools for `explore`, make zy your login shell, and start it. It leaves out what you already have, and you can skip every step and do it later:

```sh
/usr/share/zy/setup-font.sh     # install the font
chsh -s /usr/bin/zy             # make zy your login shell
```

Without a terminal, or with `DEBIAN_FRONTEND=noninteractive`, nothing is asked. That is what you want in a Dockerfile or in CI.

<details>
<summary><b>Check the download first</b></summary>

Every release has a `SHA256SUMS` file, and a signature for it in `SHA256SUMS.minisig`. The public key is [zy-release.pub](zy-release.pub) in this repository.

```bash
minisign -Vm SHA256SUMS -p zy-release.pub   # the list comes from the maintainer
sha256sum -c SHA256SUMS --ignore-missing    # the package is the one in the list
```

The ID of the key is `C1579DFC199C18BB`. Releases up to v1.0.50 were signed with an older key, `D2429030802BE314`.
</details>

<details>
<summary><b>Optional tools that zy uses when they are there</b></summary>

| Tool | What it adds |
|---|---|
| `poppler-utils` | Pages of PDF files in the preview of `explore` |
| `ffmpeg` | Pictures out of videos in the preview |
| `ghostscript` | PostScript files in the preview |
| `chafa` | Images in terminals that have neither kitty graphics nor sixel |
| `ripgrep` | One more way to search in `explore` |
| `xdg-utils` | Opens HTML pages in your browser |
| `neovim` | The editor, when `$EDITOR` is not set |
| `libbrotli1` | `from msgpackz` and `to msgpackz` |

zy works without them.
</details>

<details>
<summary><b>What the package puts on your system</b></summary>

| Path | What it is |
|---|---|
| `/usr/bin/zy` | The shell. `zyshell` is a link to it |
| `/usr/local/bin/zy`, `/usr/local/bin/zyshell` | Links for editors that look there |
| `/usr/share/zy/` | The font helper and defaults |
| `/usr/share/doc/zy/copyright` | The licenses |
| `/etc/zy/` | Defaults for all users, and the policy file |
| `/etc/shells` | One line, so that `chsh` accepts zy |

Your own files are in `~/.zy/` and `~/.zyrc`. `zy-files` shows all of these paths on your machine, with their sizes.
</details>

## What it looks like in use

Commands such as `ls`, `ps` and `open` give tables, not text, so there is no counting of columns with `awk`:

```sh
# the newest files over 1 MB
ls | where size > 1mb | sort-by modified --reverse | first 5

# the processes that take the most memory
ps | where mem > 100mb | select pid name mem cpu | sort-by mem --reverse

# how many files there are of each kind
ls | get name | path parse | get extension | uniq --count | sort-by count --reverse
```

Files and web services come in as data, and go out in the format you need:

```sh
# read a value from a config file
open Cargo.toml | get dependencies

# change a JSON file in place
open package.json | upsert version "2.0.0" | save --force package.json

# from CSV to YAML
open inventory.csv | where price > 50 | to yaml | save inventory.yaml

# ask a web service
http get https://api.github.com/repos/iskandarputra/zyshell/releases | get tag_name
```

Other programs are still part of it. They get plain text from zy, and zy reads their lines:

```sh
git log --oneline | lines | where $it =~ fix | first 10
ls | grep zy
tail -f app.log | lines | where $it =~ error
```

zy reads and writes JSON, CSV, TSV, TOML, YAML, XML, Markdown, NUON, KDL, RON, MessagePack and dotenv files. It also reads INI files, Excel and OpenDocument spreadsheets and SQLite databases, and it writes HTML.

## What is built in

| You may use now | In zy |
|---|---|
| **starship** | A prompt made of modules in one TOML file, with themes and the `customize` screen |
| **fzf** | `fzf`, with the same search syntax and `--multi` |
| **zoxide**, **z.lua** | `z` and `zi`. `z --import` takes over the data of zoxide |
| **yazi**, **ranger**, **lf** | `explore`, a file manager with previews |
| **jq**, **yq**, **dasel** | `open`, `from ...` and `to ...`, with `get`, `where`, `select` and `sort-by` for all formats |
| **ripgrep** | `fff-grep`, which keeps an index of the folder for repeated searches |
| **curl**, **httpie** | `http get`, `http post`, `http put`, `http patch`, `http delete`, `http head` |
| **sqlite3** | `query db` for database files, `stor` for a database in memory |
| **make** for small jobs | `task`, which reads a `.zytasks` file and runs what a task depends on first |
| **bats** and the like | `test-run` for `.zytest` files, with `assert-eq` and other checks |
| **zsh-autosuggestions**, **zsh-syntax-highlighting** | Suggestions from your history and colours while you type |

`help` lists every command, and `help <command>` explains one.

## A closer look

### `help`

All commands by topic, with a description and examples. Type to search, `Tab` goes to the next pane, `y` copies the name of the command.

![zy help](assets/2-zyshell-help.png)

### `customize`

Choose a theme, the shape of the pills and the modules of your prompt. The right side shows each choice before you take it. What you choose is written to `~/.zy/config.toml`, and the next prompt has it.

![zy customize](assets/3-zyshell-customize.png)

Each pill can have a shape of its own, and you can put a left and a right end together yourself.

![zy customize, pill shapes](assets/6-zyshell-customize-pills.png)

You can also edit the TOML file by hand. The prompt follows when you save it. The modules cover languages, clouds, containers, version control and the state of the system, and a slow one can run in the background (`async = true`), so the prompt never waits for it. Dark and light themes are included, among them Catppuccin, Dracula, Gruvbox, Nord, Rose Pine, Solarized and Tokyo Night. A theme colours your terminal as well, if the terminal allows it.

### `explore`

A file manager in three columns: bookmarks, disks and recent folders on the left, the files in the middle, a preview on the right. The preview shows source code in colour, images, archives, and pages of PDF files. When you leave with `Esc`, the shell is in the folder you ended up in.

![zy explore](assets/4-zyshell-explore.png)

| Key | What it does |
|---|---|
| `/` | Narrow the list while you type |
| `L` | Search the text of all files below. `Enter` opens a hit at its line in your editor |
| `Space` | Mark files, also over several folders |
| `r`, `Ctrl-R` | Rename many files in your editor, or by a pattern with a preview |
| `Enter` on an archive | Look inside without unpacking. `x` unpacks, `c` and `C` make a `.zip` or `.tar.zst` |
| `\` | Show the changes against git, or between two marked files |
| `H` | Open the file as a page in your browser |
| `?` | All keys |

You can change the keys in the `[explore.keys]` table of `~/.zy/config.toml`.

`H` makes a page out of a file, or out of its changes:

![zy explore, a file as HTML](assets/8-zyshell-explore-html.png)

![zy explore, changes as HTML](assets/7-zyshell-explore-html-diff.png)

With data in the pipe, `explore` shows that data: `open data.json | explore`.

### `z` and `zi`

`z proj` goes to the folder you visit most that fits the name. `zi` lets you choose from a list, grouped by the time of your last visit, with your bookmarks in a tab of their own.

![zy zi](assets/9-zyshell-zi.png)

![zy zi, bookmarks](assets/5-zyshell-zi-bookmark.png)

### Search for people and for AI agents

`fff-find` and `fff-grep` search a project by name and by content, and skip what `.gitignore` names. Their results are tables, so you can go on with `where` and `group-by`. `fff-serve --mcp` offers the same search to AI agents over MCP.

## Coming from another shell

**bash and zsh.** Quoting, expansion, arrays, `[[ ]]`, `trap`, job control, `mapfile`, `shopt`, history expansion with `!!` and the usual keys work as you expect. Your scripts are safe: a file that starts with `#!/bin/bash` is still run by bash. zy differs from bash on purpose in some places, for example `echo a b` gives a list and `for x in $list` goes over the items of a list. `emulate bash` switches such differences off.

**Nushell.** The commands for data have the same names and options, and most pipelines run without a change. zy adds what bash users expect, so `export`, `&&`, `2>&1` and here-documents work too.

## Policy, audit and privacy

- **History** stays on your machine, in `~/.zy/`.
- **Audit log.** Off until you turn it on. With `enabled = true` under `[audit]` in `~/.zy/config.toml`, zy writes down each command you type, with the folder, the status and the time it took. The entries are chained with SHA-256, so `audit verify` finds out if one was changed.
- **Policy.** Rules can allow, refuse, limit or warn about commands. Load a file with `zy --policy FILE`, or use the `policy` command.
- **Project settings.** A folder can bring its own settings in `.zy/project.toml`. zy uses them only after you have read the file and typed `project allow`.

## Move your setup to another machine

```sh
migrate export                                   # on the old machine
migrate import ~/zy_migrate_<timestamp>.tar.gz   # on the new one
```

The archive has your settings, themes, bookmarks and history, and a checksum next to it. Before an import, zy makes a backup of what is there.

## Uninstall

```bash
sudo apt remove zy
```

This removes the program, its links and the line in `/etc/shells`. A policy file that you have changed stays, and so do `~/.zy/` and `~/.zyrc`. `sudo apt purge zy` asks whether to delete these too. Without a terminal it deletes them without asking.

## About this repository

It holds the releases and this page. The source code is in a private repository for now. Please report problems and ideas in [Issues](https://github.com/iskandarputra/zyshell/issues). More about zy is on https://www.iskandarputra.com.

## Credits

zy stands on the work of others. From the shells and tools below it takes ideas, not code. The libraries at the end are part of zy or used by it. [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) has the license of each one, with the date it was checked.

### Shells and data

| Project | License | What zy took from it |
|---|---|---|
| [Bash](https://www.gnu.org/software/bash/) | GPL-3.0-or-later | The language of scripts, `BASH_REMATCH`, `trap`, `mapfile`, `bind`, `shopt`, history expansion |
| [Zsh](https://www.zsh.org/) | Zsh License (MIT-style) | The completion system, `zstyle`, `zpty`, `compdef`, short forms of parameter expansion |
| [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) | MIT | Aliases, and a shell that is comfortable from the start |
| [Nushell](https://github.com/nushell/nushell) | MIT | Pipelines of structured data, and the names and options of the commands for them |

### Prompt

| Project | License | What zy took from it |
|---|---|---|
| [Starship](https://github.com/starship/starship) | ISC | A prompt made of modules in a TOML file, the grammar for formats and styles, the `detect_files`, `detect_folders` and `detect_extensions` settings |
| [Powerline Extra Symbols](https://github.com/ryanoasis/powerline-extra-symbols) | MIT | The symbols for the ends of the pills. They come from your font |
| [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) | MIT (project) and SIL OFL 1.1 (font files) | The font with all symbols. zy does not contain it, the font helper downloads it from there |

### Files and folders

| Project | License | What zy took from it |
|---|---|---|
| [Yazi](https://github.com/sxyazi/yazi) | MIT | How a file manager in the terminal can feel: columns, previews, archives, visual mode, tabs |
| [fzf](https://github.com/junegunn/fzf) | MIT | The search syntax (`'exact`, `^prefix`, `suffix$`, `!not`) and the options `--multi`, `--reverse`, `--select-1` |
| [fff](https://github.com/dylanaraps/fff), the file manager in Bash | MIT | The name and the spirit |
| [fff.nvim](https://github.com/dmtrKovalenko/fff.nvim) | MIT | The index of a project, the reader for `.gitignore`, the quick test before a search |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | MIT | Folders ranked by how often and how recently you were there |
| [z.lua](https://github.com/skywind3000/z.lua) | MIT | The `zi` picker |

### Libraries

| Library | License | What it does in zy | How |
|---|---|---|---|
| [tomlc99](https://github.com/cktan/tomlc99) | MIT | Reads TOML | Part of the program |
| [stb_image](https://github.com/nothings/stb) | Public domain | Reads images for the preview | Part of the program |
| [SQLite](https://www.sqlite.org) | Public domain | Databases, history, the audit log | From your system |
| [PCRE2](https://www.pcre.org) | BSD-3-Clause | Regular expressions | From your system |
| [OpenSSL](https://www.openssl.org) | Apache-2.0 | HTTPS | From your system |
| [libexpat](https://libexpat.github.io) | MIT | Reads XML | From your system |
| [libarchive](https://libarchive.org) | BSD-2-Clause | Archives in `explore` | From your system |

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2025-2026 Iskandar Putra.

The libraries above keep their own licenses.
