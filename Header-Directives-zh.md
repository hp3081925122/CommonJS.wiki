**语言：** [English](Header-Directives) | **简体中文**

# 文件头指令与单文件分端块

## `kubejs/common_scripts/` 加载顺序

`kubejs/common_scripts/` 目录下的每个 `.js` 脚本会自动在 `startup`、`server`、`client` 三个环境中分别加载，默认执行顺序为：

1. `common_scripts`（默认 `// order: before`）—— **先于**原生 `startup_scripts` / `server_scripts` / `client_scripts` 执行；
2. 原生 `startup_scripts` / `server_scripts` / `client_scripts`；
3. `common_scripts_after`（声明了 `// order: after` 的文件）—— **后于**原生脚本执行。

## 增强文件头指令

以下所有指令在 **`common_scripts/` 以及原生三目录** 中均可使用，写在文件顶部代码之前即可：

| 指令 | 写法示例 | 说明 |
|---|---|---|
| `only`（别名 `sides` / `side`） | `// only: server` 或 `// only: server, client` | 仅在指定脚本端（`startup` / `server` / `client`）加载，支持逗号列表或多行累加。 |
| `exclude`（别名 `except` / `not`） | `// exclude: startup` | 不在指定脚本端加载。 |
| `dist`（别名 `physical`） | `// dist: client` / `// dist: dedicated_server` | 按物理运行端过滤，用于区分客户端/单人集成服与专用服务端。 |
| `conflicts`（别名 `conflict` / `without`） | `// conflicts: create, mekanism` | 当列出的模组均**未安装**时才加载。 |
| `requires`（别名 `require`） | `// requires: kubejs, !create` | 在 KubeJS 原生 `requires` 基础上支持逗号多值列表与 `!modid` 取反。 |
| `priority_startup` / `priority_server` / `priority_client` | `// priority_server: 50` | 针对单个脚本端覆写优先级（数值越大越先执行）。 |
| `order` | `// order: before` / `// order: after` | 控制 `common_scripts` 文件位于原生目录之前（默认）还是之后。 |

## `Common` 环境绑定

三端脚本均可直接访问全局对象 `Common`：

| 成员 | 类型 | 说明 |
|---|---|---|
| `Common.side` | `'startup' \| 'server' \| 'client'` | 当前脚本端名称 |
| `Common.isStartup` | `boolean` | 当前是否为 `startup` 端 |
| `Common.isServer` | `boolean` | 当前是否为 `server` 端 |
| `Common.isClient` | `boolean` | 当前是否为 `client` 端 |
| `Common.isDedicatedServer` | `boolean` | 当前物理进程是否为专用服务端 |
| `Common.isPhysicalClient` | `boolean` | 当前物理进程是否为客户端（含单人集成服） |
| `Common.onStartup(fn)` | `void` | 仅在 `startup` 端立即执行 `fn()` |
| `Common.onServer(fn)` | `void` | 仅在 `server` 端立即执行 `fn()` |
| `Common.onClient(fn)` | `void` | 仅在 `client` 端立即执行 `fn()` |
| `Common.onSide(sideOrList, fn)` | `void` | 当当前端匹配单个端名或端名数组时执行 `fn()` |
| `Common.onDedicatedServer(fn)` | `void` | 仅在物理专用服务端执行 |
| `Common.onPhysicalClient(fn)` | `void` | 仅在物理客户端执行 |
