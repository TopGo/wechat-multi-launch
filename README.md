# 微信多开

![Platform: macOS](https://img.shields.io/badge/platform-macOS-black?logo=apple)
![Verified WeChat: 4.2.2](https://img.shields.io/badge/WeChat-4.2.2_verified-07C160?logo=wechat&logoColor=white)
[![Latest release](https://img.shields.io/github/v/release/yueshaosheng/wechat-multi-launch)](https://github.com/yueshaosheng/wechat-multi-launch/releases/latest)

**简体中文** | [English](README.en.md)

macOS 微信多开工具，支持中文 / English，可按总开数创建 `WeChat2.app` 至 `WeChat9.app`，并自动为每个副本换上不同颜色的图标。提供命令行与原生图形界面（GUI）两种用法。

## 适用平台

- **仅适用于 macOS**，不适用于 Windows、Linux、iOS 或 Android。
- 原版微信需安装在 `/Applications/WeChat.app`，当前账户需有“应用程序”目录的写入权限。
- **已验证微信版本：Mac 微信 4.2.2（build 270861，v1.4.0）**。测试环境为 macOS 26.7.3 / Apple Silicon。

## 使用方法

### 方法一：一行命令

```sh
zsh -c "$(curl -fsSL https://raw.githubusercontent.com/yueshaosheng/wechat-multi-launch/main/WeChat-Multi-Launch.command)"
```

粘贴到“终端”里按回车，按命令行提示操作即可。

### 方法二：下载图形界面（GUI）

从 [Releases](https://github.com/yueshaosheng/wechat-multi-launch/releases/latest) 下载 DMG 并安装 GUI 即可。

![微信多开 GUI](docs/gui.png)

## 脚本参数

命令行脚本与 GUI 内置的是同一份实现，支持以下参数：

| 参数 | 说明 |
| --- | --- |
| （无） | 交互式创建 / 重建副本：选择语言、总开数（2–9）、图标方案并确认 |
| `--list-backups` | 列出废纸篓里可回退的备份批次（副本、微信构建号、占用空间） |
| `--rollback` | 把每个副本换回各自最近一次的备份，启动后复检 |
| `--rollback STAMP` | 只回退到指定批次，`STAMP` 取自 `--list-backups` 的批次列 |
| `--lang 1\|2` | 跳过语言选择：1 中文，2 English |
| `--yes`、`-y` | 所有确认自动接受 |
| `-h`、`--help` | 显示帮助 |

退出码：`0` 成功，`2` 副本已处理但未全部启动，`1` 失败或没有可用备份。

### 使用示例

```sh
# 交互式创建 / 重建（最常用）
zsh WeChat-Multi-Launch.command

# 跳过语言选择，直接进入交互流程
zsh WeChat-Multi-Launch.command --lang 1

# 查看可回退的备份
zsh WeChat-Multi-Launch.command --list-backups

# 每个副本回退到最近一次备份，不询问确认
zsh WeChat-Multi-Launch.command --rollback --yes

# 只回退到指定批次
zsh WeChat-Multi-Launch.command --rollback 20261210-225241 --yes

# 一行命令方式（参数写在占位符 x 之后）
zsh -c "$(curl -fsSL https://raw.githubusercontent.com/yueshaosheng/wechat-multi-launch/main/WeChat-Multi-Launch.command)" x --rollback --yes
```

说明：

- 参数顺序任意，可组合，例如 `--lang 2 --rollback --yes`。
- 回退只替换 `/Applications/WeChatN.app`，不碰 `~/Library/Containers/com.tencent.xinWeChatN` 里的聊天数据；被换下来的副本改名 `WeChatN-replaced-<时间>.app` 留在废纸篓，回退本身也可以撤回。
- 回退时如果某个副本是上次新建、没有更早的备份，会直接把它移走。
- GUI 界面可调的是语言、总开数和图标方案；“创建副本”调用不带参数的交互流程，“多开失败时回退副本”等价于 `--lang N --rollback --yes`。

## 更新微信

1. 更新原版微信：`/Applications/WeChat.app` 会提示新版本，按提示更新即可（也可以从微信官网下载新版覆盖安装）。多开副本不需要单独更新。
2. 更新完成后，先打开一次原版微信，确认能正常登录。
3. 重新运行多开脚本，或打开多开软件点击“创建副本”，已有副本会按新版微信重建。总开数和之前保持一致即可。
4. 如果新版本下副本启动失败，脚本会提示回退，也可以随时执行 `--rollback`，或在软件里点击“多开失败时回退副本”，把副本换回更新前的版本。

## 更新与数据安全说明

- 脚本不删除聊天数据；每个副本使用 `~/Library/Containers/com.tencent.xinWeChatN` 数据目录（`N` 为副本编号）。输入较小总开数不会删除编号更高的已有副本。
- 废纸篓中的旧副本只是应用备份，不是聊天记录备份。重建前请备份重要聊天记录，确认使用正常后再清理旧副本。
