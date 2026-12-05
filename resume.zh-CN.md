# 简历：Ariakage（陈佳杰）

## 个人信息

- **姓名**：陈佳杰（Chen Jiajie）
- **常用名 / 昵称**：咏影（Ariakage）
- **年龄**：16 岁
- **所在地**：中国杭州
- **邮箱**：[ariakage@outlook.com](mailto:ariakage@outlook.com) · [ariakage233@gmail.com](mailto:ariakage233@gmail.com)
- **MBTI**：INFP-T
- **代词**：她（想叫什么都可以）
- **社交与媒体**：
  - **哔哩哔哩**：[space.bilibili.com/397468524](https://space.bilibili.com/397468524)
  - **GitHub**：[github.com/Ariakage](https://github.com/Ariakage)
  - **𝕏（Twitter）**：[x.com/Ariakage_](https://x.com/Ariakage_)
  - **个人网站**：[ariakage.com](https://ariakage.com)
  - **Figma**：[figma.com/@Ariakage](https://www.figma.com/@Ariakage)
  - **LinkedIn**：[linkedin.com/in/jiajie-chen-660b2038b](https://www.linkedin.com/in/jiajie-chen-660b2038b)
  - **小红书**：[咏影 Ariakage](https://xhslink.com/m/8b6zlBXYK84)
  - **抖音**：[咏影 Ariakage](https://www.douyin.com/user/MS4wLjABAAAALxZw1hKIPW7_o4HuzBvtc5vkJfpABLlncQW7Ms1g39fXBT_eXXGRj-txaPMl4G6M)
  - **微信公众号**：咏影冥界
  - **Bonjour!**：[bonjour.bio/ariakage](https://bonjour.bio/ariakage)

---

## 个人简介

16 岁的全栈软件工程师与交互设计师，热衷于把好奇心驱动的创意转化为可触摸、可交互的产品，尤其关注虚拟世界、AI 交互、AI Agent Harness 开发和沉浸式交互体验。

- **腾讯云先锋开发者**，受邀参加腾讯云城市峰会。
- 擅长将跨学科构想快速落地为可投入生产的软件。
- 能够高效平衡高中学业与高强度的开源及黑客松工程实践。
- 独立创作者，单个哔哩哔哩视频播放量超过 **20.6 万**。
- 目前在做 **AI 推理框架**（aminfer）与 **AI + 生命科学** 方面的课题。
- 长期志向：深入 **人工智能研究**，以及 **AI + 脑机接口（BCI）/ AI 生命科学** 方向。

---

## 教育经历

- **2025 年 – 2029 年（预计）**
  **杭州市第十一中学（大关校区）**
  - 入学成绩：**全校第三**
  - 校团委暨学生会公关部
  - 校团委摄影社
  - 校团委校园宣传队

- **2022 年 – 2025 年**
  **杭州市三墩中学**
  - 中考文化课得分率：**89.5%**

- **2016 年 – 2022 年**
  **杭州市文一街小学（秀水校区）**

---

## 工作与组织经历

- **2026 年 11 月至今**
  **SoyingTech（Soying Technology Limited）**
  *CEO*

- **2026 年 2 月至今**（首个活跃阶段：2026 年 2 月 – 2026 年 8 月）
  **SR 思锐工作室（SRInternet Studio）**
  *全栈开发工程师、核心成员*（兼职）
  - 负责全栈开发、服务器运维（DevOps）、视觉形象和社区运营。

- **2026 年 1 月至今**
  **_entropy（上海熵序前言教育科技有限公司）**
  *前端开发工程师*（兼职）
  - 负责现代 Web 前端开发及协作类应用功能。

- **2026 年**
  **N1 项目面试**（受原 YC 中国成员[董科含](https://baike.baidu.com/item/%E8%91%A3%E7%A7%91%E5%90%AB/49998920)邀请）

- **2026 年 7 月 – 2026 年 11 月**
  **砾石进化（北京砾石进化信息技术有限责任公司，Gravel Evolution）& MoonStone**
  *技术贡献者、DevOps / 视觉设计师、黑客松联合发起人*（兼职）
  - **联合发起**：MoonStone 2026（北京）、MoonStone DreamUp 2026 上海站及 MoonStone 2027。
  - **媒体与视觉**：执导并制作黑客松开幕式与闭幕式视频（[哔哩哔哩：开幕式](https://www.bilibili.com/video/BV1Uent6LE9J) · [哔哩哔哩：闭幕式](https://www.bilibili.com/video/BV14PHL6GEVS)），并完成整套 Figma 设计系统与视觉素材。
  - **法务与运营**：负责 MoonStone 2026 的法务处理、合规事务与公共关系。
  - **系统工程**：在 MoonStone 2026 至 MoonStone 2027 期间参与开发 [UnitedPass](https://github.com/GravelEvolution/united-pass)（砾石进化的统一通行证与身份认证系统）。

---

## 精选项目

### **核心及进行中的项目**

**aminfer**（2026 年 11 月至今）
面向 Apple Silicon 的本地推理引擎。相较于 llama.cpp 只使用 GPU 与 Metal，本项目还支持**协同调度 CPU P/E 核、SME2、ANE、NAX TensorOps、统一内存与 NVMe**，采用**零拷贝内存、冷专家异步加载、多层投机解码与混合量化**。
- 引擎核心使用 Zig 与 ARMv9.2 SME2 汇编微内核，GPU 内核使用 Metal Shading Language，经 Objective-C 桥接调用 Metal、CoreML 等系统框架，运行时不依赖 Python / PyTorch。
- 提供 CLI、兼容 OpenAI / Anthropic 接口的 HTTP/SSE 服务与 C / Python SDK，支持多 LoRA / DoRA 热加载和可选的 LoopCD 对比解码。
- 完成一轮深度代码审查与修复，为 HTTP 请求、模型文件和 tokenizer 等不可信输入的解析器加入 fuzz 回归测试。
- [GitHub：Ariakage/aminfer](https://github.com/Ariakage/aminfer)

**Soyo Harness（原名 鞘 / Saya Harness）**（2026 年 11 月至今）
使用 Rust 构建的模块化、事件驱动 AI Agent Harness，同时支持编程任务与通用任务，提供 CLI、默认 TUI 和桌面端（Tauri + React，开发中）。
- 为 LLM Agent 提供高性能执行运行时和沙箱环境，用于调用外部工具并编排复杂任务。
- 采用模块化插件架构，支持结构化事件流和状态管理。
- 面向确定性的 Agent 评测与可复现的基准测试框架设计。
- 原生执行默认启用 macOS Seatbelt / Linux Bubblewrap + Seccomp 隔离，网络默认拒绝、经域名白名单代理放行，提供 auto / bypass / manual 三种权限模式。
- 接入 stdio / Streamable HTTP MCP，凭据经授权规则检查后才注入，MCP 任务响应按未完成的任务键校验。
- Goal 与子 Agent 编排：计划持久化、预算实时核算，Goal 租约以接管代次隔离，远程 worker 校验协议头与任务身份，相关运行写入持久事件日志。
- [GitHub：Ariakage/soyo-harness](https://github.com/Ariakage/soyo-harness)

**live2d-agent-kit**（2026 年）
面向 Codex 和 AI Agent 的 Live2D 自动化创作工作流。
- 自动完成从 PSD / PNG 图层拆分，到 Live2D 绑定、网格变形和参数绑定的整条流程。
- 引入实时 WebGL 渲染校验，服务于 Agent 自主交互流程。
- GitHub 获得 66 个 Star（截至 2026 年 12 月）。
- [GitHub：Ariakage/live2d-agent-kit](https://github.com/Ariakage/live2d-agent-kit)

**简儿 Pro（JianerPro）**（2026 年 2 月 – 2026 年 8 月，期间担任核心负责人）
结合 Galgame 式养成机制、情感支持与隐形安全功能的 AI 陪伴应用。
- 2026 年 8 月前担任核心项目负责人和首席架构师，此后因个人事务卸任核心领导职务。
- 开发了高度拟真的 AI 女友角色，具备鲜明的性格变化（傲娇、悠闲、情绪反应丰富）。
- 实现自然语言对话（LLM 集成）、情感记忆引擎、Live2D 形象和实时互动。
- 底层安全系统：被动监测用户活动，发现长时间无活动时触发分级预警。
- 独立构建全栈架构和交互式前端。

**蛋白质模型审计流程（ProteinSplitAudit）**（LEV0 Minicamp 2026 长沙）
*奖项*：**AI + 生命科学赛道冠军**；获提名参加 AI Skillathon 2026（智极松 2026）。
- 2026 年 7 月开始开发该课题。
- 研究传统随机训练 / 测试集划分是否会因序列相似性泄漏而高估蛋白质功能分类模型的泛化能力。
- 构建感知相似性的聚类划分、可复现的评测框架和审计报告。
- 完善课题并制作 WebUI。
- [GitHub：Ariakage/protein-split-audit](https://github.com/Ariakage/protein-split-audit)

**升变（InspireFlow）**（AdventureX 2026 黑客松）
面向创作者的 AI 全生命周期创意协作平台。
*成绩*：AdventureX 2026 作品展示（Gallery）人气 Top 1。
- 队伍：AdvxPlora2026。
- 连接创作者与品牌客户，通过 PAWN AI 将灵感转化为可交付的创意项目。
- 核心模式：可穿戴智能戒指 + 本地隐私 AI + 公开社区共创（Build in Public）。
- 覆盖选题捕捉、文案撰写、视频脚本和商业履约的完整工作流。
- 官网：[advx.uk](https://advx.uk) · [GitHub：AdvxPlora2026/inspire-flow](https://github.com/AdvxPlora2026/inspire-flow) · [AdventureX 作品展示](https://gallery.adventure-x.org/projects/cmrypyu5e000002i9ojv43inb)
- 演示视频：[哔哩哔哩 第 1 部分](https://www.bilibili.com/video/BV16z3u6oE5G) · [哔哩哔哩 第 2 部分](https://www.bilibili.com/video/BV1aa3b6PEDt)

**Moonshot48（26.2）第 9 组「磁习 Mag」**（2026 年 2 月）
以“磁吸”UI 理念为核心的轻量化手势驱动学习平台。
- 在 Moonshot48 26.1 中担任第 9 组「磁习 Mag」主要开发者、文书。
- 取消传统导航栏，用户从屏幕边缘滑动即可唤出上下文相关的 AI 信息卡片。
- 集成用于发现学习内容的关键词联想、基于 NFC 的社交打卡，以及“稍后搜索”剪藏工具。
- [GitHub：Ariakage/Mag](https://github.com/Ariakage/Mag)

**PointShift**（BuilderUP 杭州 2606）
*成绩*：在 BuilderUP 杭州站获得 4 支队伍支持。
- 一款精准操作互动游戏，通过鼠标操控和小数点移动来诠释“Point.”主题。
- 网站：[ariakage.com/pointshift](https://ariakage.com/pointshift/) · [GitHub：Ariakage/PointShift](https://github.com/Ariakage/PointShift)

**声音照妖镜（VBTI - Voice Personality Mirror）**（NextStep2026 武汉，硬着陆火星队）
- 分析 60 秒语音录音，计算声音反差与戏剧张力，并将用户映射到一张“演员人格卡”。
- [GitHub：lggyx/EchoID](https://github.com/lggyx/EchoID)

**SR 思锐工作室内部成员中心与 srmember-django**（2026 年）
- 面向工作室成员的效率与管理平台（Django 后端 + Next.js 前端）。
- 包含数字名片系统 SRCard、医疗健康工具集（20 余种计算器）、40 余种站长工具，以及与飞书双向同步的 Wiki。
- [GitHub：Ariakage/srmember-django](https://github.com/Ariakage/srmember-django)

**食べ友（TaberuMate）**（2026 年）
- 跨境美食旅行伴侣 Web 应用，通过扫描二维码翻译点餐内容。
- [GitHub：Ariakage/taberu-mate](https://github.com/Ariakage/taberu-mate)

**ikat-skill**（2026 年 11 月）
- 低 Token 消耗的代码库表征 Skill，为编程 Agent 生成确定性的本地索引、长度受限的摘要和有证据支撑的 Mermaid 图。
- [GitHub：Ariakage/ikat-skill](https://github.com/Ariakage/ikat-skill)

**KiguFit**（2026 年 9 月）
- 使用 Swift 开发的 iOS 应用，利用 iPhone 的面容组件帮助用户确认头壳尺寸，以及头壳 OBJ 模型是否合适。
- [GitHub：Ariakage/kigufit-ios](https://github.com/Ariakage/kigufit-ios)

**月读虚拟 AI 主播（Yuedu Virtual AI VTuber）**（2026 年 2 月至今）
- 以《超时空辉耀姬！》中的“月读”概念为原型的实时互动 Live2D AI 虚拟主播。
- 实现自主对话、Live2D 动作合成，以及 VRChat 集成架构。

---

## 黑客松与活动足迹

- **Moonshot48 26.1 与 26.2**（第 9 组「磁习 Mag」；26.1 担任主要开发者、文书）
- **BuilderUP 杭州 2606**（PointShift，获得 4 支队伍支持）
- **BuilderUP 杭州 2607**
- **NextStep2026 武汉 / 湖北**（硬着陆火星队，VBTI）
- **LEV0 Minicamp 2026 长沙**（ProteinSplitAudit，**赛道冠军**）
- **AdventureX 2026**（升变 InspireFlow，队伍 AdvxPlora2026，创作者 AI 协作平台）
- **AI Skillathon（智极松）2026**
- **MoonStone 黑客松系列**（MoonStone 2026（北京）、MoonStone DreamUp 2026 上海站及 MoonStone 2027 联合发起人；视频导演与视觉负责人）

---

## 奖项与成就

### **计算机科学与技术**
- **2026 年**：LEV0 Minicamp 长沙 2026 黑客松 **AI + 生命科学赛道冠军**（*ProteinSplitAudit*）
- **2026 年**：智极松 2026（AI Skillathon 2026）**晋级半决赛**（后期主动放弃）
- **2026 年**：AdventureX 2026 作品展示（Gallery）人气 Top 1（*InspireFlow*）
- **2026 年**：BuilderUP 杭州站 2606（*获得 4 支队伍支持*）
- **2026 年**：全国计算机等级考试（NCRE）二级
- **2025 年**：杭州市中小学生科技节编程挑战赛 **三等奖**
- **2025 年**：全国计算机等级考试（NCRE）一级
- **2025 年**：CSP-S 参赛选手
- **2024 年**：CSP-J 参赛选手
- **2022 年**：第 22 届西湖区学生信息素养提升实践活动 **三等奖**
- **2022 年**：微软 MTA 国际认证：**安全基础 / 网络安全**
- **2021 年**：第 18 届全国中小学信息技术创新与实践大赛（NOC）**全国二等奖**
- **2021 年**：第 21 届西湖区中学生电脑制作活动 **一等奖**
- **2021 年**：2021 年西湖区科技节 **三等奖**
- **2021 年**：微软 MTA 国际认证：**Python 编程入门**
- **2021 年**：青少年人工智能技术水平测试（一至二级）

### **内容创作、文学与艺术**
- **哔哩哔哩**：单个视频播放量超过 **20.6 万**
- **2025 年**：“阅·读者杯”青少年文学创作大赛 **一等奖**
- **普通话水平测试**：二级乙等
- **2025 年**：BMD 达芬奇 Resolve 18 官方认证调色师
- **2025 年**：BMD 达芬奇 Resolve 19 初级认证
- 欧洲开放大学国家地理摄影专业证书
- 中国民用航空局（CAAC）轻型无人机理论合格证

---

## 技术技能

- **核心语言**：Python、Rust、Zig、Go、C++、C#、Java、PHP、JavaScript、TypeScript、SQL、Bash
- **前端与 UI/UX**：Next.js、React、Vue.js、HTML5、CSS3、Tailwind CSS、Soft UI、Figma、Pixso、即时设计（js.design）
- **AI 与系统**：AI Agent Harness（Soyo Harness，原名鞘 Saya）、Apple Silicon 本地推理（Metal / SME2 / CoreML）、LLM 集成、计算机视觉（CV）、PyTorch、数据泄漏审计、Live2D 绑定 / WebGL
- **后端与云**：Flask、Django、Go-Iris、Linux、Docker、宝塔面板、Cloudflare CDN、GitHub Actions / CI/CD 工作流
- **跨平台与游戏开发**：Flutter、uni-app、Unity 2D、Phaser.js
- **硬件与物联网**：PCB 布局、电路设计、原理图绘制与焊接、PlatformIO
- **媒体与音视频**：达芬奇 Resolve 18/19（调色）、Lightroom、Camera Raw、视频剪辑与动态图形

---

## 其他信息

- **语言**：中文（母语）；英语（可阅读技术文档和文献）；日语（基础日常交流）
- **兴趣**：虚拟世界构建、AI Agent 自主性、跨 IP 联动、街头摄影、风光摄影、飞行（新手飞手）、文学创作
