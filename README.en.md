# WeChat Multi Launch

![Platform: macOS](https://img.shields.io/badge/platform-macOS-black?logo=apple)
![Verified WeChat: 4.2.2](https://img.shields.io/badge/WeChat-4.2.2_verified-07C160?logo=wechat&logoColor=white)
[![Latest release](https://img.shields.io/github/v/release/yueshaosheng/wechat-multi-launch)](https://github.com/yueshaosheng/wechat-multi-launch/releases/latest)

[简体中文](README.md) | **English**

A macOS tool to create or rebuild multiple copies from `WeChat2.app` through `WeChat9.app`, with Chinese and English prompts and an automatic alternate icon for every copy. Available as a command-line script or a native graphical app (GUI).

## Platform

- **macOS only.** Not for Windows, Linux, iOS or Android.
- Install the original app at `/Applications/WeChat.app`. Your account needs write access to Applications.
- **Verified version: WeChat for Mac 4.2.2 (build 270861) with v1.4.0**. Tested on macOS 26.7.3 / Apple Silicon.

## Usage

### Option 1: one command

```sh
zsh -c "$(curl -fsSL https://raw.githubusercontent.com/yueshaosheng/wechat-multi-launch/main/WeChat-Multi-Launch.command)"
```

Paste it into Terminal and follow the on-screen prompts.

### Option 2: download the GUI

Download the DMG from [Releases](https://github.com/yueshaosheng/wechat-multi-launch/releases/latest) and install the GUI.

![WeChat Multi Launch GUI](docs/gui.png)

## Script options

The command-line script and the bundled script inside the GUI are the same implementation. Supported options:

| Option | Description |
| --- | --- |
| (none) | Interactive create / rebuild: choose language, total instances (2-9), icon style, then confirm |
| `--list-backups` | List rollback batches in Trash (copies, WeChat build, size) |
| `--rollback` | Restore every copy to its most recent backup, then relaunch and re-check |
| `--rollback STAMP` | Restore one specific batch; `STAMP` comes from `--list-backups` |
| `--lang 1\|2` | Skip the language prompt: 1 Chinese, 2 English |
| `--yes`, `-y` | Accept every confirmation |
| `-h`, `--help` | Show help |

Exit status: `0` success, `2` copies processed but not all running, `1` failure or no backup available.

### Examples

```sh
# Interactive create / rebuild (the usual case)
zsh WeChat-Multi-Launch.command

# Skip the language prompt
zsh WeChat-Multi-Launch.command --lang 1

# Show rollback batches
zsh WeChat-Multi-Launch.command --list-backups

# Roll every copy back to its newest backup without prompting
zsh WeChat-Multi-Launch.command --rollback --yes

# Restore one specific batch
zsh WeChat-Multi-Launch.command --rollback 20261210-225241 --yes

# One-liner form (options go after the placeholder x)
zsh -c "$(curl -fsSL https://raw.githubusercontent.com/yueshaosheng/wechat-multi-launch/main/WeChat-Multi-Launch.command)" x --rollback --yes
```

Notes:

- Options may be given in any order and combined, e.g. `--lang 2 --rollback --yes`.
- Rollback only swaps `/Applications/WeChatN.app`; chat data in `~/Library/Containers/com.tencent.xinWeChatN` is untouched. The replaced copy is kept in Trash as `WeChatN-replaced-<time>.app`, so the rollback itself can be undone.
- A copy created by the last run with no older backup is removed on rollback.
- In the GUI you choose language, total instances and icon style; "Create Copies" runs the interactive flow and "Roll Back If Copies Fail" is equivalent to `--lang N --rollback --yes`.

## Updating WeChat

1. Update the original app: open `/Applications/WeChat.app` and accept the update prompt, or download the new version from the WeChat website and install it over the old one. Copies do not update themselves.
2. Launch the original app once and confirm it still logs in normally.
3. Run the multi-launch script again, or open the GUI and press "Create Copies". Existing copies are rebuilt from the new WeChat version; keep the same total as before.
4. If a copy does not start on the new version, the script offers to roll back. You can also run `--rollback` or press "Roll Back If Copies Fail" in the GUI to restore the copies from before the update.

## Updates and data safety

- The script does not delete chat data. Each copy uses `~/Library/Containers/com.tencent.xinWeChatN`, where `N` is its number. Choosing a smaller total does not remove existing higher-numbered copies.
- The old copy in Trash is an application backup, not a chat backup. Back up important chats before rebuilding and check that everything works before removing the old copy.
