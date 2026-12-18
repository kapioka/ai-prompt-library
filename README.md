# AI Prompt Library

ChatGPTやその他のAIツールで再利用できる、日本語中心の公開プロンプト集です。

単にプロンプト本文を置くだけでなく、用途、必要機能、バージョン、更新履歴を含めて管理し、継続的に改善できる形を目指します。

## Prompts

### 調査・検証

- [AIを替えても使える｜判断と検証の運用手順](prompts/research/portable-reasoning-and-verification.md)  
  検証の深さを調整し、未解決の論点を別のAIへ引き継ぐ完全版。導入・復元手順と移行テスト・採点表付き。

### 個別株・企業分析

- [日本株 企業業績・ファンダメンタル分析 — ChatGPT Project Package](prompts/equity-analysis/japanese-company-fundamental-analyzer/README.md)  
  日本の上場企業を、過去・現在・将来の順に調査し、KPI・セグメント、シナリオ・バリュエーション、最新開示・経営方針の3方向から段階的に分析するChatGPT Project向けパッケージです。

### 市場分析

- [週次グローバル市場モニター](prompts/market-analysis/weekly-global-market-monitor.md)  
  世界の主要株式4地域とVIX、米10年金利、DXY、HYG、金、原油を横断し、市場レジーム、急変リスク、Compression、レジーム転換、Cycle、地域順位を週次評価します。Exact Quantが利用できない場合も、定義済みRobust Fallbackでレポートを完成させる設計です。
- [投資統合ダッシュボード — Muse移植キット](prompts/market-analysis/investment-dashboard-muse/README.md)  
  PC／Python向け週次グローバル市場モニターの発展版。週次市場分析に日次の投資信託買い増し条件チェック、永続ダッシュボード、定期ジョブを統合するMuse向け仕様キット。監視ファンドは利用者が登録します。

### 言語学習

- [英会話スピーキングトレーナー — ChatGPT Project Package](prompts/language-learning/english-speaking-trainer/README.md)  
  Speaking First、段階的ヒント、重要表現の再利用、Retrieval Practiceを重視し、必要な場面で英語を即座に口から出せる状態を目指すChatGPT Project向けパッケージです。

- [英会話の先生｜音声レッスンと次回メモ](prompts/language-learning/english-voice-coach.md)  
  先生から一問ずつ話しかける音声英会話。効いた助けを短いメモに残して次回の練習へ。外部連携不要。

### 自己理解・自己再発見

- [自己再発見・自己理解プロンプト集 — 12領域・48種類](prompts/self-understanding/self-rediscovery-48-prompts.md)  
  自分の価値観や好み、人生の転機を対話で整理する48種類のプロンプト。研究由来の手法との関係、統合プロンプト、検証方法と注意事項を収録。

- [自己理解レーダープロファイル — 8軸・48問・Instagram画像生成](prompts/self-understanding/self-understanding-8-axis-48q-instagram-profile.md)  
  8軸の自己回答チェックを起点に、追加質問・個別分析と、女性誌風のInstagram投稿画像まで制作するChatGPT用プロンプト。

### 食・飲料

- [ボトル・ラベルから楽しむ酒類ガイド](prompts/food-drink/bottle-label-drink-guide.md)  
  ワイン、日本酒、ウイスキー、焼酎のボトルやラベル画像から商品を識別し、酒類別の星評価、初心者向け解説、料理との相性、飲み方、条件を満たす場合は雑誌風の商品紹介画像まで生成するプロンプトです。

### ゲーム・ゲーミングツール

- [Apex ダッシュボード — Muse公開仕様キット](prompts/gaming/apex-dashboard/README.md)  
  Museを使い、Apex Legendsの現在・次のマップ、残り時間、ミックステープのモード種別、お気に入り通知、公式アップデートをゲーム外で手軽に確認するための非公式ファンメイドツールの仕様・再実装キットです。リポジトリ共通のCC0 1.0 Universalを適用します。

すべてのプロンプトは [プロンプト一覧](prompts/README.md) から確認できます。

## 使い方

### 単一プロンプト

1. 使用したいプロンプトのMarkdownファイルを開く
2. `プロンプト本文` 以降をコピーする
3. 対応するAIへ貼り付ける
4. 必要に応じて定期実行や追加条件を設定する

### Project Package

複数ファイルで構成されるProject Packageは、各パッケージの `README.md` を入口にします。

`project-instructions.md` をChatGPT ProjectのProject Instructionsへ貼り、READMEで「必須」「推奨」とされている補助ファイルをProject Filesへ追加してください。

各プロンプトには必要な機能や前提条件を記載しています。Web検索、市場データ、ファイル参照、高度計算などが必要なものは、利用環境によって結果が変わる場合があります。

## リポジトリ構成

```text
ai-prompt-library/
├─ README.md
├─ LICENSE
├─ prompts/
│  ├─ README.md
│  └─ <category>/
│     ├─ <prompt-name>.md
│     └─ <project-package>/
│        ├─ README.md
│        ├─ project-instructions.md
│        └─ <support-files>.md
├─ templates/
│  └─ prompt-template.md
└─ docs/
   └─ repository-structure.md
```

詳しい命名・運用ルールは [リポジトリ構成ルール](docs/repository-structure.md) を参照してください。

## 新しいプロンプトの追加

単一プロンプトは [共通テンプレート](templates/prompt-template.md) を基準に作成します。

原則として、

- 単一プロンプトは1プロンプト1ファイル
- 複数ファイルが実行品質や保守性を実際に改善する場合だけProject Packageを使用
- 用途別カテゴリで整理
- 英小文字 `kebab-case` のパス
- 本文は日本語可
- バージョンと更新日を明記

とします。

## 方針

- 未確認の事実や数値をプロンプト側で要求しない
- AI固有機能への依存がある場合は明示する
- 長大なプロンプトでも、目的・前提・Fallback・停止条件を明確にする
- 既存プロンプトの意味を変更するときはバージョンを更新する
- Project Packageでも同じ指示を複数ファイルへ無用に重複させない

このリポジトリは今後、実際に公開するプロンプトが増えた時点でカテゴリや補助構造を追加していきます。

## ライセンス

このリポジトリで公開する内容は、個別に別条件を明記したものを除き、[CC0 1.0 Universal](LICENSE) の下で公開します。

コピー、改変、再配布、商用利用を含め、可能な限り自由に利用できます。クレジット表記も必須ではありません。

ただし、第三者が権利を有する商標、外部データ、引用物などの権利まで放棄するものではありません。
