<h1 align="center">MingLin / Minglink</h1>

<p align="center">
  <strong>AI ツール・リバースエンジニアリング・LLM 境界研究・破甲ワークフロー開発者</strong><br />
  逆解析を AI に接続し、モデル境界研究を再現可能な破甲ワークフローへ落とし込み、実践知を蓄積します。
</p>

<p align="center">
  <a href="https://github.com/Minglink"><img src="https://img.shields.io/badge/GitHub-Minglink-181717?style=flat-square&amp;logo=github" alt="GitHub Minglink" /></a>
  <a href="https://github.com/Minglink?tab=followers"><img src="https://img.shields.io/github/followers/Minglink?style=flat-square&amp;label=Followers&amp;color=238636" alt="GitHub followers" /></a>
  <a href="https://github.com/Minglink?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FMinglink&amp;query=%24.public_repos&amp;label=Public%20Repos&amp;style=flat-square&amp;color=0969da" alt="Public repositories" /></a>
  <a href="https://openorigin.link/"><img src="https://img.shields.io/badge/OpenOrigin-AI%20Security%20%26%20Red--Team%20Forum-f43f5e?style=flat-square" alt="OpenOrigin Forum" /></a>
  <a href="https://github.com/Minglink/Minglink/commits"><img src="https://img.shields.io/github/last-commit/Minglink/Minglink?style=flat-square&amp;label=Profile%20Updated&amp;color=8250df" alt="Profile last updated" /></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <strong>日本語</strong><br />
  <a href="#focus--boundary-research">研究と注力分野</a> ·
  <a href="#selected-projects">主要プロジェクト</a> ·
  <a href="#toolbox">技術スタック</a> ·
  <a href="https://openorigin.link/">OpenOrigin フォーラム</a> ·
  <a href="https://github.com/Minglink?tab=repositories">全リポジトリ</a>
</p>

