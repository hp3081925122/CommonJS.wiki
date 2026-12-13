**语言：** [English](Config-Net-and-Commands) | **简体中文**

# 同步配置、跨端 RPC 与调试命令

## 服务端同步共享配置（`CommonConfig`）

在 `common_scripts` 中一处声明默认配置，CommonJS 会自动在 `config/commonjs/<name>.json` 生成文件并补全缺失默认键；玩家进服或执行重载时，自动将服务端权威配置同步至客户端：

```js
const packCfg = CommonConfig.define('difficulty', {
    bossHpMultiplier: 1.5,
    enableHardMode: true,
    label: '第一赛季'
})

// 三端统一只读读取：
console.log(packCfg.bossHpMultiplier)

Common.onClient(() => {
    packCfg.$onChange(cfg => {
        console.log('服务端同步了最新配置:', cfg.bossHpMultiplier)
    })
})
```

辅助接口：`packCfg.$toObject()`、`packCfg.$reload()`（仅服务端）、`packCfg.$onChange(fn)`、`packCfg.$name`、`packCfg.$path`、`CommonConfig.get(name)`、`CommonConfig.reloadAll()`。

## 轻量跨端 RPC（`CommonNet`）

在 `common_scripts` 中声明一次通道名即可双向收发任意可序列化数据（基础类型、数组、对象、`ItemStack`、`BlockPos`、`ResourceLocation`、`CompoundTag`），无需手工拼装 NBT 或在双端手写字符串频道名：

```js
const skillNet = CommonNet.channel('cast_skill', {
    rateLimitPerSecond: 10 // 服务端每玩家每秒 C2S 限流（默认 20；设为 0 关闭）
})

Common.onServer(() => {
    skillNet.onServer((player, data) => {
        player.tell(`施放技能: ${data.skillId}`)
        skillNet.sendTo(player, { ok: true, cooldown: 60 })
    })
})

Common.onClient(() => {
    skillNet.sendToServer({ skillId: 'fireball' })
    skillNet.onClient(data => {
        console.log('技能冷却:', data.cooldown)
    })
})
```

服务端发包方法：`sendTo(player, data)`、`sendToAll(data)`、`sendToDimension(serverLevel, data)`、`sendToTracking(entity, data)`。

## 调试与联动重载命令

| 命令 | 权限 | 说明 |
|---|---|---|
| `/commonjs reload` | OP（`2`） | 重载全部 `CommonConfig` JSON 文件、重载服务端脚本、推送最新同步快照并联动刷新所有在线客户端脚本与 Tooltip。 |
| `/commonjs dump [key]` | OP（`2`） | 查看已注册的全部（或指定）`CommonSync` 容器作用域、类型、持久化状态与当前值摘要。 |
| `/commonjs list` | OP（`2`） | 列出 `startup` / `server` / `client` 三端已加载与被文件头指令跳过的 `common_scripts` 清单、阶段与优先级。 |
| `/commonjs_client reload` | 客户端本地 | 重新加载客户端 `common_scripts`、`client_scripts` 与 `ItemEvents.modifyTooltips`。 |
