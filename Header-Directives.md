**Language:** **English** | [简体中文](Header-Directives-zh)

# Header Directives & Common Blocks

## `kubejs/common_scripts/` Execution Order

Every `.js` file in `kubejs/common_scripts/` is loaded into `startup`, `server`, and `client` script managers automatically:

1. `common_scripts` (default `// order: before`) — runs **before** native `startup_scripts` / `server_scripts` / `client_scripts`.
2. Native `startup_scripts` / `server_scripts` / `client_scripts`.
3. `common_scripts_after` (`// order: after`) — runs **after** native scripts.

## Enhanced File Header Directives

All directives below work in **`common_scripts/` as well as native `startup_scripts/`, `server_scripts/`, and `client_scripts/`**. Place them at the top of the file before any code:

| Directive | Example | Description |
|---|---|---|
| `only` (`sides`, `side`) | `// only: server` or `// only: server, client` | Load only in the listed script sides (`startup`, `server`, `client`). Supports comma lists or multiple lines. |
| `exclude` (`except`, `not`) | `// exclude: startup` | Skip loading in the listed script sides. |
| `dist` (`physical`) | `// dist: client` or `// dist: dedicated_server` | Filter by physical distribution (distinguishes singleplayer integrated server from dedicated servers). |
| `conflicts` (`conflict`, `without`) | `// conflicts: create, mekanism` | Load only when none of the listed mod IDs are installed. |
| `requires` (`require`) | `// requires: kubejs, !create` | Extends KubeJS `requires` with comma-separated lists and `!modid` negation. |
| `priority_startup` / `priority_server` / `priority_client` | `// priority_server: 50` | Override `priority` for a specific script side (higher runs first). |
| `order` | `// order: before` / `// order: after` | Controls whether a `common_scripts` file runs before or after native script directories. |

## `Common` Environment Binding

Available globally in all three script sides:

| Member | Type | Description |
|---|---|---|
| `Common.side` | `'startup' \| 'server' \| 'client'` | Current script environment name |
| `Common.isStartup` | `boolean` | `true` in `startup` scripts |
| `Common.isServer` | `boolean` | `true` in `server` scripts |
| `Common.isClient` | `boolean` | `true` in `client` scripts |
| `Common.isDedicatedServer` | `boolean` | `true` on a physical dedicated server |
| `Common.isPhysicalClient` | `boolean` | `true` on a physical client (including singleplayer integrated server) |
| `Common.onStartup(fn)` | `void` | Runs `fn()` immediately only in `startup` |
| `Common.onServer(fn)` | `void` | Runs `fn()` immediately only in `server` |
| `Common.onClient(fn)` | `void` | Runs `fn()` immediately only in `client` |
| `Common.onSide(sideOrList, fn)` | `void` | Runs `fn()` when `Common.side` matches the side or any side in the array |
| `Common.onDedicatedServer(fn)` | `void` | Runs `fn()` only on dedicated servers |
| `Common.onPhysicalClient(fn)` | `void` | Runs `fn()` only on physical clients |
