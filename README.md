# 论文阅读工作台 · Paper Reading Hub

> 一条能跑通的论文阅读流水线：**找得到 → 读得进 → 讲得清 → 留得下**。
>
> 配套 Skill：[`paper-reading-coach`](skills/paper-reading-coach.md)，用三问把「读完了」变成「读懂了」。

---

## 这套流程解决什么问题

大多数人的论文阅读卡在四个地方，而且顺序是错的：

| 症状 | 真实原因 | 本仓库的解法 |
| --- | --- | --- |
| 不知道读什么，看到什么读什么 | 没有检索策略，只在 Google 学术里瞎搜 | [第 1 步：找文献](docs/01-find-papers.md) |
| 下载了一堆 PDF，打开就困 | 把「读论文」当成「读教材」，从第一页逐字读 | [第 2 步：三遍读法 + AI 翻译工具](docs/02-read-papers.md) |
| 读完了，合上就忘，讲不出来 | 没有输出校验，误把「看懂了每句话」当成「理解了这篇」 | [第 3 步：三问自查](docs/03-self-check-with-coach.md) |
| 读了 50 篇，写论文时一条都用不上 | 没有沉淀，笔记散在 PDF 高亮里 | [第 4 步：笔记与周报](docs/04-notes-and-weekly-report.md) |

一句话原则：**读论文不是「读完」，是「能对别人讲出这篇的贡献、对自己的用处、以及它哪里不行」。**

---

## 四步流程

```mermaid
flowchart LR
    A["1. 找文献<br/>Google 学术全域扫描<br/>IEEE / Elsevier 追新"] --> B["2. 读进来<br/>Zotero 管理<br/>EasyRead 全文翻译"]
    B --> C["3. 自查<br/>paper-reading-coach<br/>Q1 / Q2 / Q3"]
    C --> D["4. 沉淀<br/>单篇笔记<br/>每周周报"]
    D -.->|"Q2/Q3 汇总成选题素材"| A
```

| 步骤 | 目标 | 时间预算 | 产出 | 文档 |
| --- | --- | --- | --- | --- |
| 1 找文献 | 一周内锁定 5–8 篇必读 | 每次 30–60 min | 候选清单（进台账） | [01](docs/01-find-papers.md) |
| 2 读进来 | 分清「翻一遍」和「读进去」 | 精读 2–4 h / 篇 | 论文上的标记与疑问 | [02](docs/02-read-papers.md) |
| 3 自查 | 用三问验证是否真懂 | 20–40 min / 篇 | Q1/Q2/Q3 的回答 | [03](docs/03-self-check-with-coach.md) |
| 4 沉淀 | 变成可复用的素材 | 15 min / 篇 + 每周 10 min | 笔记 + 周报 | [04](docs/04-notes-and-weekly-report.md) |

赶时间只看一页：[速查卡](docs/05-cheatsheet.md)。

---

## 30 分钟快速上手

```bash
# 1. 把仓库拉到本地
git clone https://github.com/DREAMDXC/paper-reading-hub.git
cd paper-reading-hub

# 2. 建自己的阅读目录（不要直接改 templates 里的模板）
cp -r templates my-notes
```

1. 打开 [速查卡](docs/05-cheatsheet.md)，把「三遍读法」和「Q1–Q3」抄在便利贴上贴显示器。
2. 装两个工具：Zotero（管文献）+ EasyRead（翻译）。链接与安装说明见 [02 文档](docs/02-read-papers.md)。
3. 把这周的 3 篇论文丢进 `my-notes/reading-log.csv`，按 [周报模板](templates/weekly-report.md) 写第一份周报。

> 不建议一上来就精读。先用三遍读法的**第一遍**（5–10 分钟/篇）扫 10 篇，砍掉 6 篇，再对剩下的 4 篇做第二、三遍。**筛选比精读更省时间。**

---

## 目录结构

```
paper-reading-hub/
├── docs/
│   ├── 01-find-papers.md            # IEEE / ScienceDirect / Google 学术：优缺点与追新方法
│   ├── 02-read-papers.md            # Zotero + EasyRead，三遍读法，标记约定
│   ├── 03-self-check-with-coach.md  # 用 coach skill 做 Q1/Q2/Q3 自查
│   ├── 04-notes-and-weekly-report.md# 单篇笔记模板、周报机制、素材复用
│   └── 05-cheatsheet.md             # 一页纸速查（可打印）
├── skills/
│   └── paper-reading-coach.md       # 带读 skill 原文，可直接装进 agent
├── templates/
│   ├── paper-note.md                # 单篇笔记模板
│   ├── weekly-report.md             # 周报模板
│   └── reading-log.csv              # 阅读台账（Excel 可直接打开）
└── examples/
    └── sample-paper-note.md         # 一份填好的示例笔记（含「差答案 vs 好答案」对比）
```

---

## 每周节奏

| 时间 | 动作 | 耗时 |
| --- | --- | --- |
| 周一 | 用 Google 学术 + IEEE/Elsevier 的新刊提醒更新候选清单 | 30 min |
| 周二–周四 | 每天 1 篇：第一遍筛选，值得的做第二遍 | 1–2 h / 天 |
| 周五 | 对本周最值的 1 篇做第三遍 + coach 三问 + 写笔记 | 2–3 h |
| 周五下班前 | 提交周报（[模板](templates/weekly-report.md)），更新台账 | 10 min |
| 每 4 周 | 回顾 Q2/Q3 两张汇总表，找选题缺口 | 1 h |

---

## 三条红线

1. **AI 翻译只解决语言，不解决判断。** 译文读得再顺，Q1–Q3 也得你自己写。
2. **不写笔记的阅读等于没读。** 笔记不必长，但 Q1/Q2/Q3 三行必须在。
3. **周报不许写「本周读了 X 篇」。** 只写「这篇的贡献是什么、我能用什么」，篇数不是产出。

---

## 常见问题

**Q：必须用 coach skill 吗？**
不必。它只是把「老师追问」这套动作固化成流程。不用 agent 的话，用 [自学评分卡](docs/03-self-check-with-coach.md#不装-skill-也能自查评分卡) 自己打分。

**Q：英文不好，能不能只读 AI 翻译的版本？**
能读，但**结论、实验设置、局限这三处必须回原文核对**。翻译在术语和数字上出错率不低，而这三处正是你判断的依据。

**Q：为什么不推荐直接用 ChatGPT 读 PDF？**
可以，但它给你的是「总结」，不是「你的理解」。coach 的整套设计就是逼你自己先说，再纠偏。

**Q：这些工具和期刊信息会过时吗？**
会。数据库界面和期刊排期每年都在变，文档里给的是**方法**（在哪看 Early Access / Articles in Press），不是截图。看到不对的地方直接提 PR。

---

## 贡献

欢迎提交你所在领域的顶刊清单、好用的工具、踩过的坑。改 `docs/` 下对应文件即可，不用改 README。

## License

文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh) 协议，代码与模板采用 MIT。
