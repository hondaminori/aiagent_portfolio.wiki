`normalize.py` は “地味だけど一番効く” 層なので、方針だけきっちり決めておくのは正解です。

## normalize.py の役割（方針）

目的は一言で：

**「source から来たバラバラの Document を、後工程（chunk/embed/retrieve）が扱いやすい“共通の形”に整える」**

### やること（推奨）

1. **空/ゴミの除去**

* `page_content` が空、空白だけ、極端に短いものを捨てる（またはログ）
* 同じページが重複していたら除外（余裕があれば）

2. **テキストの正規化**

* 改行や連続スペースを整理（例：`\r\n` → `\n`, `\n\n\n` を `\n\n` に）
* ヘッダ/フッタのノイズが明確なら除去（最初はやりすぎないでOK）
* 文字種の正規化（全角/半角）は“必要が出てから”でOK（やりすぎると事故る）

3. **メタデータの標準化（最重要）**
   後で「根拠表示」「デバッグ」「削除」「権限」などに効きます。最低限これだけ揃えるのがおすすめ：

* `source_type`: `"pdf" | "csv" | "db" | "googledrive"`
* `source_name`: ファイル名/テーブル名/Driveファイル名など
* `source_path_or_id`: パス or ID（DriveならfileId）
* `page`: PDFならページ番号（あれば）
* `ingested_at`: 取り込み日時（任意）
* `title` / `url`: あれば

※ LangChain の Document を使うなら `doc.metadata` に統一して入れる。

4. **id系を“軽く”用意（doc_id見送りでも）**
   「全削除でOK」と言っていたので必須ではないですが、将来のために

* `source_key = f"{source_type}:{source_path_or_id}"` みたいな **軽い識別子**
  だけ入れておくと、後で doc_id を入れたくなった時に移行が楽です。

## やらないこと（今は不要）

* embedding しない
* chunk しない
* vectorstore に触らない
* 複雑なノイズ除去（まずは最低限で）

## I/F（形だけ決める）

normalize は基本この形が安定します：

* 入力：`List[Document]`
* 出力：`List[Document]`（同じ型で返す）
* 副作用：なし（ログ程度）

## 実装のコツ

* 「正規化ルール」は増えがちなので、**関数を小さく分ける**

  * `clean_text(text) -> text`
  * `normalize_metadata(meta) -> meta`
  * `is_valid(doc) -> bool`
* 最初は “ルール弱め” で開始 → 実データ見て強化、が最短です。

---

この方針で `normalize.py` を書けば、次の `chunk.py` がすごく素直に書けます。
書けたら `normalize.py` を貼ってください。責務の境界（やりすぎ/足りない）だけレビューします。
