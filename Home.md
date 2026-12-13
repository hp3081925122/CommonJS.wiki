**Language:** **English** | [简体中文](Home-zh)

# CommonJS Wiki

Welcome to the official documentation for **CommonJS**, a KubeJS 7 addon that brings a shared `kubejs/common_scripts/` directory, enhanced file header directives, single-file multi-side code blocks, real network-synced arrays and objects, synced server configs, and lightweight RPC channels.

## Pages

- **[Header Directives & Common Blocks](Header-Directives)** — `kubejs/common_scripts/` load order, `// only:`, `// exclude:`, `// dist:`, `// conflicts:`, `// requires: !mod`, `// priority_*`, `// order:`, and `Common.onStartup` / `onServer` / `onClient`.
- **[Synced Arrays, Objects & Player Data](Synced-Containers)** — `SyncArray`, `SyncObject`, `SyncValue`, `SyncPlayerArray`, `SyncPlayerObject`, `{ persist: true }`, `{ keepOnReload: true }`, nested mutation tracking, and `onChange` callbacks.
- **[Synced Configs, RPC & Commands](Config-Net-and-Commands)** — `CommonConfig`, `CommonNet`, rate limiting, and `/commonjs` commands.

## Quick Example

Put this file in `kubejs/common_scripts/star_blade.js`:

```js
// priority: 10
// requires: kubejs, !conflicting_mod

const ITEMS = [
    { id: 'kubejs:star_blade', atk: 12, name: 'Star Blade' }
]

const worldPhase = SyncObject('world_phase', {
    stage: 1,
    unlocked: ['overworld']
}, { persist: true })

const packCfg = CommonConfig.define('pack_rules', {
    damageScale: 1.5,
    bannerText: 'Season 1'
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
        event.add('kubejs:star_blade', Text.gold(`${packCfg.bannerText} | Stage ${worldPhase.stage}`))
    })
})
```
