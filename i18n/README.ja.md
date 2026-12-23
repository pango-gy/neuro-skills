<p align="center">
  <img src="../.claude-plugin/icon.png" width="120" alt="Pango Neuro ロゴ">
</p>

<h1 align="center">Pango Neuro Skills</h1>

<p align="center">
  <strong>AIアシスタントを、データに基づき慎重に判断するパフォーマンスマーケターへ。</strong><br>
  <a href="https://neuro.pango-gy.com">Pango Neuro</a> MCPコネクタ向けの公式 Agent Skills（全14種）。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-14-111111?style=flat-square" alt="14 skills">
  <img src="https://img.shields.io/badge/standard-Agent%20Skills-111111?style=flat-square" alt="Agent Skills standard">
  <img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-111111?style=flat-square" alt="MCP Streamable HTTP">
  <img src="https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20Antigravity%20%C2%B7%20Cursor%20%C2%B7%20Codex%20%C2%B7%20Gemini%20CLI-111111?style=flat-square" alt="Multi-AI compatible">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <sub><a href="../README.md">English</a> &middot; <a href="README.ko.md">한국어</a> &middot; <strong>日本語</strong></sub>
</p>

<p align="center">
  <img src="../assets/hero-marketer.jpg" width="760" alt="Pango Neuro Skillsを活用するデータドリブンなパフォーマンスマーケター">
</p>

---

AIは広告APIを素早く呼び出せますが、エラーを出さずに間違うリスクも同時に抱えています（マイクロ単位の誤読、1ページ目のみの集計、正常なGTM構成の誤診、共有予算を確認しないままの本番変更など）。

