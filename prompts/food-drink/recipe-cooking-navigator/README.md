# レシピ調理ナビ：ChatGPT Project パッケージ v2

**対象は [Android公開版 v0.2.7](https://github.com/kapioka/recipe-cooking-navigator/releases/tag/v0.2.7) の Recipe / Feedback 2.0.0（v0.2.1と同じ形式） です。** 旧形式 v1 はアプリが自動変換しません。

## まず取り込みだけ試す

1. [豚の生姜焼き・2人分のサンプル](examples/recipe-v2.json)を開き、RawからJSONを保存、または本文をコピーします。
2. アプリのファイル取り込み、または「レシピを貼り付け」から開きます。
3. プレビューで料理名と人数を確認して保存します。AIアカウントやAPIキーは不要です。

比較用の[旧形式の拒否テスト](examples/recipe-v1-rejected.json)は、同じ本文に旧版番号を付けた意図的な失敗例です。警告が出て保存されないことを確かめるためのもので、調理用ではありません。古い形式を直すには数字だけを置換せず、元のレシピからv2仕様で作り直してください。

## 自分のレシピを作る

1. [project-instructions.md](project-instructions.md) を ChatGPT Project の指示に貼り付けます。
2. [Recipe v2](recipe-v2.schema.json)、[Feedback v2](feedback-v2.schema.json)、[連携仕様](chatgpt-integration.md) を Project のソースに追加します。旧v1のファイルが登録済みなら、この用途のProjectから外します。
3. 「豚の生姜焼きを2人分。取り込み用レシピを作って」と依頼します。返答をアプリで開き、プレビューを確認してから保存します。
4. 好みを使う場合だけ [好みテンプレート](cooking-profile.md) を自分用にコピーし、`profile_kind: user_profile` と `status: active` を設定して追加します。単発の評価は好みの設定に自動反映しません。

アプリ側の [Recipe / Feedback 仕様](https://github.com/kapioka/recipe-cooking-navigator/tree/v0.2.7/schemas) が正本。ここに同梱するv2 Schemaは配布版タグからのコピーです。旧資料は[旧公開版の履歴](https://github.com/kapioka/ai-prompt-library/tree/153bc276a489e413ea3734a700234db8aa976f97/prompts/food-drink/recipe-cooking-navigator)を参照してください。

## ライセンス

このパッケージの利用条件は[リポジトリのライセンス](../../../LICENSE)を参照してください。原本由来のSchema・サンプルは[同梱の Apache 2.0 ライセンス](LICENSE-Recipe-Cooking-Navigator)および[NOTICE](NOTICE-Recipe-Cooking-Navigator)に従います。
