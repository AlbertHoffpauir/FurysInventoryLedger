![Fury's Inventory Toolset](docs/images/banner.png)

# Fury's Inventory Toolset

原名 Fury's Inventory Ledger。AddOns 中的文件夹仍为 `FurysInventoryLedger`。

[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Русский](README.ru.md) | [日本語](README.jp.md) | **简体中文**

**网站：** 指南、视频和更新内容。[toolset.furyous.me](https://toolset.furyous.me/addons/inventory.html)（英文）

*本文是英文 README 的机器翻译。如有出入，以英文原文为准。插件会按你的游戏客户端语言显示文字。*

**关于 AI：** 这个插件的代码是在 AI 的协助下，按照我的设计和指示编写的。每个版本发布前，我都会用自己的角色进游戏测试，并由我负责维护。

<!-- md-only -->
**你拥有的每件物品，都在一个列表中。**
<!-- /md-only -->

有没有想过某件物品去哪儿了，或者某样东西你到底有多少？这本账簿会列出你拥有的每件物品：每个角色身上、银行、制作包裹、住宅储物、装饰品宝库，以及摆放在你住宅中的装饰品。它还会记录你的金币和其他所有货币。在一个汇总页面上查看全部，几秒内找到任何物品，或把列表带到 Excel 中。

**视频教程：** 在我的视频里看看一切是怎么运作的。[在 YouTube 上观看](https://youtube.com/live/t_zxZSmJ8zw)。

## 你需要什么

你需要三个小型库。它们是免费的，没有它们插件无法加载。请在 Minion 中逐个搜索并安装。

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html)（版本 43 或更新）。它用来生成设置页面。
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html)（2026.12.29.08 或更新）。里面是 Fury 所有插件共用的外观、弹窗和设置窗口。
- [LibAsync](https://www.esoui.com/downloads/info2125-LibAsync.html)（3.1.6 或更新），作者 votan、Sharlikran 和 Dack。它把插件的工作分散开来，让你的游戏保持流畅。

**仅用于市场价值（可选）：** 一个价格插件。Tamriel Trade Centre 可以单独使用。或者将 LibPrice 与 Tamriel Trade Centre、Master Merchant 或 Arkadius' Trade Tools 一起使用。

本插件为键盘和鼠标设计。没有为手柄模式制作或测试。

## 最初的五分钟

1. 安装插件和三个库，然后启动游戏。
2. 登录你的一个角色。
3. 在聊天中输入 `/fledger` 并按 Enter。汇总会打开。
4. 第一次时，**从这里开始** 引导也会打开。跟着它走，大约需要两分钟。
5. 用你的其他每个角色各登录一次。把每个储物箱和装饰品宝库各打开一次。走进你拥有的每座住宅一次。

就这些。从现在起，你在游戏时列表会自动保持最新。

## “从这里开始”引导

“从这里开始”是一个简短的指南，里面就是插件真正的开关。你在指南里设置的内容会真的生效。共 6 步，大约 2 分钟。

- 第一次打开汇总时，它会自动打开。
- **返回**、**下一步** 和 **跳过** 在底部。**跳过** 会永久关闭指南，X 只是暂时关闭。点击圆点可以跳到任意一步。
- 不会有任何功能自动开启。物品提示中的那一行标有 **（建议）**，适合作为第一次尝试，但在你点击之前它保持关闭。
- 最后一步显示什么打开了，什么没打开。
- 第一步和最后一步各有一个介绍视频的按钮。
- 想再看一次？点击汇总标题栏中的 **从这里开始**，或输入 `/fledger start`。

6 个步骤：

1. **欢迎使用 Fury's Inventory Toolset**：一份清单列出你拥有的一切：每个角色、银行、制作包裹和你的住宅。
2. **打开它，填满它**：汇总就是主窗口。名为“待读取”的列表会告诉你还缺什么。
3. **查找你拥有的任何东西**：在找某件物品？插件知道它在哪里。
4. **物品窗口**：第二个窗口列出每个账号上的每件物品。它可以停靠在背包或银行旁边。
5. **附加功能：价值与复制**：看看这些一共值多少。把清单复制到电子表格中。
6. **设置完成**：做得好。这是你打开的功能。

## 如何打开各个窗口

- **汇总：** 输入 `/fledger` 并按 Enter。
- **物品窗口：** 输入 `/fledger window`，或让它显示在背包或银行旁（见下文）。
- **按键：** 按 Esc，点击 **控制**，然后点击 **Fury's Addons**。在 **Fury's Inventory Toolset** 下，你可以设置打开或关闭汇总、复制窗口和物品窗口的按键。它们一开始都没有按键。

## 它列出什么

- **每个角色：** 它的背包、身上穿戴的装备、它的伙伴的装备，以及它的货币（金币、联盟点数、泰尔瓦石、委托凭证）。
- **你的整个账号：** 银行、制作包裹、银行中的货币，以及账号共享的货币，例如嬗变水晶和无畏者钥匙。
- **住宅储物：** 每个储物箱，按其名称或昵称列出，以及 **装饰品宝库**。
- **已摆放的装饰品：** 按住宅统计，仅限你拥有的住宅。

同一位置的同一物品会合并计算。偷来的物品单独占一行。

## 它什么时候读取

- 登录时，以及你的背包、银行或制作包裹中有任何变化后片刻。
- 住宅储物和装饰品宝库：在你打开和关闭它们时。
- 已摆放的装饰品：在你走进自己拥有的住宅时，以及你在那里摆放或收起装饰品之后。
- 你的其他角色只有在你登录它们时才会更新。
- 漏掉了什么？汇总中的 **待读取** 列表会告诉你缺少什么以及如何补上。没有剩余项目时它就会消失。

## 汇总

输入 `/fledger`。它是一个长页面。向下滚动可以看到全部内容。

- **账号（左上角）：** 当这台电脑上读取过多个账号时显示。选择 **所有账号** 可把它们全部加在一起，或按名称选择一个账号。页面会记住你的选择。一开始显示你当前登录的账号。其他账号显示的是你上次游玩时的内容。在隐身模式下，你隐藏的账号不会出现在列表和总数中。
- **查找（右上角）：** 输入物品或套装名称的一部分。页面会显示每个匹配项、你拥有多少，以及在哪里，涵盖所有角色和账号。清空输入框即可返回。在聊天中，`/fledger find dreugh wax` 作用相同。
- **磁贴：** 物品总数、不同物品、堆叠、金币、在商店能卖多少（商店售价）以及已读取角色。小数字显示与昨天相比的变化。
- **货币：** 你的角色身上和银行中的每种货币，包括总计，以及今天和过去 7 天的变化。整个账号共享的货币算作银行。
- **金币随时间的变化：** 每个已保存的日子一根柱，最多 120 天。
- **所在位置：** 每个位置的物品、堆叠和价值：角色、伙伴、银行、制作包裹、住宅储物、装饰品宝库和已摆放的装饰品。
- **剩余空间：** 银行、每个储物箱和装饰品宝库中已用和空余的格数。快满时显示为琥珀色，满了显示为玫红色。每个角色的背包空余格数在“角色”列表中。
- **按物品类型** 和 **按品质：** 每一种你拥有多少。
- **拥有最多：** 你数量最多的 25 种物品，以及你把它们放在哪里。
- **分散的堆叠：** 存放在不止一个位置的同一物品，以及每处各有多少。整理时很方便。
- **按套装的装备：** 按件数列出你的套装，以及谁拥有它们。
- **角色：** 每个角色携带和穿戴的东西、它的金币，以及上次读取的时间。尚未读取的角色也会列出。

绿色数字表示增加。玫红色数字表示减少。金币以金色显示并带有金币图标。

**关于变化列：** 插件每天保存一次你的总计（在你登出、重新加载界面、切换区域或打开汇总时）。所以变化数字从第二天开始才有。如果没有正好昨天或 7 天前保存的总计，标题会显示用来比较的日期。已保存的总计保留 120 天。

## 物品提示

开启 **在物品提示上显示我拥有的数量**（Inventory Toolset 设置 > 物品提示，或在 从这里开始 引导中）。然后把鼠标停在任何物品上。你会看到类似“你拥有 412：银行 200，制作包裹 212”的一行。它会统计插件读取过的每个角色和账号。

再开启 **每个位置一行**，每个位置就会各占一行，带有一个小图标（背包、已穿戴、银行、制作包裹、住宅）以及它所属的账号。最多 10 个位置。

## 物品窗口

一个列出你在所有账号上拥有的每件物品的列表，带有筛选。它可以显示在背包、银行、公会银行和住宅储物旁边。每一项初始都是关闭的：在 Inventory Toolset 设置 > 物品窗口 中开启。或用 `/fledger window` 或按键单独打开它。

使用方法：

1. 在顶部选择一个 **账号** 和一个 **位置**（背包、已穿戴、伙伴、银行、制作包裹、储物、装饰品宝库、已摆放）。
2. 点击一个 **类型按钮**，就像游戏物品栏的标签页一样。点击选择一种类型。Ctrl+点击添加或移除一种。
3. 用 **部位**、**护甲类型**、**品质** 和 **特质** 缩小范围。每个列表都可以选多项。同一列表中的多项表示“其中任意一项”。多个列表一起表示“全部满足”。所以 头部 + 肩部、重甲、传说 只会显示金色品质的重甲头盔和肩甲。
4. 在 **查找** 中输入，可按名称搜索，或只按套装名称搜索。
5. **正在显示：** 一行说明当前的筛选条件。**清除** 会恢复显示全部。

更多：

- 把鼠标停在某一行上可查看物品。双击可将其链接到聊天。右键可链接它、只显示该物品，或显示其整个套装。
- 把鼠标停在金币图标上或点击它，可查看所有账号上的每种货币以及每个账号的金币。在账号筛选中勾选账号，就只统计这些账号。停在背包图标上可查看背包和银行空间。
- 拖动标题可移动窗口。拖动边缘或角落可调整大小。在背包旁和单独打开时各自记住自己的位置。设置中的 **重置位置和大小** 可以恢复原样。

**公会银行（可选）：** 开启 Inventory Toolset 设置 > 物品窗口 > **读取公会银行**。然后把每个公会的银行各打开一次。公会银行会出现在“位置”列表中。它们与你拥有的物品分开：物品提示会把每个公会银行单独列为一行，而汇总、查找和 Excel 文件不包含它们。

## 市场价值（可选）

你的物品卖给其他玩家能值多少。在 Inventory Toolset 设置 > 市场价值 中开启，并在 **价格来源** 下选择价格从哪里来。只会列出你已开启的价格插件。

- **汇总：** 商店售价旁边的一个市场价值磁贴，以及 所在位置、按物品类型 和 按品质 中的一个市场价值列。制作包裹那一行会告诉你你的制作材料值多少。
- **物品窗口：** 一个可以排序的“价值”列，以及当前筛选所显示物品的总价值。同一个框中的第二个开关可以隐藏该列。
- **采用哪个价格：** Tamriel Trade Centre 的销售均价，近期没有销售记录的物品则用它的建议价格。Master Merchant 和 Arkadius' Trade Tools 提供它们的平均售价。
- **哪些物品计入：** 只计入未绑定且非偷来的物品。公会银行中的物品从不计入。
- **无价格：** 没有价格的物品会显示“无价格”，并且不计入总计。汇总和窗口会说明有多少件。
- **价格过旧：** 当 Tamriel Trade Centre 的价格超过 2 天时，汇总和窗口会提示你。运行 TTC Client 来更新它们。
- **不拖累游戏：** 只有在汇总或窗口打开时才会查询价格，每次查询几个，从不在战斗中、制作台前或物品刚移动后查询。

## 导入 Excel

**快速方法（游戏内）：**

1. 点击汇总上的 **导出 / 复制**，或输入 `/fledger copy`。复制窗口会打开。
2. 如果需要，用 **列表** 将范围缩小到此账号、某一个角色或某一类位置，用 **类型** 缩小到某一种物品类型。
3. 点击 **全选**，按 Ctrl+C，然后粘贴到 Excel 中。

大的列表会分成多页。把每一页粘贴到上一页的下方。为了让每页保持较小，复制窗口不包含 Item Link 列。各列以制表符分隔（在屏幕上显示为 | 符号）。你也可以在设置中改用逗号。

**完整文件（Windows）：**

1. 在游戏中，点击汇总或设置中的 **准备 Excel 文件**，或输入 `/fledger export`。它会生成列表，并在重新加载界面前先询问你，因为游戏只在重新加载界面或登出时保存。
2. 获取一次 [Fury's Tools](https://toolset.furyous.me/windows-tools/)，这是一个适用于 Fury 所有插件的免费 Windows 程序：在设置中点击 **获取 Fury's Tools**，或输入 `/fledger tools`。游戏会在打开浏览器之前先询问你。启动它并开启 **Inventory Toolset**。它是单独下载的，因为 ESOUI 的插件压缩包只能包含插件文件。
3. 在 Inventory Toolset 处点击 **Export to Excel**。它会把 `ESO Inventory <date time>.csv` 写到你的桌面并打开它。

每次想要一个新文件时都执行第 1 步。列表只在保存的文件中保留一天，所以文件会保持较小。

对于这个文件，Fury's Tools 只读取插件自己的保存文件，并在你的桌面上写入一个 CSV 文件。它不会触碰游戏的文件。[源代码](https://github.com/AlbertHoffpauir/FurysAddonTestBench/tree/main/FurysTools)在 GitHub 上。

**列：** Account, Character, Location, Container, Item, Qty, Quality, Item Type, Sub Type, Equip Slot, Armor/Weapon, Trait, Set, Style, Level, CP, Bound, Stolen, Crafted, Vendor Value (each), Vendor Value (total), Item ID, Scanned, Item Link。

## 设置

用汇总或复制窗口上的齿轮、设置 > 插件 > Fury's Inventory Toolset，或 `/fledger settings` 打开。每个功能都有自己的框。点击一个框即可展开。

- **复制窗口：** 列之间用制表符还是逗号，以及一个打开它的按钮。
- **物品提示：** “你拥有”那一行，以及每个位置一行。
- **物品窗口：** 在背包、银行、公会银行和住宅储物旁显示，读取公会银行，打开它，以及重置其位置和大小。
- **市场价值：** 开启它，选择价格来源，以及“价值”列。
- **扫描：** 立即重新读取此角色和你的储物。
- **Windows 工具：** 准备 Excel 文件并获取工具。
- **聊天消息：** Fury 插件在聊天中输出多少行：全部、仅重要，或无。
- **主题：** Fury 主题（海军蓝和紫色）或 ESO 主题（游戏自身的外观）。对所有 Fury 插件同时生效，重载后显示。
- **Command Center 磁贴：** 仅在安装了 Fury's Command Center 时出现。空位少于多少算空间不足，以及哪些材料需要保持库存。

## 命令

旧的命令名（`/ledger`、`/ledgersettings`）仍然可用。

- `/fledger`, `/finv` 打开汇总
- `/fledger start` 从这里开始 引导
- `/fledger guide` 在一个页面上说明账簿如何运作
- `/fledger window` 物品窗口（也可以用 `/fledger inv`）
- `/fledger find <words>` 某件物品或套装在哪里，涵盖所有角色和账号
- `/fledger copy` 复制窗口
- `/fledger export` 准备完整的 Excel 文件（重新加载界面前会先询问）
- `/fledger scan` 立即读取所有可以读取的内容
- `/fledger chars` 目前已读取的角色，以及仍然缺少的角色
- `/fledger forget <name>` 移除已删除的角色
- `/fledger sep tab` 或 `comma` 复制窗口中列之间用什么分隔
- `/fledger settings` 设置页面
- `/fledger tools` Fury's Tools 的下载页面

## 常见问题

**少了一件物品。** 查看汇总上的 **待读取**。账簿只能列出它见过的位置。登录那个角色，或把那个储物箱打开一次。

**我删除了一个角色，但它仍然在列表中。** 输入 `/fledger forget` 加上它的名字。

**我的其他账号会显示吗？** 会。在这台电脑上玩的每个账号都会保存到同一个文件中。每个账号在开启插件登录一次后就会显示。NA 和 EU 分开保存。

**同时开两个游戏窗口？** 每个窗口在登出或重新加载界面时都会写入自己的一份保存文件，所以最后保存的那个会生效。请让一个窗口登出后，另一个再登录。

**它支持我的语言吗？** 支持。物品名称、品质和类型都由游戏以你的语言提供。列标题是英文的。

## 可选：Fury's Command Center

安装了 [Fury's Command Center](https://www.esoui.com/downloads/info5131.html) 后，本插件会在 Command Center 图标条上添加磁贴，并在其窗口中添加一张卡片：背包或银行空间不足、材料快用完、所有角色的金币，以及即将到期的公会商店上架物品。在 Inventory Toolset 设置 > Command Center 磁贴 中设置：空余格数少到多少算作不足，以及要保持哪些材料的库存。

## 保存的数据

`SavedVariables\FurysInventoryLedger.lua`。整台电脑一个文件，按账号和超级服务器分开保存。任何数据都不会离开你的电脑。

## Fury 的更多插件

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html)：让这台电脑上的其他账号和主账号保持一致：设置、按键、插件设置和配置。
- [Fury's Addon Test Bench](https://www.esoui.com/downloads/info5329-FurysAddonTestBench.html)（Alpha）：给插件作者和好奇的人：哪个插件在报错，哪个在耗时间。
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html)：比军械库栏位更多的配置：技能、技能栏、属性、装备和勇士点数的方案数量不限，按一步一步的清单载入。
- [Fury's Character Toolset](https://www.esoui.com/downloads/info5078.html)：所有角色在一个面板上：技能线、制造、研究、每日委托、钱包和装备。
- [Fury's Command Center](https://www.esoui.com/downloads/info5131.html)：一条小小的实时计数条，汇总你所有的 Fury 插件（申请、银行警报、委托、背包空间等），还有一个窗口，每个插件一张卡片。
- [Fury's DPS Toolset](https://www.esoui.com/downloads/info5271-FurysDPSToolset.html)（Beta）：给 DPS：显示下一个技能的循环条、每场战斗后的循环回放，以及告诉你先改什么的两张表。
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html)：公会官员的工具箱：银行警报、成员和不活跃报告、商人每周总数、抽奖、活动报名和招募。
- [Fury's Healer Toolset](https://www.esoui.com/downloads/info5265.html)（Beta）：给治疗：一眼看清队伍增益、队伍需要什么的警报，以及每场战斗和每次死亡的分析。
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html)：一个装满小帮手的插件：替你做的杂事、及时的警报、更少的确认窗口、自己的条和窗口，以及有记忆的聊天。
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html)：给坦克：目标没被嘲讽时的警告、带计时的嘲讽列表、仪表、你的减伤与上限的对比，以及你保存的每场战斗的完整分析。

全部在 ESOUI 和 Minion 上免费提供。

<!-- md-only -->
## 下载

- 插件：[ESOUI](https://www.esoui.com/downloads/info5099.html) 或 Minion。
- Excel 导出：[Fury's Tools](https://toolset.furyous.me/windows-tools/)，一个服务于 Fury 所有插件的免费 Windows 程序。

## 许可证

许可：根据 [PolyForm Noncommercial License 1.0.0](LICENSE)，可免费用于非商业目的的使用和分享。出售本插件或任何其他商业用途，需要另外从我这里获得许可：请在 GitHub 上提交 issue，或在 ESOUI 上给我发私信。

## Disclaimer

This Add-on is not created by, affiliated with or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.
