<p align="center">
  <img src="banner_v2.png" alt="安心通 · 老人防骗速查" width="900">
</p>

<p align="center">
  <strong>接到可疑来电，先查一句「该不该信」——断网也能用的单文件网页</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%E7%89%88%E6%9C%AC-v1.0-blue" alt="版本 v1.0">
  <img src="https://img.shields.io/badge/%E5%BD%A2%E5%BC%8F-%E5%8D%95%E6%96%87%E4%BB%B6%E7%BD%91%E9%A1%B5-green" alt="单文件网页">
  <img src="https://img.shields.io/badge/%E8%81%94%E7%BD%91-%E4%B8%8D%E9%9C%80%E8%A6%81-orange" alt="不需要联网">
</p>

---

## <img src="ic-toc.png" width="34" valign="middle"> 目录

- <img src="ic-what.png" width="18" valign="middle"> [一、这是什么](#一这是什么)
- <img src="ic-who.png" width="18" valign="middle"> [二、给谁用](#二给谁用)
- <img src="ic-how.png" width="18" valign="middle"> [三、怎么用](#三怎么用)
- <img src="ic-work.png" width="18" valign="middle"> [四、它怎么工作](#四它怎么工作)
- <img src="ic-get.png" width="18" valign="middle"> [五、去哪下载](#五去哪下载)
- <img src="ic-limit.png" width="18" valign="middle"> [六、已知限制](#六已知限制)
- <img src="ic-tree.png" width="18" valign="middle"> [七、项目结构](#七项目结构)
- <img src="ic-author.png" width="18" valign="middle"> [八、作者与说明](#八作者与说明)

---

## ![一、这是什么](sec-what.png)

**一句话**：一个给老人用的、断网也能打开的防骗速查小工具。它不判断电话真假，只把三条看得懂的骗局特征摆出来逐条对照，让老人在挂断或转账之前**先停一步**。

### <img src="ic-origin.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 1.1 它从哪里来

这个产品来自《创新创业管理》课程的一次完整练习：从识别机会、验证需求、定义最小可行产品，到团队组建与资源整合，最后收敛成这一件能直接交给别人用的东西。

- **真实的麻烦**：独居老人接到陌生来电，对方说"屏幕共享一下""别告诉你儿女""把钱转到安全账户"，一时分不清真假，往往就是在这一通电话里把钱转出去的。
- **做不出来的是什么**：真正防骗要靠号码库、通话拦截、实时风控——这些需要联网、服务器和通话权限，超出一个学生能独立交付的范围。
- **于是收敛成什么**：不做"替你判断"，改做"帮你停一下"。把三个最典型的话术特征做成一张随身速查卡，接到电话时照着对一对，命中两条以上就是"像骗局"，先挂断、再打 96110 问。

### <img src="ic-target.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 1.2 它解决的具体问题

| 老人的处境 | 本工具给出的帮助 |
|---|---|
| 电话里说得急，来不及想 | 三个大按钮、三步操作，几十秒能查完 |
| 记不住"哪些话是骗子的套路" | 三条特征写在页面上，可随时改写 |
| 不敢一个人做决定 | 命中后给一句话结论和明确动作（挂断 / 问家人 / 拨 96110） |
| 事后想不起来对方说了什么 | 记一条到本地记录本，可查看、可修改、刷新不丢 |

### <img src="ic-not.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 1.3 它不是什么

这点很重要，先说清楚免得误解：

- ❌ **不是号码识别软件**：不接号码库、不联网查号，不会显示"这是诈骗电话"。
- ❌ **不是自动拦截**：不会自动挂断、不读通话内容、不请求通话权限。
- ❌ **不替你报警**：只提示动作，最终判断和拨打 96110 由人来做。
- ❌ **不采集个人信息**：号码和文字只存在你自己的浏览器里，不上传、不共享。

> 它是"一张会算数的防骗速查卡"，不是"一个防骗管家"。

---

## ![二、给谁用](sec-who.png)

![这件产品服务的具体的人](characters.png)

### <img src="ic-user.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 2.1 主要使用者

**陈阿姨，72 岁，独居**——这是课程里划分的顾客画像（化名）：

- 子女不在身边，接到陌生电话没人当场商量；
- 识字、会用智能手机，但不会被复杂的设置难住就行；
- 晨练时能通过社区网格员约到，是能触达、愿意学的人。

### <img src="ic-users2.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 2.2 还有谁会用

- **子女**：帮父母提前把三条特征设好，再把页面加到手机桌面，交到老人手里自己用。
- **社区／银行网点工作人员**：当作讲解时的辅助卡片，讲座现场照着对照给老人看。

### <img src="ic-clock.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 2.3 什么场景下用

1. 手机响了，对方自称"客服 / 公安 / 平台"，说得急——**挂断后打开本工具**，把记得的话填进去对一对。
2. 收到短信让点链接、转"安全账户"——**把短信原文抄进去**，看结论再决定。
3. 事后拿不准，想留个记录下次对照——**存进记录本**，以后能翻出来改。

---

## ![三、怎么用](sec-how.png)

先看陈阿姨是怎么用的：

![陈阿姨的四步使用故事](story.png)

打开页面后，首屏就是三个大按钮，按顺序走：

**① 登记一条**
填对方号码和／或对方说的话，时间可填可不填，**至少填一项**。点"对照三条特征"。

**② 看结论**
页面把三条特征逐条对照，逐条标出"是否命中"，算出命中条数，给出大字结论和一句话建议。首屏"当前提醒"会同步显示最近一条。

**③ 留存或修改**
点"保存这条记录"写入本机；点"记录本 / 修改"可查看已存记录，改完覆盖原行、行数不变，刷新后仍是新值。

### <img src="ic-screen.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 3.1 主界面

![主界面截图](screenshot-main.png)

### <img src="ic-check.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 3.2 操作结果

![操作结果截图](screenshot-result.png)

### <img src="ic-sliders.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 3.3 首次设定三条特征

点"③ 三条特征"可以看到当前用来对照的三条，可以按自家情况改写（比如把"安全账户"换成老人实际听过的说法）。改完点"保存"；点"恢复默认"回到课程设定的三条。**首次设一次即可**，以后不用动。

### <img src="ic-phone.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 3.4 记住三个动作

![三个动作小贴士](tips.png)

万一记不住操作流程，只要记住上面三个动作——**先挂断、问家人、拨 96110**——就已经避开了绝大多数冒充类骗局。

---

## ![四、它怎么工作](sec-work.png)

这一节讲清楚"点一下按钮之后到底发生了什么"，不需要技术背景也能看懂。

### <img src="ic-file.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 4.1 整体：一个文件，全程在本机

![工作原理](arch.png)

产品**只有一个 `index.html` 文件**，CSS 样式和 JavaScript 逻辑全部写在里面。双击它就能用：

- 没有外部链接、没有在线字体、没有图片请求——**断网照样打开**；
- 所有对照计算都在你自己的浏览器里完成，**没有数据发给任何服务器**；
- 不需要安装、不需要注册、不需要本地服务器。

### <img src="ic-search.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 4.2 判定：三条特征 → 一句话结论

![判定逻辑](decision.png)

你输入的文字会被拿去和三条特征逐条比对。每条特征背后存着几个**关键词**，只要文字里出现其中任意一个，就算这条"命中"：

| 特征 | 命中关键词（部分） |
|---|---|
| ① 要求屏幕共享 | 要求屏幕共享、共享屏幕、下载会议软件、打开视频会议 |
| ② 让你别告诉家人 | 别告诉家人、保密、不要告诉你儿女、别跟家里说 |
| ③ 要求转到"安全账户" | 安全账户、转到安全账户、验资、资金清查、转到指定账户 |

数一数命中几条（N），按下表给结论：

| 命中条数 N | 结论 | 建议动作 |
|---|---|---|
| **N ≥ 2** | 像骗局 | 建议挂断并拨 **96110** |
| **N = 1** | 说不好 | 先问家人，别急着操作 |
| **N = 0** | 未见典型特征 | 仍要留意，拿不准就挂断再问 |

> 关键词是**可扩展**的：改"三条特征"时，用 `/` 隔开多个说法即可（例：`安全账户/验资/资金清查`）。这样老人换成自己听过的措辞，也能匹配上。

### <img src="ic-db.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 4.3 数据存在哪

记录存在浏览器的 `localStorage` 里，两个键：

| 键 | 内容 | 结构 |
|---|---|---|
| `scam_log` | 已登记的记录列表 | `[{id, time, content, verdict}]` |
| `scam_rules` | 三条对照特征 | `{features: [字符串, 字符串, 字符串]}` |

- `id` 用时间戳加随机数生成，作为修改记录时的定位依据；
- `verdict` 是当时算出的结论，和记录一起存下来；
- 如果浏览器禁用了 `localStorage`，程序会自动降级到内存存储，**当次使用不受影响**（关掉页面就没了）。

### <img src="ic-flow.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 4.4 一次登记的完整流程

```
输入号码/原文/时间
   ↓
对照三条特征 → 逐条计数 → 得出 N
   ↓
按 N 生成结论 + 建议动作
   ↓
首屏"当前提醒"更新为这一条
   ↓
点"保存" → 写入 scam_log（或覆盖正在修改的那条）
```

---

## ![五、去哪下载](sec-get.png)

### <img src="ic-globe.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 5.1 在线直接用（推荐）

浏览器打开下面的链接，**点开就能用**，无需注册或教程：

👉 https://ae0e54f250dafb12e.app.workbuddy.host/?sharecode=P2GW4T2SMZ

### <img src="ic-package.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 5.2 下载完整项目包

直接点 [下载产品包 zip](https://ae0e54f250dafb12e.app.workbuddy.host/anxintong-product-package-v1.0.zip?sharecode=P2GW4T2SMZ) 获取 `安心通-老人防骗速查-产品包-v1.0.zip`（约 2.4 MB），解压后双击 `index.html` 即可。包内含：

- `index.html` —— 产品本体
- `README.md` / `运行说明.md` / `合规自检.md` —— 文档
- `assets/` —— 本页用到的所有插画与截图
- `报告/` —— 期末项目报告 PDF 与 DOCX

### <img src="ic-laptop.png" width="24" valign="middle"> <img src="star.png" width="14" valign="middle"> 5.3 本地运行

不用装任何东西。用 Chrome / Edge / Firefox 等现代浏览器打开 `index.html` 即可，建议全屏使用（字号已按老人阅读放大）。

---

## ![六、已知限制](sec-limit.png)

- **不做号码库比对、不联网、不自动拦截、不替用户报警**——只做本地特征对照，结论仅供参考。
- 记录只存在**打开它的那个浏览器**里；换浏览器或清理浏览器数据就会丢失，"清空全部记录"不可撤销。
- 三条特征由使用者自行设定，命中规则是"出现关键词即算命中"，**不做语义理解**——比如反话说"我才不会告诉你家人"也会被算作命中，属于宁可多提醒、不可漏提醒的取向。
- 面向识字、能独立操作手机的老人；不覆盖方言语音输入、读屏无障碍等场景。
- 画像"陈阿姨"为化名，访谈记录中 2 位真人、3 位为家庭预演，需求证据在产品中按"未完全验证"口径标注，未当作已验证结论。

---

## ![七、项目结构](sec-tree.png)

> 为了在 GitHub 首页直接预览，插画与截图直接放在仓库根目录；产品包 zip 内则统一归入 `assets/` 目录。

```
.
├── index.html            # 产品本体（CSS/JS 全内嵌，零外链）
├── README.md             # 本文件
├── 运行说明.md            # 三种使用方式与数据说明
├── 合规自检.md            # 单人完成、不虚构、不冒用的自检表
├── banner_v2.png         # 品牌横幅（含人物）
├── characters.png        # 四个角色人物卡
├── story.png             # 陈阿姨四步使用漫画
├── flow.png              # 三步流程
├── tips.png              # 三个动作贴纸
├── decision.png          # 判定逻辑
├── arch.png              # 工作原理
├── divider.png           # 章节装饰分隔线
├── ic-*.png              # 标题图标（大节徽章 + 子节图标）
├── sec-*.png             # 8 张彩色章节横幅（不同底色 + 大图标 + 星星）
├── star.png              # 小星星装饰
├── screenshot-main.png   # 主界面
└── screenshot-result.png # 操作结果
```

---

## ![八、作者与说明](sec-author.png)

| 项目 | 内容 |
|---|---|
| 版本 | v1.0 |
| 日期 | 2026.12.20 |

本项目由本人与 AI 协作完成，界面、文案与插画均为原创，未使用第三方图片、字体或商标素材。三条特征、结论口径与记录留存均为真实可用功能，已用自动化测试逐条验证（三命中 / 单命中 / 零命中 / 刷新留存 / 修改覆盖 / 特征库改写 / 降级存储）。

> 拿不准时，挂断电话，拨打 **96110** 问一下。
