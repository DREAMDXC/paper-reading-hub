# 第 1 步：找文献

> 目标：**一周内锁定 5–8 篇真正该读的论文**，并且知道这个领域最前沿的人上个月在做什么。
>
> 一句话结论：**Google 学术管「全」，IEEE / ScienceDirect 管「新」。** 两者不是替代关系，是先后关系。

---

## 1.1 三个入口，各管一段

| | Google 学术 | IEEE Xplore | ScienceDirect（Elsevier） |
| --- | --- | --- | --- |
| 地址 | [scholar.google.com](https://scholar.google.com) | [ieeexplore.ieee.org](https://ieeexplore.ieee.org) | [sciencedirect.com](https://www.sciencedirect.com) |
| 覆盖 | 跨出版社、跨库、含预印本与学位论文 | 仅 IEEE 及其合作出版物 | 仅 Elsevier 系期刊与丛书 |
| 最强的地方 | **引用链**：谁引了它、它引了谁；被引次数可粗判影响力 | **Early Access**：正式见刊前 3–12 个月就能看到录用稿 | **Articles in Press** + 卷期排期，能看清一本刊的发表节奏 |
| 适合 | 开题、摸清一个陌生方向、找综述、补漏 | 电子/电气/计算机/通信/控制/电力方向的追新 | 能源、材料、化工、机械、管理、地学等 Elsevier 强项领域 |
| 短板 | 结果杂、无全文权限、版本混乱（预印本/正式版混在一起）、**看不到期刊的正式排期** | 只覆盖本社，跨学科会漏；高级检索语法有学习成本 | 只覆盖本社；订阅墙最硬；检索排序偏商业匹配而非相关度 |
| 追新手段 | 关键词 Alert、作者 Alert、「被引用」提醒 | Follow 期刊 + Content Alert + Early Access 按日期排序 | 期刊主页 RSS / Volume 排期 / Citation Alert |
| 典型用法 | 先扫 100 条，圈出 10 篇 | 查这 10 篇里最新 3 个月的进展 | 查这 10 篇所在期刊的在印文章 |

**为什么不能只用一个：**
只用 Google 学术 → 你永远慢半年，因为它的索引滞后于 Early Access，而且你分不清「已录用」和「已见刊」。
只用 IEEE/ScienceDirect → 你会在自己的小圈子里打转，漏掉隔壁领域三年前就把这问题解决了的论文。

---

## 1.2 Google 学术：全面把控怎么用

### 三个必须会的动作

**① 引文链雪球法（最有效，优先级最高）**

找到 1 篇「种子论文」（你导师给的、或综述里被反复提的），然后：

- **向后滚**：看它的参考文献 → 这是这个问题的**来路**。
- **向前滚**：点「被引用次数」→ 这是这个问题的**去路**，通常最新、最相关的工作都在这里。

滚两轮，你对这个方向的地图就有了。这比搜关键词有效得多，因为**引用是作者本人做的相关性判断**，比搜索引擎的匹配可靠。

**② 精确检索语法**

| 写法 | 作用 |
| --- | --- |
| `"energy storage sizing"` | 精确短语，防止被拆词 |
| `author:"Y. Wang"` | 锁定作者，追一个课题组的产出 |
| `source:"IEEE Transactions on Power Systems"` | 锁定期刊，看一本刊的历史脉络 |
| `intitle:"robust"` | 标题必含，快速砍掉噪音 |
| `2019..2026` | 年份区间 |
| `-survey` | 排除综述（或反过来只留综述） |
| `filetype:pdf` | 找能直接下载的版本 |

**③ 建 Alert（设一次，长期受益）**

用你的 3–5 个核心关键词 + 2–3 个核心作者各建一条 Alert，设成「每周汇总」。这是最省力的追新方式：你不用主动去搜，新东西自己找上门。

### Google 学术的坑

- **版本混乱**：同一篇论文可能有 arXiv 预印本、会议版、期刊扩展版三个条目。**引用时以期刊正式版为准**，读的时候可以先读预印本。
- **被引次数不等于质量**：综述和被批评的错误论文被引都高。看被引要看**被谁引**（顶刊引用 > 水刊引用）。
- **没有全文**：灰色链接点进去是出版社的订阅墙。解法：学校图书馆 VPN / 作者主页 / arXiv / Unpaywall 插件 / 直接给通讯作者发邮件要（成功率不低，且是正当学术交流）。

---

## 1.3 IEEE Xplore：追新怎么用

**适合方向**：电气工程、电力系统、电力电子、控制、通信、计算机、信号处理、机器人与自动化。

### 看清「发表进度」的三个位置

| 位置 | 含义 | 说明 |
| --- | --- | --- |
| **Early Access** | 已录用、已在线、**尚未编入卷期** | 这是最前沿的一层。期刊主页左侧点 Early Access，按 `Published Date` 倒序，就是最近三个月这个领域最新的东西 |
| **Current Issue** | 当月正式卷期 | 已经过排版校对，可作为正式引用 |
| **所有 Issues（按年/卷）** | 历史存档 | 补课用 |

> **关键认知**：从「录用」到「见刊进卷期」通常滞后 **3–12 个月**。所以：
> - 想知道**别人现在在做什么** → 看 Early Access；
> - 想**引用**（写进你的参考文献） → 用正式卷期版本，Early Access 也可以引，但要注意标注。

### 具体操作

1. 进入目标期刊页面（例如 *IEEE Transactions on Power Systems*）。
2. 左侧栏 → **Early Access** → 排序选 `Published Date`。
3. 点 **Follow Journal**（需登录）→ 新文章进 Early Access 时邮件通知你。
4. 用 **Search within this publication** 在单刊内检索，比全库检索精准得多。
5. 会议论文同样重要：本领域顶会（如 PES General Meeting、ECCE、CDC）往往比期刊早 1–2 年出现新方向，**追新时不能只看 Trans**。

### 短板

- 跨学科会漏。做「电力 + 机器学习」的题目，只搜 IEEE 会漏掉 NeurIPS/ICML 的方法论文，只搜 CS 会漏掉电力背景。
- 早期的 IEEE 会议论文质量参差，需要看引用和作者单位来筛。

---

## 1.4 ScienceDirect（Elsevier）：追新怎么用

**适合方向**：能源、材料、化工、机械、环境、地学、经济与管理。

### 看清「发表进度」的三个位置

| 位置 | 含义 |
| --- | --- |
| **Articles in Press** | 已录用、在线可读、未编卷期（对应 IEEE 的 Early Access） |
| **Volume / Issue 列表** | 正式排期。看一本刊一年出几卷、每卷几篇，就能估出自己的投稿排队时间 |
| **Most Downloaded / Most Cited** | 该刊近期热点，选题时有用 |

### 具体操作

1. 期刊主页 → 左侧 **Articles in Press**。
2. 期刊主页 → **RSS**（页面底部或 `/rss` 路径）→ 丢进 RSS 阅读器（Feedly / Inoreader），比邮件清爽。
3. 单篇论文页面 → **Set up citation alert**，这篇被别人引用时通知你（适合盯一个直接竞品）。
4. 用 **Topics** 页看该刊把论文分成了哪几块，这本身就是一份领域地图。

### 短板

- 订阅墙最硬。学校没订，基本只能看摘要。**优先找开放获取（OA）版本或作者主页**。
- 检索的相关度排序对「找方法」不太友好，更适合「找某一期的目录」。

---

## 1.5 追新的完整清单

一个方向，每周 30 分钟，把这五层都过一遍：

| 层级 | 看什么 | 在哪看 | 提前量 |
| --- | --- | --- | --- |
| 预印本 | 最新想法，未审稿 | arXiv / SSRN / Research Square | 最早，领先 6–18 个月 |
| 顶会 | 新方向的首发地 | 会议官网 proceedings | 领先期刊 1–2 年 |
| Early Access / In Press | 已录用待排期 | IEEE / ScienceDirect 期刊页 | 领先见刊 3–12 个月 |
| 正式卷期 | 可正式引用 | 期刊 Current Issue | 基准 |
| 综述 | 阶段性总结 | Google 学术搜 `review` / `survey` + 你的关键词 | 滞后 1–2 年，但最省时间 |

> 只用第一层会读到大量不靠谱的东西；只用第四层永远落后。**从第五层入门，用前三层追新，用第四层引用。**

---

## 1.6 找完之后的动作

1. 把候选论文填进 [`templates/reading-log.csv`](../templates/reading-log.csv)：标题、年份、来源、类型（研究/综述）、状态（待读/在读/已读/已弃）。
2. 每篇写**一句话**：它声称解决了什么。写不出来说明你还没看懂摘要。
3. 按「与我题目的相关度」排序，只留前 8 篇进入第 2 步。**其余全部标为「已弃」，不要留着占心理空间。**

---

## 1.7 领域顶刊清单（自己补）

下面的表是要你填的，不同方向差别很大。判断「顶级」的三个参考口径：

- **中科院分区 / JCR 分区**：Q1 区，且是**本领域**的 Q1，不是大杂烩 Q1。
- **CCF 推荐列表**（计算机方向）：A 类。
- **同行口碑**：问你导师「这个方向你只让我读三本刊，是哪三本」——这个答案比任何榜单都准。

| 方向 | 顶刊 | 顶会 | 追新入口 |
| --- | --- | --- | --- |
| 电力系统 | IEEE Trans. on Power Systems；IEEE Trans. on Smart Grid | PES General Meeting | IEEE Xplore Early Access |
| 电力电子 | IEEE Trans. on Power Electronics | ECCE / APEC | IEEE Xplore Early Access |
| 能源系统 | Applied Energy；Energy；Renewable Energy | — | ScienceDirect Articles in Press |
| 控制 | IEEE Trans. on Automatic Control；Automatica | CDC / ACC | IEEE Xplore / ScienceDirect |
| 机器学习 | JMLR；TPAMI | NeurIPS / ICML / ICLR | arXiv / OpenReview |
| （你的方向） | | | |

---

下一步 → [第 2 步：下载了怎么读](02-read-papers.md)
