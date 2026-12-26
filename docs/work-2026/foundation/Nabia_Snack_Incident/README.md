# 娜比娅偷吃事件

## 故事背景

某日，在前往 ShaddockNH3 办公室的路上，重樱的神子大人**长门**意外地发现，一个塞壬人形「娜比娅」正鬼鬼祟祟地躲在角落里偷吃军粮！

「汝，竟敢在余之港区放肆！」

为了维护港区的和平（和食物！），长门决定亲自出手，给这个不懂礼数的闯入者一点教训！

你的任务，就是为长门大人编写战斗的核心逻辑，帮助她赶跑偷吃的娜比娅！

## 你的任务流程

1. 阅读本文档：先花几分钟了解战斗规则和你的任务。
2. 打开 `longmen_vs_nabiya.py`：这是主要需要编写代码的文件（`longmen_vs_nabiya_answer.py` 是参考答案，建议先独立完成，遇到卡点再对照）。
3. 写一个函数：从任务一 `display_status` 开始，一次只写一个。注意在文件顶部导入所需标准库模块（`random` 和 `time`）。
4. 运行代码检查：回到终端，在 `Nabia_Snack_Incident` 目录下运行 `python check_my_code.py`。检查器会使用多组数据验证函数行为。
5. 重复 3 和 4：如果测试通过，就去写下一个；如果失败，就根据提示修改代码，直到通过。
6. 完成基础函数之后，继续完成 `main_battle_loop` 任务，这是最复杂的一个函数。
7. 全部完成后，运行 `python start_the_battle.py`，欣赏长门大人与娜比娅的精彩对决吧！

## 战斗规则

- 这是一场 1v1 回合制对决，长门先手，HP 先归 0 者败；达到最大回合数（默认 `50` 回合）仍未分出胜负则判定为平局 `'draw'`。
- 长门：初始 HP `115`
- 娜比娅：初始 HP `105`
- 全自动，无需用户输入。

### 长门的回合行动选项

你的程序要替长门从下面三种行动中选择一个：

1. `'attack'`（炮击）：
   - 掷 3 个六面骰子，计算基础伤害。
   - 「BIG SEVEN」：如果掷出的基础点数达到 15 或以上（`>= 15`），本次炮击将触发暴击，伤害翻倍！

2. `'defend'`（威仪）：
   - 神子大人展现威仪，进入防御姿态。
   - 掷 2 个六面骰子获得「威仪值」，用于抵消娜比娅本回合的攻击伤害。
   - 效果只持续到本回合娜比娅行动结束（无论娜比娅攻击还是防御，本回合结束后都会清零长门的防御值）。

3. `'special'`（「四万神的守护」）：
   - 一次赌运气的强力攻击！
   - 有 45% 的几率成功，召唤守护之力，对娜比娅造成固定的 24 点基础伤害（同样受娜比娅防御值抵消）。
   - 有 55% 的几率失败（「唔…失手了…」），不造成任何伤害。

### 娜比娅的回合行动选项

你的程序要替娜比娅从下面两种行动中选择一个：

1. `'attack'`（反击）：
   - 掷 3 个六面骰子，计算基础伤害。
   - **特别注意**：娜比娅只是个来偷吃的小塞壬，她**没有**「BIG SEVEN」那样的暴击机制，无论点数多高，都不会触发双倍伤害。

2. `'defend'`（逃窜）：
   - 察觉到危险（HP <= 40）时，娜比娅会试图利用地形躲避。
   - 掷 2 个六面骰子获得「防御值」，用于抵消长门下一回合的攻击伤害。
   - 效果只持续到下一回合长门行动结束（无论长门是否发起攻击，长门回合结束后都会清零娜比娅的防御值）。

## 任务详解：你需要写的 12 个函数

> [!NOTE]
> 请严格遵守函数名、参数顺序、返回值类型与异常要求，`check_my_code.py` 会按这些约定进行自动化测试。

### 任务一：`display_status(character_name, current_hp, max_hp)`

