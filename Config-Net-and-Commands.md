**Language:** **English** | [简体中文](Config-Net-and-Commands-zh)

# Synced Configs, RPC & Commands

## Synced Shared Configs (`CommonConfig`)

Define a pack config once in `common_scripts`; CommonJS creates and auto-fills `config/commonjs/<name>.json` on disk and replicates the server's values to all clients on login and reload:

```js
const packCfg = CommonConfig.define('difficulty', {
    bossHpMultiplier: 1.5,
    enableHardMode: true,
    label: 'Season 1'
})

// Read anywhere on startup / server / client (read-only view):
console.log(packCfg.bossHpMultiplier)

Common.onClient(() => {
    packCfg.$onChange(cfg => {
        console.log('Server updated config:', cfg.bossHpMultiplier)
    })
})
```

Helpers: `packCfg.$toObject()`, `packCfg.$reload()` (server only), `packCfg.$onChange(fn)`, `packCfg.$name`, `packCfg.$path`, `CommonConfig.get(name)`, `CommonConfig.reloadAll()`.

## Lightweight Cross-Side RPC (`CommonNet`)

Declare a channel once in `common_scripts` to send arbitrary serializable payloads (primitives, arrays, objects, `ItemStack`, `BlockPos`, `ResourceLocation`, `CompoundTag`) between client and server without manual channel strings or NBT packing:

```js
const skillNet = CommonNet.channel('cast_skill', {
    rateLimitPerSecond: 10 // Per-player C2S rate limit on server (default 20; 0 disables)
})

Common.onServer(() => {
    skillNet.onServer((player, data) => {
        player.tell(`Cast ${data.skillId}`)
        skillNet.sendTo(player, { ok: true, cooldown: 60 })
    })
})

Common.onClient(() => {
    skillNet.sendToServer({ skillId: 'fireball' })
    skillNet.onClient(data => {
        console.log('Cooldown:', data.cooldown)
    })
})
```

Server dispatch helpers: `sendTo(player, data)`, `sendToAll(data)`, `sendToDimension(serverLevel, data)`, `sendToTracking(entity, data)`.

## Commands

| Command | Permission | Description |
|---|---|---|
| `/commonjs reload` | OP (`2`) | Reloads all `CommonConfig` JSON files, reloads server scripts, pushes fresh sync snapshots, and triggers client script reload (`KubeJSClient.reloadClientScripts`) on all online clients. |
| `/commonjs dump [key]` | OP (`2`) | Displays registered `CommonSync` containers, scope, kind, persistence flag, and live value summaries. |
| `/commonjs list` | OP (`2`) | Lists loaded and skipped `common_scripts` files per script side with `order`, `priority`, and skip reasons. |
| `/commonjs_client reload` | Client | Reloads client-side `common_scripts`, `client_scripts`, and `ItemEvents.modifyTooltips`. |
