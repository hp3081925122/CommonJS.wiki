**语言：** [English](Synced-Containers) | **简体中文**

# 同步数组、同步对象与按玩家同步

不需要跨端同步的普通数据继续使用原生 `const arr = []` / `const obj = {}` 即可；需要**服务端修改后自动同步给客户端**（单人与多人联机表现完全一致）的数据，使用 CommonJS 托管同步容器。

## 声明方式与选项

- 全服共享：`SyncArray(key, initial?, options?)`、`SyncObject(key, initial?, options?)`、`SyncValue(key, initial?, options?)`（同 `CommonSync.array` / `object` / `value`）
- 按玩家隔离：`SyncPlayerArray(key, initial?, options?)`、`SyncPlayerObject(key, initial?, options?)`、`SyncPlayerValue(key, initial?, options?)`

`options` 选项：
- `persist`（`boolean`，默认 `false`）：为 `true` 时，全服容器自动落盘到世界 `SavedData`（`commonjs_sync_data`），玩家容器自动落盘到玩家持久 NBT（`commonjs_sync`，死亡重生自动保留）。
- `keepOnReload`（`boolean`，默认 `false`）：当 `persist: false` 时，执行 `/reload` 或 `/commonjs reload` 是否保留当前内存态。

## `SyncArray` 同步数组

```js
const bosses = SyncArray('defeated_bosses', ['minecraft:ender_dragon'], { persist: true })

Common.onServer(() => {
    // 像普通数组一样修改，同 tick 结束时自动合并发包同步
    bosses.push('minecraft:wither')
    bosses[0] = 'minecraft:warden'
    bosses.splice(1, 1)
})

Common.onClient(() => {
    // 客户端为实时只读镜像，支持下标、length 与 for...of
    for (const id of bosses) {
        console.log(id)
    }
    const unsub = bosses.onChange((snapshot, key) => {
        console.log(`同步更新 ${key}:`, snapshot)
    })
})
```

支持方法：`push`、`pop`、`shift`、`unshift`、`splice`、`set`、`clear`、`replaceAll`、`includes`（支持 `ItemStack` 组件级判等）、`indexOf`、`lastIndexOf`、`forEach`、`map`、`filter`、`find`、`some`、`every`、`slice`、`join`、`toArray`、`toJSON`、`onChange`。

## `SyncObject` 同步对象

控制方法统一采用 `$` 前缀防止与你的数据字段重名（也可使用 `CommonSync.onChange` / `assign` / `replace` / `clear` 函数式调用）；修改任意深度的嵌套对象或嵌套数组都会自动标脏并同步：

```js
const state = SyncObject('world_state', {
    phase: 1,
    buffs: { damage: 1.0 },
    tags: ['normal']
})

Common.onServer(() => {
    state.phase = 2
    state.buffs.damage = 1.75       // 修改嵌套对象自动触发同步
    state.tags.push('hardmode')     // 修改嵌套数组自动触发同步
    state.$assign({ phase: 3 })
})

Common.onClient(() => {
    state.$onChange((snapshot, key) => {
        console.log('最新阶段:', snapshot.phase, '倍率:', snapshot.buffs.damage)
    })
})
```

## 按玩家隔离同步（`SyncPlayerArray` / `SyncPlayerObject`）

每个玩家的数据**只会同步给该玩家自己的客户端**，不会泄露给其他玩家：

```js
const skills = SyncPlayerArray('unlocked_skills', [], { persist: true })
const stats = SyncPlayerObject('rpg_stats', { level: 1, meta: { rank: 'bronze' } }, { persist: true })

Common.onServer(() => {
    PlayerEvents.loggedIn(event => {
        let list = skills.of(event.player)
        if (!list.includes('starter')) list.push('starter')
        stats.of(event.player).meta.rank = 'silver'
    })
})

Common.onClient(() => {
    // 客户端直接读取本地玩家镜像，无需传入 player
    console.log(skills.local.includes('starter'), stats.local.level)
    stats.onLocalChange(data => {
        console.log('我的新段位:', data.meta.rank)
    })
})
```

## 支持类型与权限边界

- **支持同步的类型**：`null`、`boolean`、`number`、`string`、嵌套数组/纯对象、`ItemStack`、`BlockPos`、`ResourceLocation`、`CompoundTag`。
- **禁止放入的类型**：JS 函数/闭包、`Entity`、`Level`、`BlockEntity`、`MinecraftServer`、`NaN`/`Infinity` 以及循环引用。
- **服务端权威**：仅允许在 `server` 端写入；在 `client` 或 `startup` 端尝试写入会抛出可由 JS `try/catch` 捕获的 `TypeError`。客户端退出世界时会自动清空本地镜像防止串存档。
