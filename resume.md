# Resume — Ariakage (陈佳杰)

## Personal Information

- **Name**: Chen Jiajie (陈佳杰)
- **Preferred Name / Nickname**: Ariakage (咏影)
- **Age**: 16
- **Location**: Hangzhou, China (杭州)
- **Emails**: [ariakage@outlook.com](mailto:ariakage@outlook.com) · [ariakage233@gmail.com](mailto:ariakage233@gmail.com)
- **MBTI**: INFP-T
- **Pronouns**: she/her (call me whatever you like)
- **Social & Media**:
  - **Bilibili**: [space.bilibili.com/397468524](https://space.bilibili.com/397468524)
  - **GitHub**: [github.com/Ariakage](https://github.com/Ariakage)
  - **𝕏 (Twitter)**: [x.com/Ariakage_](https://x.com/Ariakage_)
  - **Website**: [ariakage.com](https://ariakage.com)
  - **LinkedIn**: [linkedin.com/in/jiajie-chen-660b2038b](https://www.linkedin.com/in/jiajie-chen-660b2038b)
  - **Bonjour!**: [bonjour.bio/ariakage](https://bonjour.bio/ariakage)

---

## Personal Profile

A 16-year-old full-stack software engineer and interaction designer with an ardent passion for transforming curious concepts into tangible, interactive products. Especially enthusiastic about virtual worlds, AI interaction, AI Agent Harness development, and immersive interactive experiences.

- **Tencent Cloud Developer Pioneer** (腾讯云先锋开发者), invited attendee at Tencent Cloud City Summit.
- Skilled at rapidly translating cross-disciplinary concepts into production-ready software.
- High-efficiency balance between high school academics and intensive open-source / hackathon engineering.
- Independent creator with a single Bilibili video achieving over **206,000 views**.
- Long-term aspiration: Advancing into **AI research** and **AI + BCI (Brain–Computer Interfaces / AI Life Sciences)**.

---

## Education

- **2025 – (Expected) 2029**  
  **Hangzhou No. 11 High School (杭州市第十一中学 - 大关校区)**  
  - High School Entrance Examination: **Ranked 3rd school-wide** (入学成绩全校第三)  
  - Public Relations Department, Communist Youth League Committee & Student Union  
  - Photography Club, Communist Youth League Committee  
  - Campus Publicity Team, Communist Youth League Committee  

- **2022 – 2025**  
  **Sandun Middle School, Hangzhou (杭州市三墩中学)**  
  - High School Entrance Academic Exam Score Rate: **89.5%**  

- **2016 – 2022**  
  **Wenyi Street Primary School, Hangzhou (杭州市文一街小学 - 秀水校区)**  

---

## Experience

- **Nov 2026 – Present**  
  **SoyingTech (Soying Technology Limited)**  
  *CEO*  

- **Feb 2026 – Present** (Initial active phase: Feb 2026 – Aug 2026)  
  **SRInternet Studio (SR思锐工作室)**  
  *Full-Stack Developer & Core Team Member*  
  - Handled full-stack development, server operations & maintenance (DevOps), visual identity, and community operations.

- **Jan 2026 – Present**  
  **_entropy (上海熵序前言教育科技有限公司)**  
  *Frontend Developer*  
  - Modern web frontend development and collaborative application features.

- **2026**  
  **N1 Project Interview** (invited by [Kehan Dong](https://baike.baidu.com/item/%E8%91%A3%E7%A7%91%E5%90%AB/49998920), former YC China member)

- **Jul 2026 – Nov 2026**  
  **Gravel Evolution (北京砾石进化信息技术有限责任公司) & MoonStone**  
  *Technical Contributor, DevOps / Visual Designer & Hackathon Co-Initiator*  
  - **Co-Initiator**: MoonStone 2026, MoonStone DreamUp 2026 Shanghai, and MoonStone 2027.  
  - **Media & Visuals**: Directed and produced the hackathon opening and closing ceremony videos ([Opening Ceremony on Bilibili](https://www.bilibili.com/video/BV1Uent6LE9J) · [Closing Ceremony on Bilibili](https://www.bilibili.com/video/BV14PHL6GEVS)), alongside complete Figma design systems and visual assets.  
  - **Legal & Operations**: Managed legal processing, compliance, and public relations for MoonStone 2026.  
  - **System Engineering**: Contributed to the development of [UnitedPass](https://github.com/GravelEvolution/united-pass) (Gravel Evolution's unified pass and authentication system) between MoonStone 2026 and MoonStone 2027.

---

## Selected Projects

### **Core & Ongoing Projects**

**aminfer** *(Nov 2026 – Present)*  
A local inference engine for Apple Silicon. Where llama.cpp uses only the GPU and Metal, aminfer also **co-schedules CPU P/E cores, SME2, the ANE, NAX TensorOps, unified memory, and NVMe**, and uses **zero-copy memory, asynchronous cold-expert loading, multi-level speculative decoding, and mixed quantization**.  
- Engine core written in Zig with ARMv9.2 SME2 assembly microkernels; GPU kernels in Metal Shading Language; Metal, CoreML, and other system frameworks reached through an Objective-C bridge. No Python or PyTorch at runtime.  
- Ships a CLI, an OpenAI/Anthropic-compatible HTTP/SSE server, and C/Python SDKs, with multi-LoRA/DoRA hot-loading and optional LoopCD contrastive decoding.  
- Went through a deep code review with fixes, and added fuzz regression tests for parsers that handle untrusted input (HTTP requests, model files, tokenizers).  
- [GitHub: Ariakage/aminfer](https://github.com/Ariakage/aminfer)

**Soyo Harness (formerly Saya Harness / 鞘)** *(Nov 2026 – Present)*  
A modular, event-driven AI Agent harness built in Rust for both coding and general tasks, with a CLI, a default TUI, and a desktop app (Tauri + React, in progress).  
- High-performance execution runtime and sandboxed environment for LLM agents to interact with external tools and orchestrate complex tasks.  
- Modular plugin architecture with structured event streaming and state management.  
- Designed for deterministic agent evaluation and reproducible benchmark harnesses.  
- Native execution is sandboxed by default with macOS Seatbelt / Linux Bubblewrap + Seccomp; network access is denied by default and allowed through a domain-allowlist proxy. Offers auto / bypass / manual permission modes.  
- Supports stdio / Streamable HTTP MCP; credentials are injected only after passing grant checks, and MCP task responses are validated against outstanding task keys.  
- Goal and sub-agent orchestration: persisted plans, real-time budget accounting, Goal leases fenced by a takeover generation, remote workers that verify the protocol header and task identity, and durable event journals for these runs.  
- [GitHub: Ariakage/soyo-harness](https://github.com/Ariakage/soyo-harness)

**live2d-agent-kit** *(2026)*  
An automated Live2D creation workflow tailored for Codex and AI agents.  
- Automates the pipeline from PSD/PNG layer decomposition to Live2D rigging, mesh deformation, and parameter binding.  
- Incorporates real-time WebGL rendering validation for autonomous agent interaction pipelines.  
- 66 stars on GitHub (as of Dec 2026).  
- [GitHub: Ariakage/live2d-agent-kit](https://github.com/Ariakage/live2d-agent-kit)

**JianerPro** *(Feb 2026 – Aug 2026; served as Core Lead during this period)*  
An AI companion application combining Galgame-style nurturing mechanics with emotional support and invisible safety features.  
- Served as Core Project Lead and Lead Architect until August 2026 (stepped down from core leadership afterward due to personal affairs).  
- Developed a highly realistic AI girlfriend character with distinct personality dynamics (tsundere, leisurely, emotionally reactive).  
- Natural language dialogue (LLM integration), emotional memory engine, Live2D avatar, and real-time interaction.  
- Underlying safety system: passively monitors user activity and triggers graded alerts if prolonged inactivity is detected.  
- Independently built full-stack architecture and interactive frontends.

**ProteinSplitAudit (蛋白质模型审计流程)** *(LEV0 Minicamp 2026 Changsha)*  
*Award*: **Champion — AI + Life Sciences Track** (AI+生命科学赛道冠军); nominated to AI Skillathon 2026.  
- Addressed whether traditional random train/test splits overestimate the generalization of protein function classification models due to sequence similarity leakage.  
- Built similarity-aware clustering splits, reproducible evaluation harnesses, and audit reporting.  
- [GitHub: Ariakage/protein-split-audit](https://github.com/Ariakage/protein-split-audit)

**InspireFlow (升变)** *(AdventureX 2026 Hackathon)*  
An AI-powered full-lifecycle creative collaboration platform for creators.  
*Award*: Gallery Popularity Top 1 at AdventureX 2026.  
- Core model: Wearable smart ring + local privacy AI + public community co-creation (Build in Public).  
- Covers the complete workflow: topic capture, copywriting, video scripting, and commercial fulfillment.  
- Official Site: [advx.uk](https://advx.uk) · [GitHub: AdvxPlora2026/inspire-flow](https://github.com/AdvxPlora2026/inspire-flow) · [Showcase on AdventureX Gallery](https://gallery.adventure-x.org/projects/cmrypyu5e000002i9ojv43inb)  
- Demo Videos: [Bilibili Part 1](https://www.bilibili.com/video/BV16z3u6oE5G) · [Bilibili Part 2](https://www.bilibili.com/video/BV1aa3b6PEDt)

**Moonshot48 (26.2) Group9「磁习 Mag」** *(Feb 2026)*  
A lightweight, gesture-driven learning platform with a "Magnetic" UI concept.  
- Eliminated traditional navbars; users slide from screen edges to trigger contextual AI information cards.  
- Integrated keyword association for learning content discovery, NFC-based social check-ins, and a "Search Later" clip tool.  
- [GitHub: Ariakage/Mag](https://github.com/Ariakage/Mag)

**PointShift** *(BuilderUP Hangzhou 2606)*  
*Award*: Supported by 4 teams at BuilderUP Hangzhou.  
- Interactive precision game exploring the theme "Point." via mouse manipulation and decimal point shifting.  
- Site: [ariakage.com/pointshift](https://ariakage.com/pointshift/) · [GitHub: Ariakage/PointShift](https://github.com/Ariakage/PointShift)

**VBTI - Voice Personality Mirror (声音照妖镜)** *(NextStep2026 Wuhan - Team Hard Landing Mars)*  
- Analyzes 60-second speech recordings to compute acoustic contrast and drama intensity, mapping users onto an "actor personality card".  
- [GitHub: lggyx/EchoID](https://github.com/lggyx/EchoID)

**SRInternet Studio Internal Members' Center & srmember-django** *(2026)*  
- Productivity and management platform for studio members (Django backend + Next.js frontend).  
- Includes digital business card system (SRCard), medical/health utility suite (20+ calculators), 40+ webmaster tools, and Lark (Feishu) bi-directionally synced Wiki.  
- [GitHub: Ariakage/srmember-django](https://github.com/Ariakage/srmember-django)

**TaberuMate (食べ友)** *(2026)*  
- Cross-border culinary travel companion web app using QR-code order translations.  
- [GitHub: Ariakage/taberu-mate](https://github.com/Ariakage/taberu-mate)

**ikat-skill** *(Nov 2026)*  
- A low-token codebase representation Skill that gives coding agents a deterministic local index, a length-bounded digest, and evidence-grounded Mermaid diagrams.  
- [GitHub: Ariakage/ikat-skill](https://github.com/Ariakage/ikat-skill)

**KiguFit** *(Sep 2026)*  
- An iOS app in Swift that uses the iPhone's face-scanning hardware to help users check head-shell size and whether a head-shell OBJ model fits them.  
- [GitHub: Ariakage/kigufit-ios](https://github.com/Ariakage/kigufit-ios)

**Yuedu Virtual AI VTuber** *(Feb 2026 – Present)*  
- Real-time interactive Live2D AI VTuber based on the "Yuedu" concept from *Choukouki Kaguya-hime*.  
- Autonomous dialogue, Live2D motion synthesis, and VRChat integration architecture.

---

## Hackathons & Event Footprints

- **Moonshot48 26.1 & 26.2** (Group 9 「磁习 Mag」)
- **BuilderUP Hangzhou 2606** (PointShift — supported by 4 teams)
- **NextStep2026 Wuhan / Hubei** (Team Hard Landing Mars — VBTI)
- **LEV0 Minicamp 2026 Changsha** (ProteinSplitAudit — **Track Champion**)
- **AdventureX 2026** (InspireFlow — Creator AI Collaboration Platform)
- **AI Skillathon (智极松) 2026**
- **MoonStone Hackathon Series** (Co-Initiator of MoonStone 2026, MoonStone DreamUp 2026 Shanghai & MoonStone 2027; Video Director & Visual Lead)

---

## Awards & Achievements

### **Computer Science & Technology**
- **2026** — **Champion (AI + Life Sciences Track)**, LEV0 Minicamp Changsha 2026 Hackathon (*ProteinSplitAudit*)
- **2026** — **Semi-finalist**, AI Skillathon 2026 (智极松 2026 晋级半决赛 · 后期主动放弃)
- **2026** — **Gallery Popularity Top 1**, AdventureX 2026 (*InspireFlow*)
- **2026** — BuilderUP Hangzhou Station 2606 (*Supported by 4 teams*)
- **2025** — **3rd Prize**, Hangzhou Primary & Secondary School Coding Activity & Code Challenge (杭州市中小学生科技节编程挑战赛)
- **2025** — National Computer Rank Examination (NCRE) — Level 1
- **2025** — CSP-S Competitor
- **2024** — CSP-J Competitor
- **2022** — **3rd Prize**, 22nd Xihu District Student Information Literacy Practice (西湖区学生信息素养提升实践)
- **2022** — Microsoft MTA International Certification: **Security Fundamentals / Network Security**
- **2021** — **National 2nd Prize**, 18th National Primary & Secondary School Information Technology Innovation & Practice Competition (NOC 全国二等奖)
- **2021** — **1st Prize**, 21st Xihu District Secondary School Computer Production Competition (西湖区中学生电脑制作一等奖)
- **2021** — **3rd Prize**, 2021 Xihu District Science & Technology Festival
- **2021** — Microsoft MTA International Certification: **Introduction to Programming Using Python**
- **2021** — Youth Artificial Intelligence Technology Level Test (Level 1–2)

### **Content Creation, Literature & Arts**
- **Bilibili**: Single video achieved over **206,000+ views**
- **2025** — **1st Prize**, Youth Literature Competition “Yue·Reader Cup” (阅·读者杯青少年文学创作大赛一等奖)
- **National Putonghua Proficiency Test** — Level 2 (Grade B / 二级乙等)
- **2025** — BMD DaVinci Resolve 18 Certified Colorist (达芬奇18调色师官方认证)
- **2025** — BMD DaVinci Resolve 19 Certified User (达芬奇19初级认证)
- European Open University National Geographic Photography Professional Certificate
- Civil Aviation Administration of China (CAAC) — Light Drone Theory Pilot Certificate (轻型无人机理论合格证)

---

## Technical Skills

- **Core Languages**: Python, Rust, Zig, Go, C++, C#, Java, PHP, JavaScript, TypeScript, SQL, Bash
- **Frontend & UI/UX**: Next.js, React, Vue.js, HTML5, CSS3, Tailwind CSS, Soft UI, Figma, Pixso, js.design
- **AI & Systems**: AI Agent Harness (Soyo Harness, formerly Saya), Apple Silicon Local Inference (Metal / SME2 / CoreML), LLM Integration, PyTorch, Data Leakage Auditing, Live2D Rigging / WebGL
- **Backend & Cloud**: Flask, Django, Go-Iris, Linux, Docker, Baota Panel, Cloudflare CDN, GitHub Actions / CI/CD Workflows
- **Cross-Platform & Game Dev**: Flutter, uni-app, Unity 2D, Phaser.js
- **Hardware & IoT**: PCB Layout, Circuit Design, Schematic Capture & Soldering, PlatformIO
- **Media & Audio/Visual**: DaVinci Resolve 18/19 (Color Grading), Lightroom, Camera Raw, Video Editing & Motion Graphics

---

## Additional Information

- **Languages**: Chinese (Native), English (Technical documentation & literature reading proficiency), Japanese (Basic everyday communication)
- **Interests**: Virtual world building, AI agent autonomy, cross-IP collaborations, street photography, creative literature
