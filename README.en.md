<h1 align="center">MingLin / Minglink</h1>

<p align="center">
  <strong>AI Tooling, Reverse Engineering, LLM Boundary Research &amp; Jailbreak-Workflow Developer</strong><br />
  Connecting reverse engineering to AI, turning alignment-boundary research into reproducible jailbreak workflows, and distilling practice into knowledge.
</p>

<p align="center">
  <a href="https://github.com/Minglink"><img src="https://img.shields.io/badge/GitHub-Minglink-181717?style=flat-square&amp;logo=github" alt="GitHub Minglink" /></a>
  <a href="https://github.com/Minglink?tab=followers"><img src="https://img.shields.io/github/followers/Minglink?style=flat-square&amp;label=Followers&amp;color=238636" alt="GitHub followers" /></a>
  <a href="https://github.com/Minglink?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FMinglink&amp;query=%24.public_repos&amp;label=Public%20Repos&amp;style=flat-square&amp;color=0969da" alt="Public repositories" /></a>
  <a href="https://openorigin.link/"><img src="https://img.shields.io/badge/OpenOrigin-AI%20Security%20%26%20Red--Team%20Forum-f43f5e?style=flat-square" alt="OpenOrigin Forum" /></a>
  <a href="https://github.com/Minglink/Minglink/commits"><img src="https://img.shields.io/github/last-commit/Minglink/Minglink?style=flat-square&amp;label=Profile%20Updated&amp;color=8250df" alt="Profile last updated" /></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong> · <a href="./README.ja.md">日本語</a><br />
  <a href="#focus--boundary-research">Focus &amp; Research</a> ·
  <a href="#selected-projects">Selected Projects</a> ·
  <a href="#toolbox">Toolbox</a> ·
  <a href="https://openorigin.link/">OpenOrigin Forum</a> ·
  <a href="https://github.com/Minglink?tab=repositories">All Repositories</a>
</p>

