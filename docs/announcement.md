# 发布文案

> 说明：这是发布用文案草稿，不参与插件运行。示例数据仅用于演示。

## 中文长版

**标题：删一个 DSH 会话之前，先看清会删掉什么 —— dsh-session-delete-row**

DSH 的会话列表里，现在有一个方式可以真正「删干净」一条会话了。

在侧边栏悬停会话行，点行尾的垃圾桶按钮，确认框会先告诉你：

- 会一起删掉多少个子智能体会话
- 本地日志有多大
- 会话是否仍打开 / 正在运行
- 将停止哪些工作：当前这一轮对话、子代理、后台任务、定时任务

你确认之后才真正执行删除：会话本体、子智能体会话、日志目录、投影缓存和工作区记账一起清理。普通 fork 不会被误删。

安全设计：运行中的会话先尝试停止（最多等 8 秒），停不下来就中止整次删除、不改任何数据；主日志删除失败会回滚；有残留会明确告诉你「已删除，但有 N 项未能清理」。只有 owner 凭据的请求能调用这两条路由。

安装：

```
plugin_manager install_bundle github:meowOmeow101/dsh-session-delete-row
```

兼容 DSH 0.2+，已适配 0.3.0-rc.2。注意：删除不可恢复，没有回收站。

仓库：https://github.com/meowOmeow101/dsh-session-delete-row
Release：https://github.com/meowOmeow101/dsh-session-delete-row/releases/tag/v1.0.1

## English version

**Title: dsh-session-delete-row — a DSH sidebar delete button that shows what will be removed**

dsh-session-delete-row adds a trash button to each session row in the DSH Web sidebar. Before anything is removed, the confirmation dialog previews how many subagent sessions will be deleted, the local log size, whether the session is open or running, and the work that will be stopped (current turn, subagents, background jobs, scheduled tasks).

After you confirm, it removes the session, its subagent sessions, log directories, projection caches and workspace bookkeeping. Regular forks are not touched. Running work is stopped first (up to 8 seconds); if it cannot be stopped, the whole deletion is cancelled without changing any data. Failures roll back; leftover cleanup items are reported explicitly. Requests are owner-only.

Install: `plugin_manager install_bundle github:meowOmeow101/dsh-session-delete-row`

Compatible with DSH 0.2+, adapted for 0.3.0-rc.2. Deletion is permanent — there is no recycle bin.

## 短版（一句话）

DSH 侧边栏会话行尾多了一个垃圾桶：先预览子智能体会话数、日志大小和要停止的工作，再永久删除——普通 fork 不会误删。`plugin_manager install_bundle github:meowOmeow101/dsh-session-delete-row`
