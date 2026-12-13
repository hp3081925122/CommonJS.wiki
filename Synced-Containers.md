**Language:** **English** | [简体中文](Synced-Containers-zh)

# Synced Arrays, Objects & Player Data

Use normal JS `const arr = []` / `const obj = {}` for ordinary local data. Use **CommonJS synced containers** when server-side mutations should automatically replicate to clients across both singleplayer and multiplayer.

## Constructors & Options

- `SyncArray(key, initialArray?, options?)` / `CommonSync.array(...)`
- `SyncObject(key, initialObject?, options?)` / `CommonSync.object(...)`
- `SyncValue(key, initialValue?, options?)` / `CommonSync.value(...)`
- `SyncPlayerArray(key, initialArray?, options?)` / `CommonSync.playerArray(...)`
- `SyncPlayerObject(key, initialObject?, options?)` / `CommonSync.playerObject(...)`
- `SyncPlayerValue(key, initialValue?, options?)` / `CommonSync.playerValue(...)`

Options (`options`):
- `persist` (`boolean`, default `false`): Saves global containers to world `SavedData` (`commonjs_sync_data`) and player containers to player persistent NBT (`commonjs_sync`, preserved across death/respawn).
- `keepOnReload` (`boolean`, default `false`): When `persist` is `false`, keeps runtime values across `/reload` instead of resetting to defaults.

## `SyncArray` Example

```js
const bosses = SyncArray('defeated_bosses', ['minecraft:ender_dragon'], { persist: true })

Common.onServer(() => {
    // Mutate like a regular JS array — batched and synced at tick end
    bosses.push('minecraft:wither')
    bosses[0] = 'minecraft:warden'
    bosses.splice(1, 1)
})

Common.onClient(() => {
    // Live read-only mirror on client
    for (const id of bosses) {
        console.log(id)
    }
    const unsub = bosses.onChange((snapshot, key) => {
        console.log(`Updated ${key}:`, snapshot)
    })
})
```

Supported methods: `push`, `pop`, `shift`, `unshift`, `splice`, `set`, `clear`, `replaceAll`, `includes`, `indexOf`, `lastIndexOf`, `forEach`, `map`, `filter`, `find`, `some`, `every`, `slice`, `join`, `toArray`, `toJSON`, `onChange`.

## `SyncObject` Example

Control methods use a `$` prefix so they never collide with your own data keys (functional helpers are also available under `CommonSync.onChange/assign/replace/clear`). Nested objects and arrays are tracked automatically:

```js
const state = SyncObject('world_state', {
    phase: 1,
    buffs: { damage: 1.0 },
    tags: ['normal']
})

Common.onServer(() => {
    state.phase = 2
    state.buffs.damage = 1.75       // Nested mutation automatically syncs!
    state.tags.push('hardmode')     // Nested array push automatically syncs!
    state.$assign({ phase: 3 })
})

Common.onClient(() => {
    state.$onChange((snapshot, key) => {
        console.log('New phase:', snapshot.phase, 'damage:', snapshot.buffs.damage)
    })
})
```

## Per-Player Sync (`SyncPlayerArray` / `SyncPlayerObject`)

Each player's data is synced **only to that player's client**:

```js
const skills = SyncPlayerArray('unlocked_skills', [], { persist: true })
const stats = SyncPlayerObject('rpg_stats', { level: 1, meta: { rank: 'bronze' } }, { persist: true })

Common.onServer(() => {
    PlayerEvents.loggedIn(event => {
        const list = skills.of(event.player)
        if (!list.includes('starter')) list.push('starter')
        stats.of(event.player).meta.rank = 'silver'
    })
})

Common.onClient(() => {
    // Always reads the local client player's synced mirror
    console.log(skills.local.includes('starter'), stats.local.level)
    stats.onLocalChange(data => {
        console.log('My new rank:', data.meta.rank)
    })
})
```

## Supported Types & Authority Rules

- **Supported values**: `null`, `boolean`, `number`, `string`, nested arrays/objects, `ItemStack`, `BlockPos`, `ResourceLocation`, and `CompoundTag`.
- **Rejected values**: JS functions/closures, `Entity`, `Level`, `BlockEntity`, `MinecraftServer`, `NaN`/`Infinity`, and circular references.
- **Server-authoritative**: Writes are allowed only on `server`; writes on `client` or `startup` throw a catchable JS `TypeError`. Client mirrors automatically reset on logout.
