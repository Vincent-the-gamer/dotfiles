<div align="center">
  <img width="1376" height="768" alt="illya-whale-pinkroom-b" src="https://github.com/user-attachments/assets/ecbecad0-f033-48ec-91a4-17fc92e2e457" />
  <h1>dotfiles</h1>
  <p>My dotfiles.</p>
</div>

# Notice

`.gitattributes` is named `.gitattributes-example` to avoid it change info of this repo, rename it back to use.

For _Rust_ global config, please rename `cargo-config.toml` to config.toml, and put this file into `~/.cargo` folder.

Otherwise, use it's original name.

## AI Agent

> [!IMPORTANT]
> 1. Replace all {{username}} to your username in `config.yml`
>
> 2. The path format is for *nix OS, for Windows, let your agent modify it.

I use [Oh My Pi](https://github.com/can1357/oh-my-pi), config [here](./oh-my-pi/.omp/agent/config.yml).

# macOS Setup

For macOS setup, please refer to [macOS setup document](./macOS/macOS-setup.md).

# Font

Choose your favorite font for your editor, IDE, terminal, etc.

- [Input Mono](https://input.djr.com/)

# Bun

I don't use node, npm anymore, now bun.

[Global bunfig toml](./bun/.bunfig.toml)

# Rust

My `cargo install` tools:

- `wasm-pack`: Compile WebAssembly apps based on Rust.
- `cargo-cache`: Use `cargo cache -a` to automatically clean Cargo cache.

# Terminal

I'm using [kitty](https://github.com/kovidgoyal/kitty), config [here](./kitty/kitty.conf).

This config is using custom shader, see [shaders](./kitty/shaders/README.md).

Using `Tropical Neon Theme`

![kitty](./assets/kitty.png)


# Zed Configuration

![zed-blur](./assets/zed-blur.png)

## Global

> [!IMPORTANT]
> Install extensions before using this config.

My global config is stored in `zed/global.json`. And it requires the following things:

- Icon theme: Catppuccin Icons (Extension)
- Theme: Vitesse Theme Refined (Extension)
- Experimental: use `experimental.theme_overrides` key to define transparent or blurry background.

## Extensions

I have installed the following extensions:

- Theme: [Vitesse Theme Refined](https://github.com/colinlienard/zed-vitesse-theme-refined)
- Icon Theme: [Catppuccin Icons](https://github.com/catppuccin/zed-icons)
- Language Support: Vue, SCSS, Emmet, TOML.

## Eslint config for JavaScript, TypeScript, and Vue.js

Add `zed/js-ts-vue.json` to your `settings.json` to disable Zed's default error hints. Then Zed will use the ESLint configuration in your project's `.eslintrc.json` or `eslint.config.js` file.

More Zed config will be added later.

# VSCode Configuration

My VSCode config is stored in `vscode/settings.json`.

## Extensions

My VSCode extensions are stored in `vscode/extensions.json`.

## Use my config

> [!NOTE]
> For Linux, $XDG_CONFIG_HOME is default to $HOME (/home/user_name/)

Copy the file or content to:

- macOS: `$HOME/Library/Application\ Support/com.mitchellh.ghostty/config`
- Linux: `$XDG_CONFIG_HOME/.config/ghostty/config`

# Oh-my-zsh

Visit my configuration: [.zshrc-oh-my-zsh](https://github.com/Vincent-the-gamer/dotfiles/blob/main/zsh/.zshrc-oh-my-zsh)

> [!NOTE]
> This part of doc is copied from [Oh-my-zsh official repo](https://github.com/ohmyzsh/ohmyzsh)

## Installation

### Prerequisites

- [Zsh](https://www.zsh.org) should be installed (v4.3.9 or more recent is fine but we prefer 5.0.8 and newer). If not pre-installed (run `zsh --version` to confirm), check the following wiki instructions here: [Installing ZSH](https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH)
- `curl` or `wget` should be installed
- `git` should be installed (recommended v2.4.11 or higher)

### Basic Installation

Oh My Zsh is installed by running one of the following commands in your terminal. You can install this via the command-line with either `curl`, `wget` or another similar tool.

| Method    | Command                                                                                           |
| :-------- | :------------------------------------------------------------------------------------------------ |
| **curl**  | `sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"` |
| **wget**  | `sh -c "$(wget -O- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`   |
| **fetch** | `sh -c "$(fetch -o- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`  |

Alternatively, the installer is also mirrored outside GitHub. Using this URL instead may be required if you're in a country like China or India (for certain ISPs), that blocks `raw.githubusercontent.com`:

| Method    | Command                                                                              |
| :-------- | :----------------------------------------------------------------------------------- |
| **curl**  | `sh -c "$(curl -fsSL https://gitee.com/pocmon/ohmyzsh/raw/master/tools/install.sh)"` |
| **wget**  | `sh -c "$(wget -O- https://gitee.com/pocmon/ohmyzsh/raw/master/tools/install.sh)"`   |
| **fetch** | `sh -c "$(fetch -o- https://gitee.com/pocmon/ohmyzsh/raw/master/tools/install.sh)"`  |

_Note that any previous `.zshrc` will be renamed to `.zshrc.pre-oh-my-zsh`. After installation, you can move the configuration you want to preserve into the new `.zshrc`._

## Uninstallation

If you want to uninstall `oh-my-zsh`, just run `uninstall_oh_my_zsh` from the command-line. It will remove itself and revert your previous `bash` or `zsh` configuration.

# Ghostty

> [!CAUTION]
> Deprecated, I use kitty instead.

> [!IMPORTANT]
> Ghostty uses xterm-ghostty as its default terminal type. Because many remote servers lack this terminfo entry, SSH sessions may encounter
> issues like "unknown terminal type," broken backspace, or missing colors.
>
> So I add a ssh config into `.ssh/config`, see [ssh-config](./ghostty/ssh-config)

[Ghostty](https://github.com/ghostty-org/ghostty) is a terminal emulator written in Zig, it allows you to do some customizations by config.

See my config: [My Ghostty Config](./ghostty/config)

Install Ghostty: [Install](https://ghostty.org/docs/install/binary)

![ghostty](./assets/ghostty.png)

## Ghostty Custom Shaders

Ghostty allows you to customize the shaders used to render the terminal.

**Example:**

Glow Shader: `./ghostty/shaders/glow.glsl`

![ghostty-shader](./assets/ghostty-shader.png)

# License

[MIT License | Vincent-the-gamer | @2024-PRESENT](./LICENSE)
