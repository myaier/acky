# arcky

Arcky（ADE 3.0）的 macOS 桌面客户端：把团队频道、工作任务、知识库与统一管理的 Agent / Skills 放进同一个工作区，也提供独立个人区运行多种本地编程 Agent（Claude Code、Codex、Antigravity、Qoder、OpenCode、Devin）。

这个仓库只放说明和安装包。

## 它做什么

- **工作区协同**：一个工作区对接一家 Lark 企业，人与团队统一定义的 Agent 在频道里对齐、推进「在办」，并同步落成工作任务与知识库正本。
- **个人区（个人 ADE）**：在一处管理本机及多台电脑上的个人 Agent 会话、子 Agent、预设、工作流、定时任务、内置浏览器、iOS 模拟器与电脑操作。
- **Agent 跑在你的节点上**：本地 `acky-node` 与独立监督进程持有会话，云端和客户端发版不打断正在运行的 Agent。

## 系统要求

- macOS 12 或更高，Apple 芯片（不支持 Intel）。
- 干活的机器上装好并登录所需编程 Agent（如 Claude Code、Codex、Antigravity 等）。
- 通过所在组织的云端账号登录。

## 安装

### 一行命令（推荐）

退出已打开的 arcky，在「终端」粘贴：

```sh
curl -fsSL https://github.com/myaier/acky/releases/latest/download/install.sh | bash
```

arcky 只支持 Apple 芯片的 Mac。脚本会下载最新的完整 ZIP，核对 SHA-256 后安装到 `/Applications/acky.app`，替换旧副本、清除该应用的 quarantine 标记并打开。应用程序目录需要管理员权限时会提示输入密码。校验失败不会替换旧应用，安装失败会恢复旧副本。发布的脚本锁定同一个版本的 ZIP 与校验文件。

每个 release 都提供固定名称的 [Apple Silicon ZIP](https://github.com/myaier/acky/releases/latest/download/acky-mac-arm64.zip)，供首次安装使用。

### DMG 安装

在 [Releases](https://github.com/myaier/acky/releases) 找到提供 DMG 的版本：用 `acky-<版本>-arm64.dmg`。打开后把 acky.app 拖进「应用程序」，再打开 arcky。

若 macOS 显示「Apple 无法验证」，关闭提示，前往「系统设置 → 隐私与安全性」，找到 acky，点「仍要打开」并确认。参见 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

也可以在确认下载来自本仓库后，在终端执行：

```sh
xattr -dr com.apple.quarantine /Applications/acky.app
open /Applications/acky.app
```

## 更新

应用自动检查新版本，下载好后点「重启更新」。日常更新只下载变化的代码和界面层；Electron 等基础层没变就不会重复下载。新版本启动失败时会恢复上一版。

DMG 和固定名称 ZIP 只在首次安装时使用，之后自动小包更新，不必每版重新安装。

## 数据在哪

- 工作区、知识库和任务数据保存在云端，桌面端通过本机代理访问并保留本地缓存。
- 设备与节点凭据保存在应用数据目录的本地加密文件中，可在个人设置中吊销设备。
- 个人会话原文正本保存在运行它的节点本机磁盘上。
- 日志在 `~/Library/Logs/acky`。

## 卸载

退出 arcky，删掉「应用程序」里的 acky.app。要连本机数据一起删，再删 `~/Library/Application Support/acky`；这不会删除云端数据，也不会替你吊销其他设备。