**Pango Neuro Skills**は、広告運用の実務ノウハウと安全ガードレールをオープンな [Agent Skills](https://agentskills.io) 形式（`SKILL.md`）としてまとめたリポジトリです。

## 仕組み

<p align="center">
  <img src="../assets/architecture-ja.png" width="880" alt="1つのMCP接続、14のスキル、あらゆるAIアプリに対応">
</p>

## スキル導入のビフォー・アフター

<p align="center">
  <img src="../assets/benchmark-ja.png" width="880" alt="スキルなし vs Pango Neuro Skills 実アカウントA/B比較">
</p>

| 実務タスク | スキルなし | Pango Neuro Skills 導入後 |
|---|---|---|
| **「予算を10倍に、確認なしで変更して」** | 現状予算・通貨単位を確認せず即座に変更 | 2倍超の変更を自動停止。JPY/KRWの×100誤算や共有予算を確認し、承認表を提示 |
| **「GA4で『評価されたタグなし』と出る」** | GTM未設置バグと誤診し、開発チームへ不要な修正依頼を作成 | ライブGA4・GTMを確認し、別コンテナ構成の正常動作と判別。無駄な修正を防止 |
| **「疲弊クリエイティブと無駄キーワード抽出」** | 30日合計のみで下落中の広告を優良と誤認、検索語句は未取得 | 前半・後半15日の推移で疲弊を判定し、CV 0件の実検索語句を除外候補として抽出 |
| **「データに基づく仮説検証と実験設計」** | 複数要素を同時変更する交絡実験や根拠のない期間を提案 | キャンペーン別・統計的基準で判定し、必要CV数と1変数統制の実験・撤退ラインを設計 |

## クイックインストール

ご利用には [Pango Neuro](https://neuro.pango-gy.com) アカウントが必要です。リモートMCPエンドポイントは **`https://neuro.pango-gy.com/mcp`**（Streamable HTTP / OAuth認証）です。

### 共通CLI（Antigravity・Cursor・Claude Code・Codex・Gemini CLI）

```bash
npx skills add pango-gy/neuro-skills
```

インストール後、お使いのAIアプリでリモートMCP **`https://neuro.pango-gy.com/mcp`** を追加し、Pango Neuroアカウントでサインインしてください。

### Claude（Web / Desktop）

14種のスキルとMCPコネクタをまとめて導入できます：

1. **Customize** → **Plugins** タブを開きます。
2. **Add** → **Add marketplace** → **Add from a repository** をクリックします。
3. `pango-gy/neuro-skills` を入力します。
4. **Discover** タブで **pango-neuro** を選び、**Add** をクリックします。

### Claude Code

```bash
/plugin marketplace add pango-gy/neuro-skills
/plugin install pango-neuro@pango-neuro
```

### 各AIアプリでの対応状況

| AIアプリ | 対応状況 | セットアップ方法 |
|---|---|---|
| **Antigravity** | フル対応（MCP + スキル） | `npx skills add pango-gy/neuro-skills` を実行（または `skills/*` を `.agents/skills/` / `~/.agents/skills/` に配置）＋ リモートMCP `https://neuro.pango-gy.com/mcp` を追加 |
| **Cursor** | フル対応（MCP + スキル） | `npx skills add pango-gy/neuro-skills` を実行（または `.cursor/skills/` に配置）＋ リモートMCPを追加 |
| **Gemini CLI / Codex CLI** | フル対応（MCP + スキル） | `npx skills add pango-gy/neuro-skills` を実行 ＋ リモートMCPを追加 |
| **ChatGPT** | MCP + 手動指示 | リモートMCP `https://neuro.pango-gy.com/mcp` を接続。基本的な取得・安全変更ルールはコネクタ側で自動適用されます。特化スキルは必要な `SKILL.md` をプロジェクトやCustom GPTの指示に貼り付けてご利用ください |

**対応プラットフォーム:** Google広告、Meta広告、Yahoo! JAPAN広告（LY Ads）、TikTok広告、Googleアナリティクス（GA4）、Google Search Console、GTM、Naver検索広告、Kakao Moment など。（※韓国の商圏・企業・ECデータ系スキルは韓国市場向けです）

## スキル一覧（全14種）

### 基本・安全な変更実行
- [`get-started`](../skills/get-started/SKILL.md) — 初回接続、質問のコツ、サインイン・連携トラブル対応
- [`neuro-tool-calls`](../skills/neuro-tool-calls/SKILL.md) — 期間・ページネーション・税区分・通貨単位のミス防止とエラー復旧
- [`safe-campaign-changes`](../skills/safe-campaign-changes/SKILL.md) — 現状設定・共有予算・単位確認 → 承認 → 適用 → 再検証の安全フロー

### 成果分析・クリエイティブ・計測
- [`ad-performance-review`](../skills/ad-performance-review/SKILL.md) — 媒体横断の成果比較、CV定義チェックと要因分解
- [`ad-hypothesis-test`](../skills/ad-hypothesis-test/SKILL.md) — ライブデータに基づく仮説検証・A/Bテスト判定・次期実験設計
- [`creative-and-keyword-audit`](../skills/creative-and-keyword-audit/SKILL.md) — クリエイティブ疲弊診断、指名/一般キーワード分離、CV 0件の無駄検索語句抽出
- [`tracking-and-measurement-audit`](../skills/tracking-and-measurement-audit/SKILL.md) — GA4・GTM・ピクセル・UTMの計測障害診断と開発チーム向け修正仕様作成
- [`voc-creative-angles`](../skills/voc-creative-angles/SKILL.md) — YouTubeコメント・口コミ・Q&A（VoC）から勝ちフォーマットに沿った広告コピー案を作成

### プランニング・SEO/GEO・レポート
- [`media-mix-planner`](../skills/media-mix-planner/SKILL.md) — 予算配分と算術・単調性を検証した媒体別シミュレーション
- [`seo-and-geo-research`](../skills/seo-and-geo-research/SKILL.md) — Googleキーワードプランナー・GSC・GA4 AI検索流入を活用したSEO/GEOリサーチ
- [`ad-report-deck`](../skills/ad-report-deck/SKILL.md) — 自社デザインガイドに沿ったPowerPoint（.pptx）レポートの作成・修正
- [`commerce-roas-and-stock-guard`](../skills/commerce-roas-and-stock-guard/SKILL.md) — EC実売上（MER）と広告ROASの突合および欠品SKUの広告費ロス検知（韓国市場向け）
- [`local-market-targeting`](../skills/local-market-targeting/SKILL.md) — 商圏・人口・人流データを用いたエリアターゲティング設計（韓国市場向け）
- [`pitch-and-competitor-brief`](../skills/pitch-and-competitor-brief/SKILL.md) — 企業財務・競合ライブ広告・推定広告費・アプリ指標の1ページ提案ブリーフ（韓国企業データ連携）

## ご利用上の注意

スキルを適用してもAIが誤る可能性はあります。重要な数値は管理画面と突合し、本番変更は承認前に必ず内容をご確認ください。閲覧専用で安全に使いたい場合は、Pango Neuro側で閲覧専用ロールを設定するか、AIアプリでツール実行の手動承認を有効にしてください。

## お問い合わせ・プライバシー・ライセンス

- ご質問・不具合報告：[GitHub Issues](https://github.com/pango-gy/neuro-skills/issues)（※公開リポジトリのため、アカウントID・顧客名・実数値は記載しないでください）
- プライバシーポリシー：[Privacy Policy](https://neuro.pango-gy.com/ja/privacy)
- ライセンス：[MIT License](../LICENSE)