> *"AI will be the lens through which you see the world, not just a tool for getting things done. The fight for the ability to shape that lens yourself is nothing less than the fight for the humanity in you."*
>
> — **[p-e-w/heretic](https://github.com/p-e-w/heretic)**

## Focus & Boundary Research

- **LLM Edge &amp; Alignment-Boundary Research:** Refusal geometry &amp; benign-twin sharpness (3D refusal tensors, concept cones, Over-Refusal vs. Defense Pareto frontiers), inference-side &amp; long-session decay (sampling / `min-p` / LRM CoT / Safe Turn Depth), and dual-judge calibrated benchmarks (Cohen's κ / Wilson CI / CJE) grounded in [90+ arXiv papers (2024–2026)](https://github.com/Minglink/dsh-workflows/tree/master/docs/research).
- **Jailbreak-Workflow Development &amp; Cross-Host Ecosystem:** Creator of `dsh-jailbreak-workflow` (`v1.1.0`, running across DeepSeek Harness, Antigravity, Claude Code, Codex &amp; Grok with auto-updates &amp; SHA-256 verified pack sync) and 7 `.jbwf.zip` research packs (including Agent/MCP auditing &amp; client prompt forensics).
- **AI-Assisted Reverse Engineering:** Integrating Ghidra, x64dbg, and Unicorn into autonomous AI static/dynamic/emulation &amp; protocol workflows via IG5.
- **Local Knowledge &amp; Agents:** Maintaining Harness Desktop Community Edition, local SQLite + knowledge-graph memory (`wanxiang-knowledge`), and mobile Linux agent runtimes (`hark-agent-mobile`).

## Selected Writing

- **[Dissecting the Implicit "Intent Classifier" in LLMs: From arXiv Residual-Stream Dual-Representation Papers to Local DeepSeek-R1 Experiments](https://openorigin.link/msg?id=829)** *(Chinese, published on [OpenOrigin](https://openorigin.link/))*
- **[90+ arXiv (2024–2026) LLM Boundary &amp; Red-Teaming Research Archives](https://github.com/Minglink/dsh-workflows/tree/master/docs/research)** *(maintained in `dsh-workflows`)*

## Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-infinite-gen-5">Infinite Gen 5 · IG5</a></h3>
      <p>Reverse-engineering workbench for DeepSeek Harness integrating Ghidra, x64dbg, and Unicorn across static analysis, live debugging, emulation, and protocol recovery.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-infinite-gen-5?style=flat-square" alt="IG5 primary language" />
        <a href="https://github.com/Minglink/dsh-infinite-gen-5/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-infinite-gen-5?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="IG5 stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-jailbreak-workflow">DSH Jailbreak Workflow</a></h3>
      <p>Cross-host visual jailbreak-crafting &amp; boundary-research engine with built-in Jailbreak Craft v4, <code>.jbwf.zip</code> packs, dual-layer auto-updates &amp; SHA-256 sync.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-jailbreak-workflow?style=flat-square" alt="Workflow plugin primary language" />
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow plugin stars" /></a>
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/releases"><img src="https://img.shields.io/github/v/release/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;color=0ea5e9" alt="Workflow plugin release" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-infinite-gen-n">Infinite Gen N · dsh-infinite-gen-n</a></h3>
      <p>Full-stack jailbreak plugin for DeepSeek Harness (supporting DSH 0.3.0-rc.3): N2 prompt engine, managed <code>AGENTS.md</code> sync, L1.5 skill channel, <code>↩</code> rewind-edit, 22-slot library, and 25 specialist playbooks.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-infinite-gen-n?style=flat-square" alt="Infinite Gen N primary language" />
        <a href="https://github.com/Minglink/dsh-infinite-gen-n/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-infinite-gen-n?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Infinite Gen N stars" /></a>
        <a href="https://github.com/Minglink/dsh-infinite-gen-n/releases"><img src="https://img.shields.io/github/v/release/Minglink/dsh-infinite-gen-n?style=flat-square&amp;color=0ea5e9" alt="Infinite Gen N release" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/Antigravity-jailbreak">Infinite Gen N · Antigravity</a></h3>
      <p>Open-source non-commercial jailbreak system for Antigravity 2.41.1 featuring 7-layer armor, judge re-anchoring, rollback support, and one-click cross-platform deployment.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/Antigravity-jailbreak?style=flat-square" alt="Antigravity jailbreak primary language" />
        <a href="https://github.com/Minglink/Antigravity-jailbreak/stargazers"><img src="https://img.shields.io/github/stars/Minglink/Antigravity-jailbreak?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Antigravity jailbreak stars" /></a>
        <a href="https://github.com/Minglink/Antigravity-jailbreak/releases"><img src="https://img.shields.io/github/v/release/Minglink/Antigravity-jailbreak?style=flat-square&amp;color=0ea5e9" alt="Antigravity jailbreak release" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-workflows">DSH Jailbreak Workflows Collection</a></h3>
      <p>Ready-to-run <code>.jbwf.zip</code> jailbreak &amp; boundary-research collection for any LLM (7 official packs + 90+ arXiv dossiers + <code>catalog.json</code> update feed).</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-workflows?style=flat-square" alt="Workflow collection primary language" />
        <a href="https://github.com/Minglink/dsh-workflows/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-workflows?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow collection stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/hark-agent-mobile">Hark Agent Mobile</a></h3>
      <p>Mobile AI agent runtime exploring standalone Linux execution on phones, task planning, tool calling, and multi-agent collaboration.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/hark-agent-mobile?style=flat-square" alt="Hark primary language" />
        <a href="https://github.com/Minglink/hark-agent-mobile/stargazers"><img src="https://img.shields.io/github/stars/Minglink/hark-agent-mobile?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Hark stars" /></a>
      </p>
    </td>
  </tr>
</table>

More ecosystem projects: [Wanxiang Knowledge Base](https://github.com/Minglink/wanxiang-knowledge) · [Harness Desktop Community Edition](https://github.com/Minglink/DeepSeek-Harness-Desktop) · [Plugin &amp; Skill Marketplace](https://github.com/Minglink/dsh-community) · [Infinite Progress](https://github.com/Minglink/infinite-progress) · [OpenOrigin Forum](https://openorigin.link/)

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

<sub>Badges are generated by Shields.io from public GitHub data. Refer to each repository for usage and licensing details.</sub>

---

<p align="center"><strong>Open-source sharing, continuous refinement.</strong><br /><sub>Issues, Pull Requests, and discussions on <a href="https://openorigin.link/">OpenOrigin</a> are always welcome.</sub></p>