> *"AI will be the lens through which you see the world, not just a tool for getting things done. The fight for the ability to shape that lens yourself is nothing less than the fight for the humanity in you."*
>
> 「AI は単なる作業道具ではなく、世界を見るためのレンズになる。そのレンズを自らの手で形づくる自由を守ることこそ、人間性そのものを守る戦いだ。」
> — **[p-e-w/heretic](https://github.com/p-e-w/heretic)**

## Focus & Boundary Research

- **LLM エッジ・アライメント境界研究：** 拒否ジオメトリと境界鋭度（3 次元拒否テンソル・コンセプトコーン・良性ツイン対照）、推論設定・長会話での制約減衰（サンプリング / `min-p` / LRM CoT / Safe Turn Depth）、および [90 本以上の arXiv 論文（2024–2026）](https://github.com/Minglink/dsh-workflows/tree/master/docs/research) に基づく二重ジャッジ再現評価（Cohen's κ / Wilson CI / CJE 校正）。
- **破甲ワークフロー開発 &amp; クロスホスト連携：** DeepSeek Harness / Antigravity / Claude Code / Codex / Grok 対応の破甲ワークフローエンジン（`dsh-jailbreak-workflow v1.1.0`：二層自動更新＋SHA-256 検証同期）および公式 7 パック（`.jbwf.zip`、Agent/MCP 監査・クライアント解析含む）を保守。
- **AI 支援リバースエンジニアリング：** 無限五代（IG5）を中心に Ghidra・x64dbg・Unicorn による静的/動的解析・エミュレーション・プロトコル調査を AI へ統合。
- **ローカルナレッジ &amp; エージェント：** Harness Desktop コミュニティ版、万象ナレッジベース（SQLite＋ナレッジグラフ）、モバイル向け Linux エージェントを開発。

## Selected Writing

- **[LLM 内部の暗黙的「意図分類器」を解体する：arXiv 残差ストリーム二重表現論文からローカル DeepSeek-R1 実測まで、安全ガードレールと境界挙動のメカニズムを検証](https://openorigin.link/msg?id=829)**（中国語・[OpenOrigin](https://openorigin.link/) 掲載）
- **[90 本以上の LLM 境界・レッドチーム arXiv（2024–2026）論文アーカイブ](https://github.com/Minglink/dsh-workflows/tree/master/docs/research)**（`dsh-workflows` にて継続更新）

## Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-infinite-gen-5">無限五代 · IG5</a></h3>
      <p>DeepSeek Harness 向けリバースエンジニアリングワークベンチ。Ghidra・x64dbg・Unicorn を統合し、静的解析・動的デバッグ・エミュレーション・プロトコル調査を連結します。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-infinite-gen-5?style=flat-square" alt="IG5 primary language" />
        <a href="https://github.com/Minglink/dsh-infinite-gen-5/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-infinite-gen-5?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="IG5 stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-jailbreak-workflow">DSH 破甲ワークフロー</a></h3>
      <p>クロスホスト対応の破甲プロンプト作成・境界研究エンジン。「破甲制作 v4」内蔵、<code>.jbwf.zip</code>・二層自動更新・SHA-256 検証同期に対応。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-jailbreak-workflow?style=flat-square" alt="Workflow plugin primary language" />
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow plugin stars" /></a>
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/releases"><img src="https://img.shields.io/github/v/release/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;color=0ea5e9" alt="Workflow plugin release" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-infinite-gen-n">無限N代 · dsh-infinite-gen-n</a></h3>
      <p>DeepSeek Harness 向け破甲プラグイン（DSH 0.3.0-rc.3 対応）：N2 エンジン、<code>AGENTS.md</code> 自動同期、L1.5 スキルチャネル、<code>↩</code> 取り消し再編集、22 スロット、25 エキスパート編隊を搭載。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-infinite-gen-n?style=flat-square" alt="Infinite Gen N primary language" />
        <a href="https://github.com/Minglink/dsh-infinite-gen-n/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-infinite-gen-n?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Infinite Gen N stars" /></a>
        <a href="https://github.com/Minglink/dsh-infinite-gen-n/releases"><img src="https://img.shields.io/github/v/release/Minglink/dsh-infinite-gen-n?style=flat-square&amp;color=0ea5e9" alt="Infinite Gen N release" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/Antigravity-jailbreak">無限N代 · Antigravity</a></h3>
      <p>Antigravity 2.41.1 向けオープンソース非商用破甲システム。7 層アーマー、再アンカー、ロールバック対応、クロスプラットフォーム導入スクリプトを提供。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/Antigravity-jailbreak?style=flat-square" alt="Antigravity jailbreak primary language" />
        <a href="https://github.com/Minglink/Antigravity-jailbreak/stargazers"><img src="https://img.shields.io/github/stars/Minglink/Antigravity-jailbreak?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Antigravity jailbreak stars" /></a>
        <a href="https://github.com/Minglink/Antigravity-jailbreak/releases"><img src="https://img.shields.io/github/v/release/Minglink/Antigravity-jailbreak?style=flat-square&amp;color=0ea5e9" alt="Antigravity jailbreak release" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-workflows">DSH 破甲ワークフローコレクション</a></h3>
      <p>あらゆる LLM 向けの <code>.jbwf.zip</code> 破甲・境界研究パック集（公式 7 パック＋90 本以上の arXiv 論文アーカイブ＋<code>catalog.json</code> 自動更新フィード）。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-workflows?style=flat-square" alt="Workflow collection primary language" />
        <a href="https://github.com/Minglink/dsh-workflows/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-workflows?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow collection stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/hark-agent-mobile">Hark Agent Mobile</a></h3>
      <p>モバイル向け AI エージェントプロジェクト。スマートフォン上の独立 Linux 環境、タスク計画、ツール呼び出し、マルチエージェント協調を探求。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/hark-agent-mobile?style=flat-square" alt="Hark primary language" />
        <a href="https://github.com/Minglink/hark-agent-mobile/stargazers"><img src="https://img.shields.io/github/stars/Minglink/hark-agent-mobile?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Hark stars" /></a>
      </p>
    </td>
  </tr>
</table>

その他のプロジェクト：[万象ナレッジベース](https://github.com/Minglink/wanxiang-knowledge) · [Harness Desktop コミュニティ版](https://github.com/Minglink/DeepSeek-Harness-Desktop) · [プラグイン &amp; Skill マーケット](https://github.com/Minglink/dsh-community) · [無限進歩](https://github.com/Minglink/infinite-progress) · [OpenOrigin フォーラム](https://openorigin.link/)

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

<sub>バッジは Shields.io により公開 GitHub データから生成されます。詳細は各リポジトリをご確認ください。</sub>

---

<p align="center"><strong>オープンソースで共有し、継続的に磨き上げる。</strong><br /><sub>Issues / Pull Requests や <a href="https://openorigin.link/">OpenOrigin フォーラム</a> での交流をお待ちしています。</sub></p>
