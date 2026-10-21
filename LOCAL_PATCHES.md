# CE 7.4 本地补丁分支

本分支基于官方 `v1.6.7.4.0`（`979aed6f0dfe8d73775f0ef687445c6350bb120b`）。
目标仍为 RimWorld 1.6 / .NET Framework 4.8；在 Waylith 下运行依赖游戏的兼容层，
不等同于 `1.7-Test` 的原生 .NET 10 移植。

## 保留的六项改动

| 改动 | 原提交 | 主要文件 |
|---|---|---|
| 建筑碎片不得命中产生它的建筑；来源引用随弹丸保存 | `b3ca0fa99` | `CompFragments.cs`、`ProjectileCE.cs`、`Harmony_DamageWorker.cs` |
| 普通 `Tool` 进入 CE 内部穿透分支时处理缺失的 `ToolCE` / capacities | `20871136e` | `Verb_MeleeAttackCE.cs` |
| Pigeon 的 ToolCE、Birdlike 体型与近战属性，以及条件加载入口 | `c6f58240a` | `ModPatches/Pigeon/`、`LoadFolders.xml` |
| 自动脚架模式下仍允许手动要求展开 | `df130863b` | `BipodComp.cs` |
| 未注册的第三方炮塔没有弹药组件时不进入 CE 装填路径 | `0456aecb6` | `Compatibility/TurretRegistry.cs` |
| 抬高目标的身体高度带相对于脚底计算，而非将绝对顶高直接乘比例 | `8add79447` | `CollisionVertical.cs` |

原始提交来源记录在各次 cherry-pick 的提交消息中。
碎片接口同时保留官方 11 参数与旧本地 12 参数签名；可选参数只属于 11 参数入口，避免重载歧义。

## 明确不带入

- `CompTend` 的 TendSelf / TendPatient 预约保护。
- `AmmoThing.TickInterval` 的空闲快路径。
- `StatPart_NaturalArmorDurability` 中删除无用 Pawn 强转的改动。
- 已撤回的 GenRadial Error → Warning 降级。
- 旧实验中的炮塔背包弹药搜索与提前 `TryDrop` 逻辑。

上游已经包含 IsHunkering 空作业保护及 #4732 / #4733 飞行碰撞修复，不再重放。
上述未带入的源码应与官方 7.4 相同，而不是从旧混合版逐项反向修改。

## 构建与验证

```text
dotnet build Source/CombatExtended.sln -c Release
dotnet test Source/Tests/Tests.csproj -c Release --no-build
```

解决方案同时构建核心与九个条件兼容程序集。现有结构测试只检查 LoadFolders 的目录与路径，
不证明战斗、Harmony 接线或游戏内读档已经通过。

运行时验证还需覆盖来源碎片排除和保存、普通近战 Tool、未知炮塔装填、脚架意图、
抬高目标的身体分区，以及 Pigeon XML 的实际应用。不得为了离线验证改写真实配置或存档。

## 准备部署

- 使用完整、干净的发布目录，不把新核心 DLL 单独盖在旧混合版之上。
- 内容只从本分支的受控发布目录导出，程序集使用同次构建的核心与九个兼容 DLL。
- 按官方发布流程排除 `CombatExtendedLoader.dll`；它只是源码未编译提示器。
- 不带 `Source/`、代理指令、日志、配置、存档、备份 DLL 或历史构建产物。
- MSBuild 的 `PsyBlastersCompat.dll`、`VFESCompatibilty.dll` 在发布目录中分别采用官方包文件名
  `PsyblastersCompat.dll`、`VFESecurityCompat.dll`，每个兼容目录只放对应的单个新 DLL。
- 过穿、破墙、精英数值、体型、浮游单位与其他第三方兼容补丁仍是独立 Mod，必须单独复核。
- 若安装过 `CE_Fix_IsHunkering_NRE`，部署本分支时应停用该独立 Mod：本体已经有 IsHunkering
  修复，而它的第二项功能会重新启用本分支明确不带入的 TendSelf 预约保护。

构建、离线驱动和文件校验不能替代实际启动与战斗浅测。准备好的包不代表已经部署；
更换运行中的模组文件前应正常退出游戏，并保留完整旧目录作为回退。

## 更新后的复核

逐项检查上游是否已实现相同语义，再移除本地改动；不能仅凭 PR 状态或发布说明判定。
碎片来源保存键 `fragmentSource`、公开方法签名、近战判定以及兼容程序集的调用者属于复核边界。
