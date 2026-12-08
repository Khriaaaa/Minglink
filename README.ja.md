<h1 align="center">MingLin / Minglink</h1>

<p align="center">
  <strong>AI ツール・リバースエンジニアリング・LLM 境界研究・ワークフロー開発者</strong><br />
  解析能力を AI に接続し、モデル境界研究と手順を再現可能なツールへ昇華させ、実践知をナレッジとして蓄積します。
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
  <a href="#model-boundary-research">モデル境界研究</a> ·
  <a href="#selected-projects">主要プロジェクト</a> ·
  <a href="#toolbox">技術スタック</a> ·
  <a href="https://openorigin.link/">OpenOrigin フォーラム</a> ·
  <a href="https://github.com/Minglink?tab=repositories">全リポジトリ</a>
</p>

## Profile

- **主な分野：** 大規模言語モデル（LLM）の境界挙動・アライメント限界研究（AI Safety / Red-Teaming）、DeepSeek Harness コミュニティエコシステム、AI 支援リバースエンジニアリング、ビジュアルワークフロー基盤、ローカルナレッジベース。
- **使用技術：** JavaScript / TypeScript / Python を中心に、デスクトップ・モバイル・MCP サーバー・ローカル解析ツールチェーンを開発。
- **注力ポイント：** モデル境界の再現可能な計測、マルチホスト連携（DSH / Antigravity / Claude Code / Codex / Grok）、数百〜千規模でも安定動作するワークフロー設計。
- **理念：** 実用的なツール・研究ワークフロー・検証記録をオープンに共有し、誰もが再現・検証・改善に参加できるエコシステムを目指しています。

## Model Boundary Research

**LLM のエッジ挙動・アライメント境界マッピング・再現可能な安全性評価** に継続的に取り組み、[dsh-workflows/docs/research](https://github.com/Minglink/dsh-workflows/tree/master/docs/research) に収録した **90 本以上の arXiv（2024–2026）論文** を実行可能な自動ワークフローへ落とし込んでいます：

- **拒否ジオメトリと境界鋭度：** 3 次元拒否テンソル解析、コンセプトコーンクラスタリング、良性ツイン対照（Benign-Twin Sharpness）および過剰拒否 / 防御率のパレート最適化。
- **推論設定・CoT・長会話エッジ：** 温度 / `min-p` / 繰り返しペナルティ等のデコード設定リスクマップ、推論モデル（LRM / CoT）の拒否希釈、長会話における制約減衰（Safe Turn Depth）の計測。
- **Agent / MCP サーフェス &amp; クライアント解析：** OWASP Agentic / MCP スキーマ静的監査、無害カナリア IPI 評価、およびクライアント側プロンプト / ガードレール挙動の実測照合。
- **再現可能な評価キャリブレーション：** ジャッジプロトコル固定、異系統二重ジャッジ一致率（Cohen's κ / Wilson 95% CI / CJE 校正）、および収束上限付きマルチターン適応型評価パイプライン。

## Current Focus

- **LLM 境界研究 &amp; ワークフロー基盤：** クロスホスト対応ワークフローエンジン（`v1.1.0`：二層自動更新＋SHA-256 検証同期）および公式 7 パック（`.jbwf.zip`）を保守し、[OpenOrigin](https://openorigin.link/) で論文再現と検証知見を共有。
- **無限シリーズ &amp; リバースツール：** 無限五代（IG5）を中心に、静的解析・ネイティブデバッグ・エミュレーション・プロトコル解析を AI ワークフローへ統合。
- **DeepSeek Harness エコシステム &amp; エージェント：** デスクトップコミュニティ版、万象ローカルナレッジベース、およびモバイル向け Linux エージェント環境を開発。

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
      <h3><a href="https://github.com/Minglink/dsh-jailbreak-workflow">DSH 破甲ワークフローエンジン</a></h3>
      <p>DeepSeek Harness / Antigravity / Claude Code / Codex / Grok 対応のビジュアル・ソフトワークフロー基盤。「破甲制作 v4」内蔵、<code>.jbwf.zip</code>・二層自動更新・SHA-256 検証同期に対応。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/dsh-jailbreak-workflow?style=flat-square" alt="Workflow plugin primary language" />
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/stargazers"><img src="https://img.shields.io/github/stars/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Workflow plugin stars" /></a>
        <a href="https://github.com/Minglink/dsh-jailbreak-workflow/releases"><img src="https://img.shields.io/github/v/release/Minglink/dsh-jailbreak-workflow?style=flat-square&amp;color=0ea5e9" alt="Workflow plugin release" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/wanxiang-knowledge">万象ナレッジベース</a></h3>
      <p>DeepSeek Harness 向けローカルナレッジベースプラグイン。セッション保存、Markdown＋SQLite ストレージ、ローカル検索、ナレッジグラフに対応。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/wanxiang-knowledge?style=flat-square" alt="Wanxiang primary language" />
        <a href="https://github.com/Minglink/wanxiang-knowledge/stargazers"><img src="https://img.shields.io/github/stars/Minglink/wanxiang-knowledge?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Wanxiang stars" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/DeepSeek-Harness-Desktop">Harness Desktop コミュニティ版</a></h3>
      <p>DeepSeek Harness の Windows デスクトップ向けコミュニティパッケージ。Electron シェル、ランタイム同梱、プラグイン導入連携を提供。</p>
      <p>
        <img src="https://img.shields.io/github/languages/top/Minglink/DeepSeek-Harness-Desktop?style=flat-square" alt="Harness Desktop primary language" />
        <a href="https://github.com/Minglink/DeepSeek-Harness-Desktop/stargazers"><img src="https://img.shields.io/github/stars/Minglink/DeepSeek-Harness-Desktop?style=flat-square&amp;label=Stars&amp;color=bf8700" alt="Harness Desktop stars" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Minglink/dsh-workflows">DSH 公式ワークフローコレクション</a></h3>
      <p>あらゆる LLM で利用できる <code>.jbwf.zip</code> ワークフロー集（公式 7 パック＋90 本以上の arXiv 論文アーカイブ＋<code>catalog.json</code> 自動更新フィード）。</p>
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

その他のプロジェクト：[プラグイン &amp; Skill マーケット](https://github.com/Minglink/dsh-community) · [無限進歩](https://github.com/Minglink/infinite-progress) · [ビジョン &amp; OCR ブリッジ](https://github.com/Minglink/modlens) · [OpenOrigin フォーラム](https://openorigin.link/)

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

<sub>フォロワー数・リポジトリ数・言語・Star・最終更新バッジは Shields.io により公開 GitHub データから生成されます。各プロジェクトの機能・導入手順・ライセンスはそれぞれのリポジトリをご確認ください。</sub>

---

<p align="center"><strong>オープンソースで共有し、継続的に磨き上げる。</strong><br /><sub>Issues / Pull Requests や <a href="https://openorigin.link/">OpenOrigin フォーラム</a> での議論・フィードバックをお待ちしています。</sub></p>
