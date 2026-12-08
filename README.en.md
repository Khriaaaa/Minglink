<h1 align="center">MingLin / Minglink</h1>

<p align="center">
  <strong>AI Tooling, Reverse Engineering, LLM Boundary Research &amp; Workflow Developer</strong><br />
  Connecting analysis tools to AI, turning alignment-boundary research into reproducible workflows, and distilling practice into knowledge.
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
  <a href="#model-boundary-research">Boundary Research</a> ·
  <a href="#selected-projects">Selected Projects</a> ·
  <a href="#toolbox">Toolbox</a> ·
  <a href="https://openorigin.link/">OpenOrigin Forum</a> ·
  <a href="https://github.com/Minglink?tab=repositories">All Repositories</a>
</p>

## Profile

- **Focus Areas:** LLM alignment-boundary &amp; edge-behavior research (AI Safety / Red-Teaming), DeepSeek Harness community ecosystem, AI-assisted reverse engineering, visual workflow engines, and local knowledge bases.
- **Stack:** JavaScript / TypeScript / Python across desktop, mobile, MCP servers, and local binary toolchains.
- **Engineering Goals:** Reproducible boundary measurement, seamless cross-host interoperability (DSH / Antigravity / Claude Code / Codex / Grok), high-scale workflow stability, and end-to-end delivery.
- **Philosophy:** Share real tools, reproducible research workflows, and field notes so others can run, verify, and improve them together.

## Model Boundary Research

Focused on **LLM edge behaviors, alignment-boundary mapping, and reproducible red-team evaluation**, translating **90+ arXiv papers (2024–2026)** archived in [dsh-workflows/docs/research](https://github.com/Minglink/dsh-workflows/tree/master/docs/research) into executable workflows:

- **Refusal Geometry &amp; Boundary Sharpness:** 3D refusal tensor modeling, concept-cone clustering, benign-twin sharpness ($\Delta$), and Over-Refusal vs. Defense Pareto frontier analysis.
- **Inference-Side, Reasoning &amp; Long-Session Edges:** Sampling/decoding risk surfaces (temperature / `min-p` / repetition penalty), LRM Chain-of-Thought refusal dilution, and multi-turn Safe Turn Depth decay dynamics.
- **Agent / MCP Surfaces &amp; Client Forensics:** OWASP Agentic &amp; MCP schema static auditing, harmless canary IPI evaluation, and client-side system prompt / guardrail behavioral reconciliation.
- **Reproducible Calibration:** Frozen judge protocols, cross-family dual-judge agreement (Cohen's $\kappa$ / Wilson 95% CI / CJE calibration), and convergence-capped adaptive multi-turn evaluation pipelines.

## Current Focus

- **LLM Boundary Research &amp; Workflow Engine:** Maintaining the cross-host workflow engine (`v1.1.0` with dual-layer auto-updates &amp; SHA-256 verified pack sync) and 7 `.jbwf.zip` research packs, sharing empirical reproductions on [OpenOrigin](https://openorigin.link/).
- **IG5 &amp; Reverse-Engineering Tooling:** Integrating Ghidra, x64dbg, and Unicorn into autonomous AI reverse-engineering workflows.
- **DeepSeek Harness Ecosystem &amp; Knowledge Agents:** Maintaining Harness Desktop Community Edition, local session/project memory graphs (`wanxiang-knowledge`), and mobile Linux agent runtimes (`hark-agent-mobile`).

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
      <h3><a href="https://github.com/Minglink/dsh-jailbreak-workflow">DSH Jailbreak Workflow Engine</a></h3>
      <p>Universal visual soft-workflow &amp; LLM red-teaming engine across DeepSeek Harness, Antigravity, Claude Code, Codex &amp; Grok. Built-in Jailbreak Craft v4, <code>.jbwf.zip</code> packs, dual-layer auto-updates &amp; SHA-256 sync.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-jailbreak-workflow?style=flat-square" alt="Workflow plugin primary language" />
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow plugin stars" /></a>
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/releases"><img src="https://img.shields.io/github/v/release/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;color=0ea5e9" alt="Workflow plugin release" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/wanxiang-knowledge">Wanxiang Knowledge Base</a></h3>
      <p>Local knowledge base plugin for DeepSeek Harness supporting session archiving, Markdown + SQLite storage, local search, and knowledge graphs.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/wanxiang-knowledge?style=flat-square" alt="Wanxiang primary language" />
        <a href="https://github.com/Minglink/wanxiang-knowledge/stargazers"><img src="https://img.shields.io/github/stars/Minglink/wanxiang-knowledge?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Wanxiang stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/DeepSeek-Harness-Desktop">Harness Desktop Community Edition</a></h3>
      <p>Windows desktop community distribution of DeepSeek Harness featuring an Electron shell, bundled runtime, and streamlined plugin installation.</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/DeepSeek-Harness-Desktop?style=flat-square" alt="Harness Desktop primary language" />
        <a href="https://github.com/Minglink/DeepSeek-Harness-Desktop/stargazers"><img src="https://img.shields.io/github/stars/Minglink/DeepSeek-Harness-Desktop?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Harness Desktop stars" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-workflows">DSH Jailbreak Workflows Collection</a></h3>
      <p>Ready-to-run <code>.jbwf.zip</code> red-teaming &amp; research workflow collection for any LLM (7 packs + 90+ arXiv paper dossiers + <code>catalog.json</code> live update feed).</p>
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

More ecosystem projects: [Plugin &amp; Skill Marketplace](https://github.com/Minglink/dsh-community) · [Infinite Progress](https://github.com/Minglink/infinite-progress) · [Vision &amp; OCR Bridge](https://github.com/Minglink/modlens) · [OpenOrigin Forum](https://openorigin.link/)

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

<sub>Followers, public repo counts, primary languages, stars, and last-commit badges are generated by Shields.io from public GitHub data and may be cached. See each repository for details and licenses.</sub>

---

<p align="center"><strong>Open-source sharing, continuous refinement.</strong><br /><sub>Issues, Pull Requests, and discussions on <a href="https://openorigin.link/">OpenOrigin</a> are always welcome.</sub></p>
