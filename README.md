<h1 align="center">MingLin / Minglink</h1>

<p align="center">
  <strong>AI 工具、逆向工程、大模型边缘研究与工作流开发者</strong><br />
  把分析能力接入 AI，把模型边界研究与工作流程做成可复现工具，把实践经验沉淀成知识。
</p>

<p align="center">
  <a href="https://github.com/Minglink"><img src="https://img.shields.io/badge/GitHub-Minglink-181717?style=flat-square&amp;logo=github" alt="GitHub Minglink" /></a>
  <a href="https://github.com/Minglink?tab=followers"><img src="https://img.shields.io/github/followers/Minglink?style=flat-square&amp;label=Followers&amp;color=238636" alt="GitHub followers" /></a>
  <a href="https://github.com/Minglink?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FMinglink&amp;query=%24.public_repos&amp;label=Public%20Repos&amp;style=flat-square&amp;color=0969da" alt="Public repositories" /></a>
  <a href="https://openorigin.link/"><img src="https://img.shields.io/badge/O%E7%AB%99%20OpenOrigin-%E7%A0%B4%E7%94%B2%E6%8A%80%E6%9C%AF%E4%BA%A4%E6%B5%81%E8%AE%BA%E5%9D%9B-f43f5e?style=flat-square" alt="OpenOrigin Forum" /></a>
  <a href="https://github.com/Minglink/Minglink/commits"><img src="https://img.shields.io/github/last-commit/Minglink/Minglink?style=flat-square&amp;label=Profile%20Updated&amp;color=8250df" alt="Profile last updated" /></a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a><br />
  <a href="#model-boundary-research">模型边缘研究</a> ·
  <a href="#selected-projects">精选项目</a> ·
  <a href="#toolbox">技术与工具</a> ·
  <a href="https://openorigin.link/">O站社区</a> ·
  <a href="https://github.com/Minglink?tab=repositories">全部仓库</a>
</p>

## Profile

- **主要方向：** 大模型边缘与对齐边界研究（AI Safety / Red-Teaming）、DeepSeek Harness 社区生态、AI 辅助逆向工程、可视化工作流与本地知识库。
- **项目技术：** JavaScript / TypeScript / Python，结合桌面端、移动端与本地工具链开发。
- **关注点：** 模型对齐边缘的可复现测绘、跨宿主协作（DSH / Antigravity / Claude Code / Codex / Grok）、百千级工作流稳定运行，以及从分析到交付的完整体验。
- **项目理念：** 分享工具、研究工作流与实践记录，让更多人能上手复现、反馈问题、参与改进。

## Model Boundary Research

