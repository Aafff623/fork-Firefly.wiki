# Sprite-Pets

本站前台默认是 **spritesheet 桌宠**，不是官方文档主推的 Live2D/Spine 看板娘。

| | 官方（`05-扩展功能/Live2D-Spine模型.md`） | 本站 |
|---|---|---|
| `pioConfig` Spine/Live2D | 主题能力；文档详述 | 通常 **`enable: false`** |
| 桌宠 | 无专章 | **`spritePetConfig.enable: true`** |

## 互斥规则

桌宠 · Spine · Live2D **最多开一个**。  
若多个 `enable=true`，运行时优先：**桌宠 → Spine → Live2D**。

## 配置入口

`src/config/petConfig.ts`（`spritePetConfig`）

| 键 | 含义（本站习惯） |
|---|---|
| `enable` | 总开关 |
| `defaultPetId` | 浏览态默认宠（如 Maid） |
| `postPetId` | 文章页固定宠（不随访客换皮覆盖） |
| `pickerEnabled` / `pickerPetIds` | 访客换皮列表 |
| `position` / `offset` / `postOffset` | 位置；文章页加大 right 躲开浮动钮 |
| `size` | 显示宽度 px |
| `responsive.hideOnMobilePost` | 窄屏文章页隐藏，避免挡正文 |

素材与许可：`public/pets/` · [`public/pets/README.md`](https://github.com/Aafff623/fork-Firefly/blob/master/public/pets/README.md)  
换皮/抓取说明：主仓 `docs/knowledge/codex-pet-picker.md`（若存在）。

## 想改回 Live2D/Spine？

1. 关 `spritePetConfig.enable`
2. 按官方 `Live2D-Spine模型.md` 配 `pioConfig` 与 `public/pio/`
3. 只开一种，本地验证 z-index 与移动端

## 官方文档怎么用

看板娘字段、模型路径、消息框 → 官方 Live2D 篇。  
本站日常维护 → 只动 `petConfig` + `public/pets/`。