- 功能：校验 `max_hp > 0`（不合法时抛出 `ValueError`），将显示的当前生命值限制在 `[0, max_hp]` 区间，然后打印角色状态。
- 输出格式：英文半角方括号，例如 `[长门]HP: 100 / 115`（对应 `[角色名]HP: 当前生命值 / 最大生命值`）。

### 任务二：`roll_dice(num_dice)`

- 功能：若 `num_dice < 0`，抛出 `ValueError`；否则使用 `while` 循环投掷 `num_dice` 个六面骰子，返回点数总和（`num_dice == 0` 时返回 `0`）。
- 如何使用随机数？
  - 在 `longmen_vs_nabiya.py` 顶部导入 `random`（完成 `main_battle_loop` 时还需导入 `time`）。
  - 每次掷骰调用 `random.randint(1, 6)`，不要在循环外一次性乘以数量。

### 任务三：`choose_nagato_action(nagato_hp, nabiya_hp)`

- 功能：用 `if / elif / else` 按优先级决定长门的行动：
  1. 若 `nagato_hp < 30`，优先返回 `'defend'`；
  2. 否则若 `nabiya_hp < 20`，返回 `'special'`；
  3. 否则返回 `'attack'`。

### 任务四：`calculate_attack_damage(num_dice)`

- 功能：调用 `roll_dice(num_dice)` 计算并返回攻击的基础伤害。

### 任务五：`calculate_defense_value(num_dice)`

- 功能：调用 `roll_dice(num_dice)` 计算并返回防御值。

### 任务六：`check_critical_hit(base_damage)`

- 功能：当 `base_damage >= 15`（`CRITICAL_HIT_THRESHOLD`）时返回 `True`，否则返回 `False`。

### 任务七：`nabiya_ai_action(nabiya_hp)`

- 功能：娜比娅 `nabiya_hp <= 40`（`NABIYA_DEFEND_HP_THRESHOLD`）时返回 `'defend'`，否则返回 `'attack'`。

### 任务八：`calculate_final_damage(base_damage, defense_bonus)`

- 功能：用防御值抵消基础伤害，返回 `max(0, base_damage - defense_bonus)`，保证最终伤害不会小于 0。
- 异常：若 `base_damage < 0` 或 `defense_bonus < 0`，抛出 `ValueError`。

### 任务九：`apply_damage(current_hp, base_damage, defense_bonus=0)`

- 功能：调用 `calculate_final_damage(base_damage, defense_bonus)` 计算最终伤害后从 `current_hp` 中扣除，并返回剩余生命值（最低为 `0`，不能变成负数）。

### 任务十：`is_battle_over(nagato_hp, nabiya_hp)`

- 功能：只要任意一方 HP 小于等于 0，就返回 `True`，否则返回 `False`。

### 任务十一：`get_battle_result(nagato_hp, nabiya_hp)`

- 功能：根据双方剩余 HP 返回 `'nagato'`、`'nabiya'` 或 `'draw'`。
- 规则：仅娜比娅 HP <= 0 返回 `'nagato'`；仅长门 HP <= 0 返回 `'nabiya'`；双方同时归零或双方均仍存活时返回 `'draw'`。

### 任务十二：`main_battle_loop(pause_seconds=0.0, max_turns=MAX_BATTLE_TURNS)`

- 功能：核心战斗循环，严格按照 `longmen_vs_nabiya.py` 中的注释步骤实现，最终输出战斗结果并返回 `'nagato'`、`'nabiya'` 或 `'draw'`。
- 参数校验：`pause_seconds < 0` 或 `max_turns <= 0` 时应抛出 `ValueError`。
- 回合打印：每回合开始时输出 `======== 第 {turn} 回合 ========` 并调用 `display_status()` 展示双方血量；特殊技失败时输出包含 `唔…失手了…` 的提示。

## 结语

现在，打开 `longmen_vs_nabiya.py`，开始为长门大人编写胜利的方程式吧！(๑•̀ㅂ•́)و✧
