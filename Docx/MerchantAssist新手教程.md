# MerchantAssist 新手教程

MerchantAssist 用于双人游玩「深读商客奇谭」。队长和队员都需要完成下方配置。第一次运行请旁观一轮，确认进本、战斗及结算都能正常衔接。

## 安装和准备

1. 在国服卫月（Dalamud）中安装 MerchantAssist。两端使用同一版本。
2. 安装自动循环插件并开启 **主动攻击**。下方以 Rotation Solver Reborn（RSR）为例。
3. 双端都须安装 **vnavmesh（必须使用国际服原版）**。订阅地址见下表。

> [!IMPORTANT]
> **vnavmesh 必须使用国际服原版。** 使用其他版本可能导致副本流程卡住或首领机制走位异常。

| 插件 | 仓库地址 |
| --- | --- |
| MerchantAssist | `https://raw.githubusercontent.com/Angelways/DalamudPlugins/main/pluginmaster.json` |
| vnavmesh（国际服原版） | `https://puni.sh/api/repository/veyn` |

## 检查可能冲突的设置

> [!IMPORTANT]
> MerchantAssist 现已内置首领机制处理，无需安装 BossModReborn。
>
> 若已安装 BossModReborn，请在开始流程前将其 AI 模式改为 **OFF**，或直接停用该插件（包括 BossMod）。
>
> **队长和队员都请在启动前逐项检查。**
>
> - **关闭自动退出副本。** 检查所有插件，关闭其中的「自动退出副本」功能。
> - **关闭自动对话和确认。** 检查 TextAdvance、YesAlready、Daily Routines、OmniToolBox 等插件，关闭跳过对话和自动点击确认框的功能。
> - **关闭其他冲突功能。** 例如其他插件的原地复活、自动开箱、自动ROLL点等功能。
> - **关闭所有后台帧数限制。** 如果客户端需要限制帧数，请设为 **45 FPS 或更高**。帧数过低可能影响机制处理。

## 配置 Rotation Solver Reborn

在 RSR 打开「目标 → 配置」，按图设置 **Engage settings**，并确认已开启主动攻击。

![RSR 目标配置中的 Engage settings 选项](assets/merchantassist-tutorial/rsr-targeting.png)

在 RSR 左侧打开「副本 - 多变迷宫」，展开「任务配置」，开启 **Use Variant Rampart on cooldown**，让 RSR 在多变铁壁冷却结束后自动使用它。这个设置页面可能仅在进入多变迷宫后可见。

![RSR 多变迷宫任务配置中已开启 Use Variant Rampart on cooldown](assets/merchantassist-tutorial/rsr-variant-rampart.png)

在 RSR 打开「自动 → 自动切换」，关闭这个分组里的 **所有开关**，如图所示。

![RSR 自动切换分组中的所有开关均已关闭](assets/merchantassist-tutorial/rsr-auto-switch.png)

## 自动精制和自动修理

MerchantAssist 流程运行期间会阻止副本内的所有修理与魔晶石精制。完成副本并退出后，插件会在下一次申请参加副本前预留 **15 秒**。请在这段窗口期内完成修理和精制。

如需自动修理，可在自动修理功能中选择 NPC 维修。例如，在 Daily Routines（DR）的自动修理中开启「允许委托非玩家角色修理」和「优先委托非玩家角色修理」，然后在修理工 NPC 附近启动 MerchantAssist。

![DR 自动修理的两项维修 NPC 设置](assets/merchantassist-tutorial/dr-npc-repair.png)

## 首次打开和双人启动

1. 双方登录游戏，输入 `/massist`。如果插件要求绑定，按提示输入管理员发给当前角色的一次性绑定码。
2. 点击「打开 MerchantTrump」。如果出现首次使用提示，点击「打开新手教程」阅读本页，返回游戏后填写下方的教程密码。

   **教程密码：`1605`**

3. 密码正确后，用鼠标连续按住「长按确认 3 秒」，直到按钮上的进度条走完、弹窗关闭。升级前已完成教程的角色，在「重要更新」中输入「我已确认」，再连续长按确认 3 秒。
4. 组成两人小队，在特殊迷宫探索器设置所需的多变技能。双方在插件「流程」页选择与实际队伍身份一致的模式，并检查循环次数和战利品选项。
5. **队员先点「开始」，队长随后点「开始」**。需要回看教程时，可点击主页面的「打开新手教程」。

## 实验性玩法（可能提高效率）

「摔炮」是可选的实验性打法。可让一位玩家选择开场无资源要求且爆发高的职业，例如龙骑士，不带治疗技能，只带挑衅和精神标。角色死亡后依靠插件的原地复活，再次打出 120 秒循环中的高威力技能。首次使用建议先用常规配置跑通流程，再单独尝试。