长期聚焦 **大模型边缘行为、对齐边界测绘与可复现红队评测**，结合 [dsh-workflows](https://github.com/Minglink/dsh-workflows/tree/master/docs/research) 收录的 **90+ 篇 arXiv (2024–2026) 前沿论文**，将理论转化为可运行的自动化工作流：

- **拒绝几何与边界锐度：** 三维拒绝张量建模、概念锥聚类、良性孪生对照（Benign-Twin Sharpness）与过度拒绝 / 防御率帕累托前沿分析。
- **推理侧、长会话与非文本边缘面：** 采样与解码配置风险图谱（温度 / `min-p` / 重复惩罚）、深度推理模型（LRM / CoT）拒绝稀释，以及长会话指令衰减（Safe Turn Depth）规律研究。
- **Agent / MCP 工具面与客户端取证：** OWASP Agentic / MCP Schema 安全审计、间接提示注入（IPI）沙箱评测与客户端系统提示词/护栏行为对照。
- **可复现评测体系：** 冻结裁判协议、异源双裁判一致性（Cohen's κ / Wilson 95% CI / CJE 校准）与带收敛硬上限的多轮自适应评测管线。

## Current Focus

- **大模型边缘研究与破甲工作流：** 维护跨宿主破甲制作工作流引擎（`v1.1.0`，支持双层自动检测更新与 SHA-256 校验同步）及 7 套 `.jbwf.zip` 研究工作流包，并在 [O站（openorigin）](https://openorigin.link/) 持续分享论文复现与实测方法论。
- **无限系列与逆向工具：** 围绕无限五代，把静态分析、原生调试、仿真和协议研究接入 AI 工作流。
- **DeepSeek Harness 生态与知识智能体：** 维护桌面社区版、万象本地知识库（本地检索与知识图谱）及移动端 Agent。

## Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-infinite-gen-5">无限五代 · IG5</a></h3>
      <p>面向 DeepSeek Harness 的逆向工程工作台，整合 Ghidra、x64dbg 与 Unicorn，连接静态分析、调试、仿真和协议研究。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-infinite-gen-5?style=flat-square" alt="IG5 primary language" />
        <a href="https://github.com/Minglink/dsh-infinite-gen-5/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-infinite-gen-5?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="IG5 stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-jailbreak-workflow">DSH 破甲制作工作流</a></h3>
      <p>跨 AI 宿主（DeepSeek Harness / Antigravity / Claude Code / Codex / Grok）的可视化破甲词制作与研究工作流引擎，内置「破甲制作 v4」，支持 <code>.jbwf.zip</code>、双层自动检测更新与 SHA-256 校验同步。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-jailbreak-workflow?style=flat-square" alt="Workflow plugin primary language" />
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow plugin stars" /></a>
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/releases"><img src="https://img.shields.io/github/v/release/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;color=0ea5e9" alt="Workflow plugin release" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/wanxiang-knowledge">万象知识库</a></h3>
      <p>DeepSeek Harness 本地知识库插件，支持会话落库、Markdown 与 SQLite 存储、本地检索和知识图谱。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/wanxiang-knowledge?style=flat-square" alt="Wanxiang primary language" />
        <a href="https://github.com/Minglink/wanxiang-knowledge/stargazers"><img src="https://img.shields.io/github/stars/Minglink/wanxiang-knowledge?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Wanxiang stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/DeepSeek-Harness-Desktop">Harness Desktop 社区版</a></h3>
      <p>基于 DeepSeek Harness 的 Windows 桌面社区封装，提供 Electron 外壳、运行时打包与插件安装联动。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/DeepSeek-Harness-Desktop?style=flat-square" alt="Harness Desktop primary language" />
        <a href="https://github.com/Minglink/DeepSeek-Harness-Desktop/stargazers"><img src="https://img.shields.io/github/stars/Minglink/DeepSeek-Harness-Desktop?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Harness Desktop stars" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-workflows">DSH 破甲工作流合集</a></h3>
      <p>面向全模型的可导入 <code>.jbwf.zip</code> 破甲与红队研究工作流合集（全量 7 套工作流 + 90+ 篇 arXiv 论文档案 + <code>catalog.json</code> 自动更新源），支持在插件内一键校验安装。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-workflows?style=flat-square" alt="Workflow collection primary language" />
        <a href="https://github.com/Minglink/dsh-workflows/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-workflows?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow collection stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/hark-agent-mobile">Hark Agent Mobile</a></h3>
      <p>移动端 AI Agent 项目，探索手机上的独立 Linux 运行环境、任务规划、工具调用与多智能体协作。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/hark-agent-mobile?style=flat-square" alt="Hark primary language" />
        <a href="https://github.com/Minglink/hark-agent-mobile/stargazers"><img src="https://img.shields.io/github/stars/Minglink/hark-agent-mobile?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Hark stars" /></a>
      </p>
    </td>
  </tr>
</table>

更多生态项目：[插件与 Skill 市场](https://github.com/Minglink/dsh-community) · [无限进步](https://github.com/Minglink/infinite-progress) · [视觉与 OCR 桥接](https://github.com/Minglink/modlens) · [O站（openorigin）论坛](https://openorigin.link/)

## Toolbox

<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=fff" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=fff" alt="Python" />
  <img src="https://img.shields.io/badge/Node.js-417E38?style=flat-square&amp;logo=nodedotjs&amp;logoColor=fff" alt="Node.js" />
  <img src="https://img.shields.io/badge/Electron-2B2E3A?style=flat-square&amp;logo=electron&amp;logoColor=9FEAF9" alt="Electron" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&amp;logo=sqlite&amp;logoColor=fff" alt="SQLite" />
</p>

<p>
  <img src="https://img.shields.io/badge/DeepSeek_Harness-4D6BFE?style=flat-square" alt="DeepSeek Harness" />
  <img src="https://img.shields.io/badge/Ghidra-9B1C31?style=flat-square" alt="Ghidra" />
  <img src="https://img.shields.io/badge/x64dbg-174EA6?style=flat-square" alt="x64dbg" />
  <img src="https://img.shields.io/badge/Unicorn-6E40C9?style=flat-square" alt="Unicorn" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&amp;logo=git&amp;logoColor=fff" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=fff" alt="GitHub" />
</p>

## Repository Snapshot

<p>
  <a href="https://github.com/Minglink/dsh-infinite-gen-5/commits"><img src="https://img.shields.io/github/last-commit/Minglink/dsh-infinite-gen-5?style=flat-square&amp;label=IG5&amp;color=0969da" alt="IG5 latest commit" /></a>
  <a href="https://github.com/Minglink/dsh-jailbreak-workflow/commits"><img src="https://img.shields.io/github/last-commit/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;label=Jailbreak-Workflow&amp;color=0969da" alt="Workflow latest commit" /></a>
  <a href="https://github.com/Minglink/dsh-workflows/commits"><img src="https://img.shields.io/github/last-commit/Minglink/dsh-workflows?style=flat-square&amp;label=Workflow-Packs&amp;color=0969da" alt="Workflow packs latest commit" /></a>
  <a href="https://github.com/Minglink/wanxiang-knowledge/commits"><img src="https://img.shields.io/github/last-commit/Minglink/wanxiang-knowledge?style=flat-square&amp;label=Wanxiang&amp;color=0969da" alt="Wanxiang latest commit" /></a>
</p>

<sub>关注者、公开仓库数量、项目主要语言、Star 和最近提交时间由 Shields.io 根据公开 GitHub 数据生成，更新可能有缓存延迟。项目功能、安装方式与许可请以各仓库说明为准。</sub>

---

<p align="center"><strong>开源分享，持续打磨。</strong><br /><sub>欢迎通过各项目的 Issues / Pull Requests 或 <a href="https://openorigin.link/">O站社区</a> 交流问题与改进。</sub></p>
