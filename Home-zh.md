**语言：** [English](Home) | **简体中文**

# CommonJS 中文 Wiki

欢迎查阅 **CommonJS** 官方文档。CommonJS 是面向 KubeJS 7 的公共脚本与跨端开发附属模组，提供 `kubejs/common_scripts/` 三端共享目录、增强文件头指令、单文件分端代码块、真实网络同步的托管数组/对象、服务端同步配置与带限流的轻量 RPC 通道。

## 文档导航

- **[文件头指令与单文件分端块](Header-Directives-zh)** — `kubejs/common_scripts/` 加载顺序、`// only:`、`// exclude:`、`// dist:`、`// conflicts:`、`// requires: !mod`、`// priority_*`、`// order:` 及 `Common.onStartup` / `onServer` / `onClient`。
- **[同步数组、同步对象与按玩家同步](Synced-Containers-zh)** — `SyncArray`、`SyncObject`、`SyncValue`、`SyncPlayerArray`、`SyncPlayerObject`、`{ persist: true }`、`{ keepOnReload: true }`、嵌套脏追踪与 `onChange` 回调。
- **[同步配置、跨端 RPC 与调试命令](Config-Net-and-Commands-zh)** — `CommonConfig`、`CommonNet`、服务端限流以及 `/commonjs` 全部命令。

## 快速示例

将以下脚本放入 `kubejs/common_scripts/star_blade.js`：

```js
// priority: 10
// requires: kubejs, !conflicting_mod

const ITEMS = [
    { id: 'kubejs:star_blade', atk: 12, name: '星辰之刃' }
]

const worldPhase = SyncObject('world_phase', {
    stage: 1,
    unlocked: ['overworld']
}, { persist: true })

const packCfg = CommonConfig.define('pack_rules', {
    damageScale: 1.5,
    bannerText: '第一赛季'
})

Common.onStartup(() => {
    StartupEvents.registry('item', event => {
        for (const item of ITEMS) {
            event.create(item.id, 'sword')
                .attackDamageBaseline(item.atk)
                .displayName(item.name)
        }
    })
})

Common.onServer(() => {
    ServerEvents.recipes(event => {
        event.shapeless('kubejs:star_blade', ['minecraft:iron_sword', 'minecraft:nether_star'])
    })
})

Common.onClient(() => {
    ItemEvents.modifyTooltips(event => {
        event.add('kubejs:star_blade', Text.gold(`${packCfg.bannerText} | 阶段 ${worldPhase.stage}`))
    })
})
```
