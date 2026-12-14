# ChatGPT 連携契約（Recipe / Feedback 2.0.0）

対象は Android v0.2.1 の公開版。詳細実装は[配布版の正本](https://github.com/kapioka/recipe-cooking-navigator/blob/v0.2.1/docs/chatgpt-integration.md)を参照する。ChatGPTの出力は [Recipe v2](recipe-v2.schema.json) の完全なJSONを1件だけ。前後の説明文やコードフェンスを付けない。調理済みの記録は [Feedback v2](feedback-v2.schema.json) としてアプリから選択して共有する。

- 基準人数と対応可能な人数範囲を設定する。材料名と用途別の量を分離し、同一の物理量は一度だけ定義する。量が変動する本文は `amount_ref` で参照し、Stepや準備の必要量は `amount_ids` に列挙する。
- Feedbackでは改善元の `recipe_snapshot` と実調理の `cook_session` を区別する。Recipe IDを維持し、明示された新Revision番号を優先し、`parent_revision` は改善元を指す。評価がない場合は架空の調理実績やFeedbackを作らない。
- 食品安全を優先する。送信・保存の自動実行は前提にしない。プレビューを経て本人が保存する。
- 旧形式や壊れた入力は推測補完しない。元レシピから再作成するか、どの入力を確認するかを説明する。版番号だけの変更では変換できない。
- APIキー、秘密情報、端末内パス、全調理履歴、本人が選んでいないプロファイルを求めたり出力したりしない。
