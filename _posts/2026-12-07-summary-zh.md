---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 68 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [LLM 界面常见问题及规避指南](#item-tech-news-1) ⭐️ 8.0/10
2. [MAI Transcribe 2.5：语音识别新前沿](#item-tech-news-2) ⭐️ 7.2/10
3. [Agent 记忆设计的残酷课程](#item-tech-news-3) ⭐️ 8.0/10
4. [Minisign 2 发布](#item-tech-news-4) ⭐️ 4.0/10
5. [我们需要至少第三大移动操作系统选项](#item-tech-news-5) ⭐️ 6.5/10
6. [本地大模型现在已经足够好用了](#item-tech-news-6) ⭐️ 6.5/10

**科技博客**
1. [Datasette Agent：用于分析 SQLite 数据的 AI 助手](#item-tech-blog-1) ⭐️ 9.0/10
2. [datasette-llm 0.2a0 发布](#item-tech-blog-2) ⭐️ 8.0/10
3. [开源招聘板 OpenJob 新增六家 AI 与智能体公司岗位](#item-tech-blog-3) ⭐️ 9.0/10
4. [13 种产品与设计岗位的市场真实薪资分析](#item-tech-blog-4) ⭐️ 7.0/10
5. [使用 plotnine 在 Python 中实现 ggplot 风格的数据可视化](#item-tech-blog-5) ⭐️ 6.5/10
6. [Python 计时函数的实现方法：监测代码运行耗时的三种方式](#item-tech-blog-6) ⭐️ 7.2/10
7. [Python 直方图绘制测验：NumPy、Matplotlib、pandas 与 Seaborn](#item-tech-blog-7) ⭐️ 6.5/10
8. [使用 pandas 和 NumPy 进行 Python 式数据清洗](#item-tech-blog-8) ⭐️ 6.5/10
9. [Talk Python 播客：Hello Python 3.15 及其版本升级话题](#item-tech-blog-9) ⭐️ 6.0/10
10. [雇佣我而非我的团队：Nick de Jardine 谈如何将 Grafik 运营为一人公司](#item-tech-blog-10) ⭐️ 6.5/10
11. [工厂方法模式及其在 Python 中的实现](#item-tech-blog-11) ⭐️ 6.0/10
12. [免费平台 damn.academy 现在支持发放可在领英展示的数字签名证书](#item-tech-blog-12) ⭐️ 6.5/10
13. [Python 中的变量：使用与最佳实践](#item-tech-blog-13) ⭐️ 6.0/10
14. [看得更深：Anton Sokolov 谈记忆、东京与他构建的世界](#item-tech-blog-14) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [LLM 界面常见问题及规避指南](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 8.0/10

本文探讨了大模型生成的 UI 界面中常见的异味问题及其规避方法，对提升 AI 界面设计与前端交互体验具有参考价值。文章帮助产品和开发者识别并解决大模型在视觉排列和布局上缺乏认知的问题，减少用户的认知摩擦。对于从事 AI 产品开发与前端 UI/UX 设计的人员而言，它有助于优化交互逻辑。

hackernews · supermatt · 12月6日 13:36 · [社区讨论](https://news.ycombinator.com/item?id=50783703)

**「背景」** 在 UI/UX 设计中，视觉 flourish 和布局的存在旨在 orient 用户、communicate state 并减少认知摩擦，而 AI 生成的软件有时未能较好地体现这一原则。

**「实际影响」** 有助于改善 AI 生成界面的交互体验，减少布局与视觉设计上的不合理异味。

**「下一步」** 阅读 Gist 原文了解具体的 UI 异味规避细节。

**「社区讨论」** 评论者指出，AI 生成软件中存在与苹果类似的一些视觉和布局问题，强调了布局和视觉引导在减少认知摩擦上的核心作用。

**标签**: `#AI 产品编辑`, `#UI/UX`

---

<a id="item-tech-news-2"></a>
### [MAI Transcribe 2.5：语音识别新前沿](https://microsoft.ai/news/mai-transcribe-2-5/) ⭐️ 7.2/10

微软发布了 MAI Transcribe 2.5 语音识别模型，在实际业务与开发者工作流中展现出优异性能。该模型解决了准确、高效转录会议音频并进行说话人归属的实际需求，特别适合集成到自定义 CRM 和内部 Agent 工作流中。对于需要处理多语言语音数据的开发团队和企业用户，它是一个值得关注的高效模型选项。

hackernews · gmays · 12月6日 04:03 · [社区讨论](https://news.ycombinator.com/item?id=50780836)

**「背景」** MAI Transcribe 2.5 针对语音识别和说话人归属进行了优化，在微软官方及用户测试中表现突出。

**「实际影响」** 已被日本初创公司等用于将 Microsoft Teams 会议音频通过 S3 接入自定义 CRM，实现高精度的转录与说话人归属。

**「下一步」** 访问微软 AI 官网阅读 MAI Transcribe 2.5 的发布详情。

**「社区讨论」** 社区用户反馈该模型在将 Teams 会议录音整合入自定义 CRM 的用例中表现亮眼，但也有坚持本地化部署（如使用 Whisper）的用户倾向于不调用云服务。

**标签**: `#语音识别`, `#API 集成`, `#Agent 工作流`

---

<a id="item-tech-news-3"></a>
### [Agent 记忆设计的残酷课程](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 8.0/10

本文探讨了 Agent 内存设计的底层逻辑，指出其核心在于通过减少未来不确定性来优化模型表现。文章分析了在设计 Agent 内存和工作流架构时容易陷入的复杂性陷阱，并指出了信息保留的原则。对于致力于构建高效 Agent 架构和优化大模型记忆机制的开发者来说，这篇探讨提供了重要的理论启发。

hackernews · tosh · 12月6日 00:06 · [社区讨论](https://news.ycombinator.com/item?id=50779419)

**「背景」** 随着 Agent 架构的演进，如何设计有效且精简的记忆系统成为工程界讨论的热点。

**「实际影响」** 有助于开发者重新审视 Agent 内存架构设计，避免引入过多的无效复杂性。

**「下一步」** 阅读原文了解关于减少未来不确定性的详细分析。

**「社区讨论」** 作者在评论中表示，该文引发了共鸣，指出当把记忆框架化为减少未来不确定性的信息时，许多内存设计的复杂性便迎刃而解。

**标签**: `#Agent`, `#架构设计`

---

<a id="item-tech-news-4"></a>
### [Minisign 2 发布](https://00f.net/2026/12/04/minisign2/) ⭐️ 4.0/10

介绍了安全签名工具 Minisign 2 的正式发布，并引发了关于多签发布和抗量子密码（PQC）签名的讨论。文章及评论探讨了在实际应用中需要在公钥大小、签名大小以及生成与验证时间之间做出权衡。它适合对底层安全、发布签名和密码学演进感兴趣的技术人员关注。

hackernews · chmaynard · 12月6日 06:49 · [社区讨论](https://news.ycombinator.com/item?id=50781605)

**「背景」** 随着安全威胁演变和抗量子密码学的发展，发布签名工具正面临新的技术升级需求。

**「实际影响」** 为密码学研究和多签发布方案提供了有价值的行业讨论与参考。

**「下一步」** 阅读 00f.net 上的 Minisign 2 发布博客并关注相关安全工具更新。

**「社区讨论」** 评论区中，用户探讨了多签发布方案、将 Minisign 引入 Git 的各种尝试（如 git-signify 和 git-minisign），以及 SLH-DSA 等抗量子签名的优缺点。

**标签**: `#安全性`, `#工具`

---

<a id="item-tech-news-5"></a>
### [我们需要至少第三大移动操作系统选项](https://blog.ovalerio.net/archives/3359) ⭐️ 6.5/10

该文探讨了当前移动操作系统市场缺少第三种选择的现状及必要性。评论中指出，借助 AI 的辅助，在各种不受官方支持的设备上运行如 PostmarketOS 等 Linux 系统的难度已大幅降低。文章引发了关于硬件厂商支持、开源移动系统生态以及应用开发的深度讨论，适合关注移动端未来和开源生态的开发者。

hackernews · brazukadev · 12月5日 19:30 · [社区讨论](https://news.ycombinator.com/item?id=50776982)

**「背景」** 移动操作系统市场长期由两大巨头垄断，推动开源或替代移动系统的尝试一直备受技术社区关注。

**「实际影响」** 突显了 AI 辅助工具在降低非官方设备系统适配门槛方面的潜力。

**「下一步」** 阅读 ovalerio.net 上的原文及 Hacker News 社区的详细讨论。

**「社区讨论」** 评论者认为监管是缺失第三大系统的主要痛点，并提到在 AI 的协助下，仅需数小时便能让 PostmarketOS 在各种不支持的设备上跑通大部分组件。

**标签**: `#移动操作系统`, `#Linux`, `#AI辅助`

---

<a id="item-tech-news-6"></a>
### [本地大模型现在已经足够好用了](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 6.5/10

该文章探讨了当前开源本地大模型（如 Qwen 等）的性能已经达到可以满足日常大部分开发与文本任务需求的实用阶段。Hacker News 社区对此展开了热烈讨论，对比了不同开源模型与云端商业模型（如 Claude 等）在实际工作流中的表现与性价比。它适合所有关注本地部署 LLM 和 AI 辅助开发的开发者关注。

hackernews · potluri · 12月6日 12:32 · [社区讨论](https://news.ycombinator.com/item?id=50783316)

**「背景」** 近期开源权重大模型的推理能力和性能取得了显著进步，推动了本地运行 AI 的可行性。

**「实际影响」** 为希望降低 API 成本或保护隐私的开发者提供了是否转向本地大模型的参考。

**「下一步」** 阅读 potluria.com 的博客原文并评估在本地部署开源模型的硬件需求。

**「社区讨论」** 评论区讨论激烈，有用户分享了使用如 Qwen 等开源模型替代云端订阅的经验，也有用户指出不同体量模型的实际表现存在差异，需要根据具体任务进行权衡。

**标签**: `#本地模型`, `#LLM`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Datasette Agent：用于分析 SQLite 数据的 AI 助手](https://simonwillison.net/2026/Dec/5/datasette-agent/) ⭐️ 9.0/10

Simon Willison 推出了 Datasette Agent，这是一个用于在 SQLite 数据库中分析和探索数据的 AI 助手。该工具能够协助用户进行数据查询、分析，并支持与 Datasette Charts 联动，甚至通过要求助手添加图表批注来解释数据可视化中的空白。对于需要快速探索和分析 SQLite 数据的开发者和数据分析师，它提供了一个直观的互动界面。

rss · Simon Willison \(AI &amp; Tools\) · 12月5日 23:57

**「背景」** Datasette 是 Simon Willison 开发的用于探索和发布数据的知名工具，Datasette Agent 作为其 Advent Calendar 的一部分推出。

**「实际影响」** 通过交互式的 AI 助手降低了 SQLite 数据库的查询与图表可视化门槛。

**「下一步」** 访问 preview 实例并使用 GitHub 登录试用 Datasette Agent。

**标签**: `#Datasette Agent`, `#SQLite`, `#AI 助手`, `#Agent 工作流`

---

<a id="item-tech-blog-2"></a>
### [datasette-llm 0.2a0 发布](https://simonwillison.net/2026/Dec/5/datasette-llm/) ⭐️ 8.0/10

datasette-llm 0.2a0 版本引入了新的 \`datasette llm\` 子命令，从而简化了命令行访问与 API 密钥配置。安装 Datasette Agent 会自动引入该依赖，使所有标准的 LLM 命令均可在 Datasette 中直接调用。对于通过 Homebrew 或 uv 工具安装 Datasette 的用户，该更新解决了 LLM 工具不在 \`$PATH\` 中的痛点。

rss · Simon Willison \(AI &amp; Tools\) · 12月5日 23:12

**「背景」** 此前用户需要直接使用 LLM 工具来进行配置，在某些安装方式下路径配置较为不便。

**「实际影响」** 简化了在 Datasette 生态中配置大模型 API 密钥（如 OpenAI）的命令行工作流。

**「下一步」** 通过命令行尝试使用新的 \`datasette llm keys set\` 子命令配置 API 密钥。

**标签**: `#ai`, `#api-integration`, `#llm`, `#github`

---

<a id="item-tech-blog-3"></a>
### [开源招聘板 OpenJob 新增六家 AI 与智能体公司岗位](https://dev.to/bill_zuo_921a4a2d393c9d32/you-you-liu-jia-gong-si-jia-ru-zhao-pin-ban-qi-zhong-jia-gong-kai-liao-xin-zi-1jfd) ⭐️ 9.0/10

开源招聘板 OpenJob 连续增长，最新一批新增了 Decagon、Parloa、Cresta、Level AI、Gumloop 和 Resolve AI 等六家专注于 AI 智能体和开发者平台的公司岗位。招聘板直接链接到雇主自己的招聘与申请页面，不插手申请流程。对于寻找海外 AI 智能体研发、前线部署及技术负责人职位的求职者，该招聘板提供了直达的高薪岗位信息，其中 Decagon 给出了 20 万至 40 万美元的基本工资。

rss · Dev.to Career \(Resume &amp; Interview\) · 12月6日 16:48

**「背景」** OpenJob 是一个由社区维护、专注于科技和 AI 领域的开源招聘板，近期持续稳定增长。

**「实际影响」** 为求职者提供了 Decagon 等前沿 AI 智能体公司的真实高薪岗位及直接投递链接。

**「下一步」** 访问 OpenJob 查看具体的公司岗位列表并前往雇主页面申请。

**标签**: `#AI 求职`, `#Agent`, `#海外招聘`

---

<a id="item-tech-blog-4"></a>
### [13 种产品与设计岗位的市场真实薪资分析](https://dev.to/zorkyteam/13-product-and-design-roles-and-what-the-market-actually-pays-for-them-ook) ⭐️ 7.0/10

本文分析了 1,286 个设计职位和 2,868 个产品职位的公开薪资数据，探讨了 13 种产品与设计职称对应的薪资水平。研究发现，虽然职称数量大幅膨胀，但市场实际支付依然围绕设计和产品两条主线进行，且 band 内的差异远大于 band 间的差异。对于进行职业规划或了解行业薪资水平的产品和设计从业者，该文提供了宏观的数据参考。

rss · Dev.to Career \(Resume &amp; Interview\) · 12月6日 16:12

**「背景」** 过去十年中，产品和设计岗位的职称从基础的“设计师”和“产品经理”衍生出了十几种细分头衔。

**「实际影响」** 揭示了市场对不同产品和设计职称的实际定价规律，帮助求职者理性看待职称膨胀。

**「下一步」** 阅读文章对照不同国家和职称的薪资中间值以规划职业发展。

**标签**: `#career`, `#product-management`

---

<a id="item-tech-blog-5"></a>
### [使用 plotnine 在 Python 中实现 ggplot 风格的数据可视化](https://realpython.com/ggplot-python/) ⭐️ 6.5/10

本文介绍了如何在 Python 中使用 plotnine 库来进行 ggplot 风格的数据可视化。通过结合图形语法的元素，开发者能够编写出简洁、一致的代码来构建数据图表。对于熟悉 R 语言 ggplot2 语法并希望在 Python 中保持相似数据可视化体验的后端与数据开发人员，这是一个实用的技术指南。

rss · Real Python \(Python &amp; Backend\) · 12月6日 14:00

**「背景」** ggplot 语法源自 R 语言的图形语法（Grammar of Graphics），plotnine 将其移植到了 Python 生态中。

**「实际影响」** 帮助 Python 开发者以更结构化、简洁的语法构建高质量的数据可视化图表。

**「下一步」** 阅读 Real Python 教程并在本地尝试安装 plotnine 编写图表代码。

**标签**: `#Python`, `#数据可视化`

---

<a id="item-tech-blog-6"></a>
### [Python 计时函数的实现方法：监测代码运行耗时的三种方式](https://realpython.com/python-timer/) ⭐️ 7.2/10

本文介绍了在 Python 中监测代码运行耗时的三种方法，分别通过类、上下文管理器和装饰器来构建计时器。文章帮助开发者在需要评估性能或进行基准测试时，方便地测量代码执行速度。对于关注后端性能优化和编写诊断工具的 Python 开发者而言，这提供了实用的代码模式。

rss · Real Python \(Python &amp; Backend\) · 12月6日 14:00

**「背景」** Python 开发者在优化性能时经常需要对代码块进行耗时测量。

**「实际影响」** 为 Python 开发者提供了可复用的类、上下文管理器和装饰器计时实现，提升性能测试效率。

**「下一步」** 阅读原文并尝试在项目中应用上下文管理器或装饰器计时器。

**标签**: `#Python`, `#后端开发`, `#性能优化`

---

<a id="item-tech-blog-7"></a>
### [Python 直方图绘制测验：NumPy、Matplotlib、pandas 与 Seaborn](https://realpython.com/quizzes/python-histograms/) ⭐️ 6.5/10

这是一个针对 Python 直方图绘制知识点的在线测验，涵盖从频率表、NumPy bins 到使用 Matplotlib、pandas 和 Seaborn 绘图的内容。该测验帮助学习者检验自己对 Python 数据可视化基础中直方图相关概念的掌握程度。对于刚接触 Python 数据分析或需要巩固基础的开发者，它是一个有效的自测练习。

rss · Real Python \(Python &amp; Backend\) · 12月6日 12:00

**「背景」** 直方图是数据分析和可视化中的基础图表类型，Python 提供了多种主流类库进行支持。

**「实际影响」** 帮助学习者查漏补缺，加深对 Python 主流数据科学工具栈中直方图绘制的理解。

**「下一步」** 参与 Real Python 测验以测试自己的直方图绘制技能。

**标签**: `#Python`, `#后端`

---

<a id="item-tech-blog-8"></a>
### [使用 pandas 和 NumPy 进行 Python 式数据清洗](https://realpython.com/python-data-cleaning-numpy-pandas/) ⭐️ 6.5/10

该文章介绍了如何利用 pandas 和 NumPy 进行 Python 式的数据清洗与重塑。它帮助开发者解决处理杂乱真实数据集时常见的缺失值处理和列整理问题。通过提供实用的特性与工作流，它非常适合需要处理数据和后端的开发者。读者可以学习到高效操纵表格数据的标准方法。

rss · Real Python \(Python &amp; Backend\) · 12月6日 14:00

**「背景」** 数据清洗是数据科学和后端数据处理流水线中的常见基础环节。

**「实际影响」** 掌握后能提升处理真实数据集时的效率与代码规范性。

**「下一步」** 访问 Real Python 阅读原文并尝试在自己的数据集上运行示例代码。

**标签**: `#python`, `#pandas`, `#backend`

---

<a id="item-tech-blog-9"></a>
### [Talk Python 播客：Hello Python 3.15 及其版本升级话题](https://simonwillison.net/2026/Dec/4/talk-python/) ⭐️ 6.0/10

Simon Willison 作为嘉宾做客 Talk Python 播客节目，与主持人 Michael Kennedy 进行了深入对话。讨论内容涵盖了 Datasette Lite、Datasette Agent 以及关于 Python 3.15 如何让开发者能够开始使用 Python 3.11 的相关思考。该期播客还涉及 PSF 年度募捐以及 PyCon US 2027 提案征集等社区活动。它适合关注 Python 生态动态及 AI 工具链的开发者收听。

rss · Simon Willison \(AI &amp; Tools\) · 12月4日 23:54

**「背景」** Simon Willison 长期活跃于 Python 与 AI 工具开发领域，其观点常引发社区对开源和轻量级数据工具的关注。

**「实际影响」** 增进开发者对 Python 版本演进及 Datasette Agent 等前沿工具应用的理解。

**「下一步」** 点击链接收听 Talk Python 的第 571 期播客节目。

**标签**: `#Python`, `#Datasette`, `#Agent`

---

<a id="item-tech-blog-10"></a>
### [雇佣我而非我的团队：Nick de Jardine 谈如何将 Grafik 运营为一人公司](https://tympanus.net/codrops/2026/12/05/grafik/) ⭐️ 6.5/10

Nick de Jardine 在文章中分享了自己作为一人公司（One-Person Practice）运营 Grafik 工作室的心得体会。内容回溯了从 Commodore 64 和 1996 年 HTML 课程开始，长达十四年的网站设计与构建历程。它探讨了独立设计实践中的独特工作模式，适合独立开发者和自由职业者阅读。

rss · Codrops \(CSS Animations &amp; Design\) · 12月5日 14:07

**「背景」** 文章记录了个人独立运营工作室面对市场和设计的心路历程。

**「实际影响」** 为希望独立接单和开展一人公司业务的从业者提供了难得的实践视角。

**「下一步」** 前往 Codrops 阅读完整访谈文章。

**标签**: `#Indie Hackers`, `#Design`, `#Career`

---

<a id="item-tech-blog-11"></a>
### [工厂方法模式及其在 Python 中的实现](https://realpython.com/factory-method-python/) ⭐️ 6.0/10

该文章深入探讨了 Python 中的工厂方法模式及其具体实现方式。它能够解决对象创建与核心代码紧耦合的问题，提供清晰的组件解析以及重构指导。开发者可以通过学习何时使用它来编写更具扩展性的软件架构。它适合希望提升代码设计质量的 Python 开发者阅读。

rss · Real Python \(Python &amp; Backend\) · 12月6日 14:00

**「背景」** 设计模式是面向对象编程中优化代码结构和降低耦合度的经典方案。

**「实际影响」** 帮助开发者编写出模块化程度更高、更易于维护和扩展的代码。

**「下一步」** 查看 Real Python 的工厂方法教程并尝试在项目中应用该模式。

**标签**: `#Python`, `#设计模式`

---

<a id="item-tech-blog-12"></a>
### [免费平台 damn.academy 现在支持发放可在领英展示的数字签名证书](https://dev.to/tym83/the-free-platform-damnacademy-now-issues-certificates-you-can-add-to-your-linkedin-profile-and-14fj) ⭐️ 6.5/10

免费学习平台 damn.academy 推出了课程完成证书功能，用户在完成所有课程并通过考试后可获得专属证书页面。该平台采用 Ed25519 密钥对每张证书进行数字签名，访问者可以通过公开页面实时验证真伪，并支持一键下载为 PNG/PDF 或添加至领英。所有课程完全免费且无需注册，平台与课程代码均已开源，非常适合 DevOps 学习者和求职者。

rss · Dev.to Career \(Resume &amp; Interview\) · 12月6日 15:17

**「背景」** 技术求职者常需要可信且易于验证的技能证明来增强简历和职业档案。

**「实际影响」** 为自学者提供了无需付费即可获得的防篡改学习成果证明。

**「下一步」** 访问 damn.academy 平台浏览免费 DevOps 课程或查看其开源代码库。

**标签**: `#DevOps`, `#开源`, `#求职`

---

<a id="item-tech-blog-13"></a>
### [Python 中的变量：使用与最佳实践](https://realpython.com/python-variables/) ⭐️ 6.0/10

该文章全面介绍了 Python 中变量的创建、命名规范、动态类型机制、作用域以及类型提示的最佳实践。它通过具体的代码示例帮助开发者避免常见的变量使用误区，编写更具可读性的代码。这篇教程非常适合 Python 初学者以及希望巩固基础知识的开发者阅读。

rss · Real Python \(Python &amp; Backend\) · 12月6日 14:00

**「背景」** 变量是编程语言中最基础的概念，掌握其最佳实践有助于规范后续的软件开发。

**「实际影响」** 帮助新手快速建立规范的 Python 编码习惯和类型意识。

**「下一步」** 阅读 Real Python 的变量指南并练习文中的代码示例。

**标签**: `#Python`, `#后端`

---

<a id="item-tech-blog-14"></a>
### [看得更深：Anton Sokolov 谈记忆、东京与他构建的世界](https://tympanus.net/codrops/2026/12/06/anton-sokolov-look-harder/) ⭐️ 6.0/10

该文章是对东京设计师 Anton Sokolov 的深度访谈，探讨了他在 3D 中维护个人日记、构建自定义工具以及重构那些无法回到的地方的创作理念。它为前端开发者和数字艺术家提供了独特的视觉构建灵感，展示了个人如何通过自主开发工具来实现创意表达。

rss · Codrops \(CSS Animations &amp; Design\) · 12月6日 08:51

**「背景」** 设计师常通过构建数字世界和独立工具来记录记忆与探索视觉边界。

**「实际影响」** 为追求极致前端设计与数字艺术创作的独立开发者提供了审美启发。

**「下一步」** 前往 Codrops 阅读完整的 Anton Sokolov 访谈内容。

**标签**: `#前端`, `#独立开发`

---