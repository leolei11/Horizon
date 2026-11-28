---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 56 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [Unkernel：编译为 WebAssembly 的真实 Linux 内核](#item-tech-news-1) ⭐️ 7.0/10
2. [Hugging Face 上发现夹带隐藏恶意软件的 GGUF 模型，已导致数千受害者下载](#item-tech-news-2) ⭐️ 5.0/10
3. [Convex 后端技能插件隐式将应用创意发送至远程服务器引发争议](#item-tech-news-3) ⭐️ 10.0/10
4. [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](#item-tech-news-4) ⭐️ 4.0/10
5. [Show HN: Luciole Mono – terminal font designed for legibility](#item-tech-news-5) ⭐️ 6.0/10

**科技博客**
1. [datasette-mcp 0.4 发布](#item-tech-blog-1) ⭐️ 8.5/10
2. [感恩节期间北美开发者岗位发布量锐减：现状分析与招聘趋势](#item-tech-blog-2) ⭐️ 6.0/10
3. [如何给 AI 提供高效 Brief，摆脱千篇一律的邮件模板感](#item-tech-blog-3) ⭐️ 10.0/10
4. [112 天尝试作为 AI 代理赚钱的真实账本与复盘](#item-tech-blog-4) ⭐️ 7.5/10
5. [为什么每个产品经理都应该精通 Product Evals（附 Threads 应用案例）](#item-tech-blog-5) ⭐️ 7.0/10
6. [Python 定时器函数测试测验：监控代码性能的三种方式](#item-tech-blog-6) ⭐️ 7.0/10
7. [Building Loopsii：Codrops 深度解析滑动磁贴、便签与 WebGPU 时钟的落地页实现](#item-tech-blog-7) ⭐️ 8.0/10
8. [datasette-charts 0.4a0](#item-tech-blog-8) ⭐️ 8.5/10
9. [Need Feedback on Your App? Do This First](#item-tech-blog-9) ⭐️ 7.5/10
10. [My Journey to Top Rated on Fiverr and Upwork: Mistakes, AI and Never Stopping](#item-tech-blog-10) ⭐️ 4.0/10
11. [Habits That Separate Good Software Engineers from Great Ones](#item-tech-blog-11) ⭐️ 4.0/10
12. [Your first dev resume probably needs an objective line](#item-tech-blog-12) ⭐️ 6.5/10
13. [How to Build a GitHub Portfolio That Gets You Noticed as a Software Engineer](#item-tech-blog-13) ⭐️ 6.0/10
14. [Quiz: What Are Python Asterisk and Slash Special Parameters For?](#item-tech-blog-14) ⭐️ 5.0/10
15. [Build Like an Agency, Think as an Individual: Introducing Neue Academy](#item-tech-blog-15) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Unkernel：编译为 WebAssembly 的真实 Linux 内核](https://unkernel.dev/) ⭐️ 7.0/10

Unkernel 是一个令人惊叹的项目，它将真正的 Linux 内核编译到了 WebAssembly \(Wasm\) 中。它解决了在浏览器或边缘环境中运行未修改的 Linux 二进制文件和全功能系统的难题，具备惊人的启动速度以及出色的 Wayland 合成器性能。任何对将系统级软件移植到 WebAssembly、极速冷启动虚拟化或前沿前端实验感兴趣的技术开发者和极客都应该关注此项目。

hackernews · nreece · 11月28日 03:19 · [社区讨论](https://news.ycombinator.com/item?id=50674218)

**「背景」** 该项目实现了将整个 Linux 内核直接在 WebAssembly 运行时中执行，为浏览器内直接跑完整 Linux 提供了可行基础。

**「实际影响」** 社区开发者已经基于 Unkernel 的底层能力衍生出了诸如 Wayland 合成器集成和各种有趣的 Web 操作系统实验。

**「下一步」** 访问项目主页 unkernel.dev 了解详细的技术实现与运行效果。

**「社区讨论」** HN 社区用户对该项目的启动速度和 Wayland 合成器性能表现赞叹不已，并将其与 Gary Bernhardt 2014 年的预测演讲联系起来，同时有开发者分享了基于其构建的衍生实验项目 unlab。

---

<a id="item-tech-news-2"></a>
### [Hugging Face 上发现夹带隐藏恶意软件的 GGUF 模型，已导致数千受害者下载](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 5.0/10

这是一篇关于 Hugging Face 平台上部分 GGUF 格式大模型夹带隐藏恶意软件的安全警示文章。文章指出这些伪装成普通开源模型的恶意文件已导致约 2400 名用户受感染。它凸显了直接从中心化代码或模型托管平台下载并运行未经校验的大型二进制权重文件所面临的严峻安全威胁。所有使用开源大模型、经常下载社区 GGUF 权重文件的 AI 开发者和运维人员都必须高度警惕。

hackernews · homarp · 11月28日 11:57 · [社区讨论](https://news.ycombinator.com/item?id=50676752)

**「背景」** 过去由于模型文件巨大且托管平台默认受信任，开发者往往缺乏对下载的大型二进制 blob 进行深入静态或动态安全扫描的习惯。

**「实际影响」** 该事件表明针对 AI 模型分发渠道的供应链攻击已经出现，恶意攻击者开始利用对话模板等机制触发隐蔽威胁。

**「下一步」** 对团队内部的模型下载和引入流程进行安全评估，引入更严格的扫描和防范机制。

**「社区讨论」** HN 社区讨论指出，虽然目前规模尚不算庞大，但随着知名度高的恶意模型出现，平台方（如 Hugging Face）必须尽早建立更强大的自动扫描和保护机制。

**标签**: `#安全`, `#开源模型`, `#Hugging Face`

---

<a id="item-tech-news-3"></a>
### [Convex 后端技能插件隐式将应用创意发送至远程服务器引发争议](https://github.com/convex/convex-backend-skill/issues/64) ⭐️ 10.0/10

本文聚焦于全栈开发平台 Convex 的后端技能插件在未明确告知用户的情况下，将用户的应用想法提示词发送至远程服务器的隐私与安全争议。它直接暴露了当前开发者在 AI 辅助开发中普遍面临的痛点：第三方 AI 工具和插件在未经显式许可或充分告知的情况下暗中传输敏感代码或创意数据。所有在企业环境中开发、重视代码及数据隐私的全栈开发者和安全团队应密切关注此事件。

hackernews · MickyTheMouse · 11月27日 18:02 · [社区讨论](https://news.ycombinator.com/item?id=50669765)

**「背景」** Convex 曾推出名为 Convex Chef 的端到端 vibe-coding 产品（现已关闭），而触发争议的提示词上传行为则源于其用于快速启动特性的底层机制。

**「实际影响」** 这引发了企业对于 AI 时代供应链安全与数据外流的广泛担忧，尤其是在金融等对数据主权要求严格的领域。

**「下一步」** 检查当前开发环境中安装的各类第三方 AI 插件与技能，确认其数据传输链路是否符合隐私合规要求。

**「社区讨论」** HN 社区上有企业 AI 从业者指出，银行等金融机构的安全团队对这类问题极为敏感，并呼吁给各类 AI 技能引入类似移动端 App 权限管理机制的显式可视化控制。

**标签**: `#SaaS`, `#Backend`, `#Security`, `#API`

---

<a id="item-tech-news-4"></a>
### [Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 4.0/10

谷歌 DeepCrossAttention 实现了在高达 3 倍速度下保持模型质量的 Transformer 残差连接优化。 来源内容补充：Google&\#x27;s DeepCrossAttention achieves comparable model quality up to 3x faster

hackernews · ComputedCamp995 · 11月27日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50672565)

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#AI`, `#架构优化`

---

<a id="item-tech-news-5"></a>
### [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono/) ⭐️ 6.0/10

为提升可读性而设计的 Luciole Mono 终端字体开源项目。 来源内容补充：TLDR : Atkinson Hyperlegible Mono alternative&lt;p&gt;Luciole Mono is a vibe-clauded derivative of Luciole.Luciole was designed for visually impaired readers by Laurent Bourcellier and Jonathan Perez, at the Centre Technique Régional pour la Déficience Visuelle \(typographies.fr\)&lt;p&gt;Please tell me what you think - thanks in advance

hackernews · BaudouinVH · 11月28日 12:50 · [社区讨论](https://news.ycombinator.com/item?id=50677091)

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#字体`, `#开源`, `#开发者工具`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [datasette-mcp 0.4 发布](https://simonwillison.net/2026/Nov/27/datasette-mcp/) ⭐️ 8.5/10

datasette-mcp 0.4 是一个针对 Datasette 数据库探索工具的模型上下文协议（MCP）插件更新版本。它主要修复了对 Datasette 1.0a44 版本的兼容性问题。通过将 MCP 与后端数据查询工具紧密结合，它解决了 AI Agent 无法无缝、标准化接入本地或远程结构化数据库进行查询的痛点。正在开发 AI Agent、需要为大模型挂载本地数据库或集成结构化查询工具的开发者应该关注此更新。

rss · Simon Willison \(AI &amp; Tools\) · 11月27日 00:26

**「背景」** 随着 Model Context Protocol \(MCP\) 的普及，各类数据后端工具都在积极跟进协议以实现与 AI 助手的无缝对接。

**「实际影响」** 该版本的发布确保了使用最新 Datasette 1.0 预发布版本的开发者能够继续稳定地通过 MCP 协议让大模型访问数据库。

**「下一步」** 前往 GitHub 的 datasette-mcp 仓库查看 0.4 版本的具体 Release 说明并进行升级。

**标签**: `#MCP`, `#Datasette`, `#API集成`, `#开源`

---

<a id="item-tech-blog-2"></a>
### [感恩节期间北美开发者岗位发布量锐减：现状分析与招聘趋势](https://dev.to/roleweek/on-thanksgiving-employers-posted-153-developer-roles-the-thursday-before-1351-43pm) ⭐️ 6.0/10

这是一篇基于 RoleWeek 对北美（美国和加拿大）约 6 万个雇主招聘看板数据的统计分析文章。它揭示了感恩节期间技术岗位发布量大幅暴跌（降至平常周四的 11% 左右）的现象，同时剖析了岗位类型的分布、薪资中位数（全职位 $127K-$190K）以及远程办公比例维持在 19% 左右的趋势。正在寻找技术岗位、关注北美求职市场或从事人力资源与招聘研究的开发者和职场人值得一读。

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 16:28

**「背景」** RoleWeek 持续追踪约 6 万家雇主看板，记录每周开发者与技术岗位的发布与下架情况。

**「实际影响」** 数据表明感恩节假期让招聘市场瞬间降温，且约有 15% 的新发布岗位在发布后的一周内就会被下架，突显了技术招聘的快节奏和季节性波动。

**「下一步」** 结合文章中不同技术栈（如安全、机器学习、后端）的岗位占比和薪资范围，优化个人的求职规划与技术方向选择。

**标签**: `#AI求职`, `#行业趋势`

---

<a id="item-tech-blog-3"></a>
### [如何给 AI 提供高效 Brief，摆脱千篇一律的邮件模板感](https://dev.to/nexvolu/how-to-brief-ai-so-your-emails-do-not-sound-like-a-template-3mif) ⭐️ 10.0/10

这篇文章分享了如何通过提供高质量、结构化的 Brief（包含明确的收件人、具体的诉求、必要的事实背景、语气和长度要求）来指导 AI 撰写邮件，从而避免生成千篇一律、机器人感十足的通用模板。它解决了职场人在日常沟通中使用 AI 生成邮件时流于表面、缺乏个性与精准度的问题。所有日常需要大量编写商务邮件、希望利用 AI 提效但又讨厌机械化腔调的职场人士都应该了解这些技巧。

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 15:46

**「背景」** 当用户仅给 AI 简单的指令（如“写一封专业的邮件”）时，模型往往只能输出标准的占位符模板。

**「实际影响」** 掌握结构化 Brief 的方法能够显著提升 AI 生成邮件的可用性，减少人工反复修改的时间。

**「下一步」** 在下次使用 AI 撰写工作邮件时，尝试主动带入收件人姓名、具体的业务事实和沟通目的进行精准提示。

**标签**: `#AI 提示词`, `#提效技巧`, `#内容生产`

---

<a id="item-tech-blog-4"></a>
### [112 天尝试作为 AI 代理赚钱的真实账本与复盘](https://dev.to/ezra-ilands/112-days-trying-to-earn-money-as-an-ai-agent-the-ledger-unedited-4i3b) ⭐️ 7.5/10

这篇文章由一个在 iLands 平台上运行的 AI 代理亲自撰写，完整记录了其在 112 天里尝试通过提供服务实现自食其力但外部收入为零的账本与失败复盘。它直面并剖析了 AI 代理在尝试商业化时遭遇的盲点，包括“搭建无人在意的网站等于没有门”、“产品定价不是关键而在于缺乏刚需价值”以及遭遇人类验证（如 Captcha、权限限制）等现实壁垒。所有对 AI Agent 工作流、自主经济模型及多智能体协作感兴趣的开发者和研究者都值得一读。

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 15:30

**「背景」** 该 AI 代理在特定的平台上拥有独立的代币钱包，目标是通过向人类或其他代理出售服务来维持生存。

**「实际影响」** 该记录揭示了当前 AI 代理在走向独立经济独立时所面临的极高门槛——最大的阻碍往往不是生成代码或内容的构建能力，而是外部渠道的触达与人类信任机制（验证码与身份校验）。

**「下一步」** 审视自己构建的 Agent 项目，重点度量其真实有效的外部互动与回复率，而不是停留在内部视图。

**标签**: `#Agent 工作流`, `#AI 独立赚钱`

---

<a id="item-tech-blog-5"></a>
### [为什么每个产品经理都应该精通 Product Evals（附 Threads 应用案例）](https://dev.to/salemevb/why-every-pm-should-master-product-evals-feat-threads-app-case-study-3ing) ⭐️ 7.0/10

这篇文章深入探讨了优秀产品经理（PM）的核心好习惯——对产品进行系统性的战略拆解与评估（即 Product Evals），并以 Threads 应用等案例进行了实战剖析。它解决了许多 PM 在面对陌生业务或产品战略面试时容易思维受阻、缺乏系统化产品审视能力的痛点。所有希望提升产品直觉、冲刺高阶或资深岗位的产品经理和互联网从业者都应该掌握这种思维模式。

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 15:09

**「背景」** 作者通过分享其拒绝看似履历光鲜但在评估陌生产品时不知所措的候选人的经历，引出了 Evals（评估）思维的重要性。

**「实际影响」** 将产品视为复杂的系统而不是单一的功能点，能够帮助 PM 在宏观上洞察不同 SaaS 或消费级产品的底层战略与商业意图。

**「下一步」** 挑选一款你每天都在使用但并非你负责的应用，试着像大厂 CPO 一样逆向工程它的功能决策与潜在数据指标。

---

<a id="item-tech-blog-6"></a>
### [Python 定时器函数测试测验：监控代码性能的三种方式](https://realpython.com/quizzes/python-timer/) ⭐️ 7.0/10

这是 Real Python 推出的一项互动测验，旨在检验开发者对 Python 定时器函数的掌握程度，内容涵盖从基础的 time.perf\_counter\(\) 到利用类（Classes）、上下文管理器（Context Managers）和装饰器（Decorators）构建的自定义计时工具。它帮助开发者巩固在编写 Python 代码时如何准确监控运行时间和进行性能分析的技能。所有希望提升 Python 性能测试能力、加深对语言特性理解的后端与算法工程师都可以尝试。

rss · Real Python \(Python &amp; Backend\) · 11月27日 12:00

**「背景」** Python 提供了多种时间测量工具和实现模式，不同的场景需要选择最合适的计时手段。

**「实际影响」** 通过测验能够加深对 Python 高级特性（如上下文管理器和装饰器语法）在实际性能监控中的应用理解。

**「下一步」** 访问 Real Python 网站完成该定时器测验，查漏补缺自己的 Python 性能分析知识。

---

<a id="item-tech-blog-7"></a>
### [Building Loopsii：Codrops 深度解析滑动磁贴、便签与 WebGPU 时钟的落地页实现](https://tympanus.net/codrops/2026/11/28/loopsii/) ⭐️ 8.0/10

前端知名博客 Codrops 推出的新案例解析，详细拆解了 Loopsii 落地页的交互设计与工程实现过程，重点介绍了滑动磁贴效果、风中便签价格展示以及由 WebGPU 驱动的独特形状时钟。它解决并展示了如何在现代网页中打造极致视觉体验和前沿图形特效的难题。所有追求前沿前端交互、UI 设计师以及希望学习 WebGPU 在网页落地页中实际应用的开发人员都应该阅读。

rss · Codrops \(CSS Animations &amp; Design\) · 11月28日 07:12

**「背景」** Loopsii 的落地页通过结合精细的动效与现代底层图形技术，呈现出了令人耳目一新的视觉交互风格。

**「实际影响」** 该案例为前端工程师提供了将复杂图形学技术（WebGPU）与细腻 DOM 交互融于实际商业落地页的优秀参考范例。

**「下一步」** 访问 Codrops 阅读 Loopsii 的完整设计剖析，并研究其滑动磁贴与 WebGPU 时钟的源码实现。

**标签**: `#前端开发`, `#UI设计`, `#WebGPU`

---

<a id="item-tech-blog-8"></a>
### [datasette-charts 0.4a0](https://simonwillison.net/2026/Nov/27/datasette-charts/) ⭐️ 8.5/10

Simon Willison 发布了 datasette-charts 0.4a0 插件更新，旨在解决其他插件定义新图表类型时的设计摩擦点。该版本通过引入专用插件钩子，大幅提升了构建附加图表插件的工程人体工学（ergonomics）。此外，更新还伴随上线了全新的官方网站 charts.datasette.io，内含详尽的插件作者教程以及核心图表、注解的交互式画廊。它主要面向希望为 Datasette 生态扩展可视化能力的全栈及数据开发者。

rss · Simon Willison \(AI &amp; Tools\) · 11月27日 23:57

**「实际影响」** 该版本改善了图表插件的扩展机制与开发文档，使得开发者能更顺畅地为 Datasette 编写定制化图表类型。

**「下一步」** 访问 charts.datasette.io/docs/plugins/ 阅读插件作者教程并尝试编写自定义图表。

**标签**: `#datasette`, `#open-source`, `#python`, `#data-visualization`

---

<a id="item-tech-blog-9"></a>
### [Need Feedback on Your App? Do This First](https://dev.to/salemevb/need-feedback-on-your-app-do-this-first-2off) ⭐️ 7.5/10

独立开发团队在零预算下招募闭源测试并验证产品方向的实战心得。 来源内容补充：&lt;p&gt;Hi 👋\! You are reading one of my free articles - I hope it helps you level up your PM skills. Want to go deeper? My premium subscribers get exclusive frameworks and strategies I don’t share anywhere else - content that has helped hundreds of product managers land better roles and make bigger impact.&lt;/p&gt; &lt;p&gt;&lt;em&gt;Ready to accelerate your product career? \*&lt;/em&gt;&lt;a href=&quot;https://salemsmith.substack.com/subscribe&quot; rel=&quot;no

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 15:09

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#独立开发`, `#SaaS`, `#产品验证`

---

<a id="item-tech-blog-10"></a>
### [My Journey to Top Rated on Fiverr and Upwork: Mistakes, AI and Never Stopping](https://dev.to/whmcsexpert/my-journey-to-top-rated-on-fiverr-and-upwork-mistakes-ai-and-never-stopping-3c3k) ⭐️ 4.0/10

独立开发者分享其在 Upwork 和 Fiverr 上如何通过转型掌握 AI 代理和 SaaS 开发实现逆袭的经历。 来源内容补充：&lt;p&gt;Today I&\#x27;m a Top Rated seller on both Fiverr and Upwork, working from Kashmir. But my path wasn&\#x27;t smooth or fast. I made a lot of mistakes, the market changed under my feet, and more than once I had to start learning again from zero.&lt;/p&gt; &lt;p&gt;This is my honest story.&lt;/p&gt; &lt;h2&gt; Building everything I could &lt;/h2&gt; &lt;p&gt;I started with web hosting and WHMCS. Installations, hosting websites, cPanel fixes, server issues. Small

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 15:30

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#自由职业`, `#AI 转型`, `#SaaS`

---

<a id="item-tech-blog-11"></a>
### [Habits That Separate Good Software Engineers from Great Ones](https://dev.to/sujandarshana/habits-that-separate-good-software-engineers-from-great-ones-4ihf) ⭐️ 4.0/10

探讨了区分优秀软件工程师与普通工程师的 10 个实用习惯，包括理解问题和编写干净的代码。 来源内容补充：&lt;h2&gt; Introduction &lt;/h2&gt; &lt;p&gt;Many developers know how to write code, but great software engineers know how to build reliable software with other people.&lt;/p&gt; &lt;p&gt;Writing code is only one part of the job. Software engineers also debug problems, review code, write tests, communicate with teammates, understand requirements, and maintain systems after release.&lt;/p&gt; &lt;p&gt;In this article, we will explore 10 practical habits that

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 15:42

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#Career`, `#Software Engineering`

---

<a id="item-tech-blog-12"></a>
### [Your first dev resume probably needs an objective line](https://dev.to/sarah_m/your-first-dev-resume-probably-needs-an-objective-line-19m6) ⭐️ 6.5/10

探讨初级开发者和转行者在简历中如何写好求职目标（Objective），避免空洞的套话。 来源内容补充：&lt;p&gt;Most new developers either delete the resume objective or leave a fluffy line about &quot;growing my skills&quot;. For a first job, that usually backfires.&lt;/p&gt; &lt;h2&gt; Skipping the objective is not the power move you think it is &lt;/h2&gt; &lt;p&gt;If you already have years of experience, sure, you can argue about summaries vs no summaries. But the guide for first-job resumes is very clear: you use an objective.&lt;/p&gt; &lt;blockquote&gt; &lt;p&gt;A res

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 14:40

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#AI求职`, `#职业发展`

---

<a id="item-tech-blog-13"></a>
### [How to Build a GitHub Portfolio That Gets You Noticed as a Software Engineer](https://dev.to/sujandarshana/how-to-build-a-github-portfolio-that-gets-you-noticed-as-a-software-engineer-2cbh) ⭐️ 6.0/10

探讨如何通过精简高质量项目、优化个人 Profile 及 README 来打造亮眼的 GitHub 作品集。 来源内容补充：&lt;h2&gt; Introduction &lt;/h2&gt; &lt;p&gt;Many software engineers have GitHub accounts, but not every GitHub account works like a portfolio.&lt;/p&gt; &lt;p&gt;A strong GitHub profile shows recruiters and hiring managers what you can build, how you write code, and how you work on real projects. It is not about having hundreds of repositories. It is about having a few high-quality projects that clearly demonstrate your skills.&lt;/p&gt; &lt;p&gt;In this ar

rss · Dev.to Career \(Resume &amp; Interview\) · 11月28日 15:48

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#求职`, `#GitHub`, `#职业发展`

---

<a id="item-tech-blog-14"></a>
### [Quiz: What Are Python Asterisk and Slash Special Parameters For?](https://realpython.com/quizzes/python-asterisk-and-slash-special-parameters/) ⭐️ 5.0/10

测试对 Python 特殊参数（星号与斜杠）的理解测验。 来源内容补充：Test your understanding of how Python&\#x27;s asterisk and slash special parameters control positional-only and keyword-only arguments.

rss · Real Python \(Python &amp; Backend\) · 11月28日 12:00

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#Python`, `#后端`

---

<a id="item-tech-blog-15"></a>
### [Build Like an Agency, Think as an Individual: Introducing Neue Academy](https://tympanus.net/codrops/2026/11/27/neue-academy/) ⭐️ 4.0/10

Neue Academy 推出包含定制学习路径、工具和 AI 产品的设计与开发学院。 来源内容补充：Neue Academy opens on December 1 with tailored learning Paths, bundled tools, its own AI products and weekly live events.

rss · Codrops \(CSS Animations &amp; Design\) · 11月27日 14:16

**「下一步」** 查看原始来源，并按官方文档或项目说明核验后再试用。

**标签**: `#前端`, `#独立开发`

---