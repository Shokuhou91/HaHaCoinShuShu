# 鼠鼠 (Shushu) — Minecraft 26.3 Fabric

添加一只被动、可繁殖的松鼠生物「鼠鼠」，模型与动画来自绑骨的 GLB（BlendLib 渲染）。

> 本说明对应 Minecraft 26.3；Minecraft 1.21.11 版本见 `README-1.21.11.md` / `shushu-1.0.0+1.21.11.jar`。

## 内容
- 生物 `shushu:shushu`（显示名：鼠鼠 / Shushu）
  - 体型 1.5 格高：`units_per_block: 0.6666667`（模型 1.0 单位 → 1.5 格）；碰撞箱 0.6 × 1.4 格，eyeHeight 1.0（贴合模型实际身体宽度 ~0.59 格）
  - 10 点生命，被动，受击会逃跑
  - 任意群系、任意固体方块表面白天自然生成（权重 4，1–3 只一群；原权重 10），也有刷怪蛋
  - 可繁殖：喂食「哈哈币」进入繁殖模式并跟随手持哈哈币的玩家
  - 死亡必掉 5 个「哈哈币」
  - 自定义音效：待机随机播 `entity.shushu.ambient`（4 条变体）、受伤播 `entity.shushu.hurt`（2 条）、死亡播 `entity.shushu.death`，含中英文双语字幕
- 模型：`assets/shushu/models3d/shushu.glb`（9 个动画 clip：Idle 4s、Walk 1s、Run 0.667s、Hurt 0.417s、Death 0.833s、Eat 1s、Talk 1s、Wave 0.667s、Jump 0.667s，由 Blender 脚本生成）；两轮减面：32,235 面 → 7,090 面（22%）→ **2,255 三角面 / 2,827 导出顶点**（7%，Blender Decimate Collapse）；减面后按 UV 接缝重展新图集（Smart UV Project）并用 BVH 最近点投影把原 2048² 贴图重烘焙到新 UV（`scripts/bake_proj_blender.py` + `bake_proj_texture.py`），避免直接减面造成的贴图错位/破面；每顶点骨骼影响截断为前 2 根（4,614 次/帧，原 15,958）；贴图 1024² 烘焙图集（37% 有效覆盖）；材质 cutout 双面 → **opaque 单面**（SOLID 层）
- 动画（优先级从高到低，全部由客户端选择器判定）：
  - 死亡 → `Death`（单次 0.833s 仰面倒地，保持末帧至实体约 1.0s 后移除）
  - 受击 → `Hurt`（单次，优先约 0.4s）
  - 喂食 → `Eat`（手持哈哈币右键喂食后播放 1 个循环；服务端同步 `DATA_EATING` 标志）
  - 起跳 → `Jump`（离地且上升时，单次 0.667s）
  - 玩家 5 格内手持哈哈币且站着 → `Wave`（招手讨食）
  - 站着时每约 12 秒随机说 1.2 秒 → `Talk`
  - 水平速度 > 0.084 格/tick → `Run`；> 0.02 → `Walk`；否则 `Idle`
- 物品
  - `shushu:haha_coin` 哈哈币：可食用，恢复 10 点饥饿值（5 点饱和度，1.6 秒进食）；也是鼠鼠的繁殖食物；贴图由用户提供的银色硬币图（prop8.webp）转为 64×64 PNG
  - `shushu:shushu_spawn_egg` 鼠鼠刷怪蛋

## 安装（玩家）
把 `dist/shushu-1.0.0.jar` 放入 `mods/`，同时需要：
- Minecraft 26.3 + Fabric Loader ≥ 0.20.1
- Fabric API 0.170.0+26.3（或更新的 26.3 版本）
- BlendLib 已内嵌在 jar 中，无需单独安装

## 开发
- 需要 JDK 25+；Gradle 9.9.4 由 wrapper 管理
- 构建：`./gradlew build` → `build/libs/shushu-1.0.0.jar`
- 开发客户端：`./gradlew runClient`
- BlendLib 以本地 Maven 仓库 `repo/` 提供，并在 `build.gradle` 里 `include` 嵌套进成品 jar
- BlendLib 调试日志：`blendlib-logging.properties`（runClient 已配置开启）
- 资产脚本在 `../squirrel/scripts/`：`build_anim.py`（Idle/Walk）、`export_glb.py`（导出 GLB+PNG）、`process_glb.py`（修正严格模式缩放并移出缩放通道）、`make_coin.py` / `make_egg.py`（物品贴图）

## 已知限制
- 幼体与成体同体型：BlendLib 暂无每实体缩放接口，模型不会随年龄缩小，因此碰撞箱也用 `getAgeScale()=1.0` 保持与外观一致（原版幼体会减半）
- 暂无 Attack 动画；所有动作均为程序化关键帧，Talk 为无状态定时触发
- 无自定义脚步声 / 攻击音效（目前只有 ambient / hurt / death 三类），行走速度与移动速度未做滑步对齐

## 自定义音效
素材由用户提供（`C:/Users/xcj/Desktop/soundtrack`，原文件是 Ogg FLAC，Minecraft 不支持），经 `squirrel/scripts/make_sounds.py` 转为单声道 44.1kHz Ogg Vorbis 并峰值归一到 −1 dBFS：
- ambient1–4.ogg（5.01 / 1.28 / 1.62 / 2.82 s）→ `entity.shushu.ambient`
- hurt1–2.ogg（0.92 / 1.22 s）→ `entity.shushu.hurt`
- death.ogg（2.84 s）→ `entity.shushu.death`

## 已知第三方问题与规避（BlendLib 1.0.0-beta.4+26.3）
- 退出世界/关闭游戏时 BlendLib 在实体卸载清理里用活迭代器遍历 HashMap 并删除元素，会抛 `ConcurrentModificationException`（"Game shutdown" 崩溃报告），只要世界里渲染过鼠鼠就会触发。
- 本 mod 通过两个客户端 Mixin 规避（不改动内嵌的 BlendLib jar）：
  - `com.shushu.client.mixin.ClientAnimationInstanceRegistryMixin`：把 `removeMatching` 改为先拷贝 key 快照再逐个移除。
  - `com.shushu.client.mixin.SkinnedAnimationRuntimeMixin`：把 `onEntityUnload` 的 clocks 清理改为快照遍历。
- 若日后升级到修复了该问题的 BlendLib 版本，可移除这两个 Mixin。
