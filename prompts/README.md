# プロンプト一覧

このディレクトリには、用途別に整理した公開プロンプトを格納します。

[各プロンプトの正常例・失敗例](../docs/prompt-check-cases.md)

## カテゴリ

### 調査・検証

- [AIを替えても使える｜判断と検証の運用手順](research/portable-reasoning-and-verification.md)  
  検証の深さを調整し、未解決の論点を別のAIへ引き継ぐ完全版。導入・復元手順と移行テスト・採点表付き。

### 個別株・企業分析

- [日本株 企業業績・ファンダメンタル分析 — ChatGPT Project Package](equity-analysis/japanese-company-fundamental-analyzer/README.md)  
  日本の上場企業を、過去・現在・将来の順に整理し、KPI・セグメント、シナリオ・バリュエーション、最新開示・経営方針を番号選択で深掘りするChatGPT Project向けパッケージ。

### 市場分析

- [週次グローバル市場モニター](market-analysis/weekly-global-market-monitor.md)  
  世界の主要株式市場とクロスアセットを横断し、市場レジーム、急変リスク、ボラティリティ収縮、レジーム転換兆候、地域順位を週次で評価するプロンプト。
- [投資統合ダッシュボード — Muse移植キット](market-analysis/investment-dashboard-muse/README.md)  
  PC／Python向け週次グローバル市場モニターの発展版。週次市場分析＋日次の買い増し条件チェック＋永続ダッシュボードをMuseで実装する仕様キット。

### 言語学習

- [英会話スピーキングトレーナー — ChatGPT Project Package](language-learning/english-speaking-trainer/README.md)  
  答えを先に見せず、Speaking First、段階的ヒント、重要表現の再利用、Retrieval Practiceを重視して、英語を必要な場面で即座に口から出す力を鍛えるChatGPT Project向けパッケージ。

- [英会話の先生｜音声レッスンと次回メモ](language-learning/english-voice-coach.md)  
  先生から一問ずつ話しかける音声英会話。効いた助けを短いメモに残して次回の練習へ。外部連携不要。

### 自己理解・自己再発見

- [自己再発見・自己理解プロンプト集 — 12領域・48種類](self-understanding/self-rediscovery-48-prompts.md)  
  過去、好み、価値観、強み、感情、対人関係、未来を12領域・48種類で整理。統合インタビュー、反証・行動検証、原典リンクと安全上の注意を含む公開用プロンプト集。

- [自己理解レーダープロファイル — 8軸・48問・Instagram画像生成](self-understanding/self-understanding-8-axis-48q-instagram-profile.md)  
  48問の4択と逆転項目・正規化で8軸を整理し、追加質問による個別分析と、女性誌風のInstagram用ペライチ画像を生成するChatGPT向けプロンプト。

### 食・飲料

- [Recipe Cooking Navigator — ChatGPT Project Package](food-drink/recipe-cooking-navigator/README.md)  
  料理相談、完成Recipe JSON生成、アプリへの取り込み、調理後Feedback JSONからのRevision生成を一貫して扱うChatGPT Project向けパッケージ。

- [ボトル・ラベルから楽しむ酒類ガイド](food-drink/bottle-label-drink-guide.md)  
  ワイン、日本酒、ウイスキー、焼酎のボトルやラベル画像から商品を識別し、酒類別の星評価、初心者向け解説、料理との相性、飲み方、条件を満たす場合は雑誌風の商品紹介画像まで生成するプロンプト。

### ゲーム・ゲーミングツール

- [Apex ダッシュボード — Muse公開仕様キット](gaming/apex-dashboard/README.md)  
  Museを使い、Apex Legendsの現在・次のマップ、残り時間、ミックステープのモード種別、お気に入り通知、公式アップデートをゲーム外で手軽に確認するための非公式ファンメイドツールの仕様・再実装キットです。リポジトリ共通のCC0 1.0 Universalを適用します。

## 追加ルール

単一プロンプトは原則として次の形式で配置します。

```text
prompts/<category>/<prompt-name>.md
```

複数ファイルが実行品質や保守性を実際に改善するChatGPT Project向けプロンプトは、Project Packageとして次の形式を使用できます。

```text
prompts/<category>/<package-name>/
├─ README.md
├─ project-instructions.md
└─ <support-files>.md
```

Project Packageでは `README.md` を公開入口にし、必須・推奨・任意ファイルを明示します。

ファイル名とカテゴリ名は英小文字の `kebab-case` を使用します。

詳細は [リポジトリ構成ルール](../docs/repository-structure.md) を参照してください。
