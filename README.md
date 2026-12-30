# AI Prompt Library

ChatGPTやその他のAIツールで再利用できる、日本語中心の公開プロンプト集です。

単にプロンプト本文を置くだけでなく、用途、必要機能、バージョン、更新履歴を含めて管理し、継続的に改善できる形を目指します。

## Prompts

### 個別株・企業分析

- [日本株 企業業績・ファンダメンタル分析 — ChatGPT Project Package](prompts/equity-analysis/japanese-company-fundamental-analyzer/README.md)  
  日本の上場企業を、過去・現在・将来の順に調査し、KPI・セグメント、シナリオ・バリュエーション、最新開示・経営方針の3方向から段階的に分析するChatGPT Project向けパッケージです。

### 市場分析

- [週次グローバル市場モニター](prompts/market-analysis/weekly-global-market-monitor.md)  
  世界の主要株式4地域とVIX、米10年金利、DXY、HYG、金、原油を横断し、市場レジーム、急変リスク、Compression、レジーム転換、Cycle、地域順位を週次評価します。Exact Quantが利用できない場合も、定義済みRobust Fallbackでレポートを完成させる設計です。

### 言語学習

- [英会話スピーキングトレーナー — ChatGPT Project Package](prompts/language-learning/english-speaking-trainer/README.md)  
  Speaking First、段階的ヒント、重要表現の再利用、Retrieval Practiceを重視し、必要な場面で英語を即座に口から出せる状態を目指すChatGPT Project向けパッケージです。

### 自己理解・自己再発見

- [自己再発見・自己理解プロンプト集 — 12領域・48種類](prompts/self-understanding/self-rediscovery-48-prompts.md)  
  自分の価値観や好み、人生の転機を対話で整理する48種類のプロンプト。研究由来の手法との関係、統合プロンプト、検証方法と注意事項を収録。

- [自己理解レーダープロファイル — 8軸・48問・Instagram画像生成](prompts/self-understanding/self-understanding-8-axis-48q-instagram-profile.md)  
  8軸の自己回答チェックを起点に、追加質問・個別分析と、女性誌風のInstagram投稿画像まで制作するChatGPT用プロンプト。

### 食・飲料

- [ボトル・ラベルから楽しむ酒類ガイド](prompts/food-drink/bottle-label-drink-guide.md)  
  ワイン、日本酒、ウイスキー、焼酎のボトルやラベル画像から商品を識別し、酒類別の星評価、初心者向け解説、料理との相性、飲み方、条件を満たす場合は雑誌風の商品紹介画像まで生成するプロンプトです。

### エージェント運用

- [Muse運用ルール集 — バカにならないための13項目](prompts/agent-operations/muse-operations-rules.md)  
  終了登録簿、プレイブック分離、週次メモリチェックなど、個人エージェントを長く使っても劣化させない運用ルール。新しいMuseに最初に読ませる想定。

### Museスペース

- [ちかベル簡易版プロンプトセット](prompts/muse-spaces/chikaberu-lite.md)  
  行きたい場所を登録して、近くに来たら思い出す簡易スペースをMuseに作らせるプロンプト集。自動通知の本格版Androidアプリへの誘導付き。

- [週末お出かけピックアッププロンプトセット](prompts/muse-spaces/weekend-outing.md)  
  Instagram連携で週末候補を集めてスペースに貯める本格運用のプロンプト集。情報源とエリアはラジオボタンで選択。

- [レシピ調理ナビ簡易版プロンプトセット](prompts/muse-spaces/recipe-navi-lite.md)  
  短い希望文からAIが詳細レシピを作り、1ステップずつ調理を進める簡易スペースのプロンプト集。本格版Androidアプリへの誘導付き。

- [外食チェーンお得カレンダープロンプトセット](prompts/muse-spaces/restaurant-deals.md)  
  近くのチェーン店のお得情報と季節メニューを週1回集めてカレンダースペースに貯めるプロンプト集。対象地域は市区町村名／駅名／現在地周辺から任意に設定。

- [店舗別価格調査プロンプトセット](prompts/muse-spaces/price-survey.md)  
  買い物リスト品目の価格を実店舗・公式通販・価格比較最安に分けて貯め、週1チェックで値上げや最安を追う本格運用のプロンプト集。AI重複統合と家電の工事費内訳付き。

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
