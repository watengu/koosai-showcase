# koosai 静的展示版（ローカルスナップショット）

本番サイト「交際クラブ比較案内 koosai」（https://koosai-review.vercel.app ）の公開ページを、見せるだけの展示用にそのまま保存した静的コピーです。
**このフォルダはローカル保存のみで、公開・アップロードはしていません。**

- 取得日時：2026-11-05（JST）
- 取得元：https://koosai-review.vercel.app
- 保存ページ数：27

## ページ一覧

| ローカルファイル | 元のURL |
|---|---|
| index.html | / |
| ranking/index.html | /ranking |
| compare/index.html | /compare |
| simulator/index.html | /simulator |
| method/index.html | /method |
| about/index.html | /about |
| for-clubs/index.html | /for-clubs |
| for-business/index.html | /for-business |
| removal/index.html | /removal |
| privacy/index.html | /privacy |
| reviews/index.html | /reviews |
| reviews/post/index.html | /reviews/post |
| articles/index.html | /articles |
| articles/fee-total-guide/index.html | /articles/fee-total-guide |
| articles/suspicious-club-checklist/index.html | /articles/suspicious-club-checklist |
| articles/mens-grooming-checklist/index.html | /articles/mens-grooming-checklist |
| items/tokyo-ritz/index.html | /items/tokyo-ritz |
| items/minami-aoyama-classy/index.html | /items/minami-aoyama-classy |
| items/sample-amethyst/index.html | /items/sample-amethyst |
| items/sample-etoile/index.html | /items/sample-etoile |
| items/sample-hakua/index.html | /items/sample-hakua |
| items/sample-lumiere/index.html | /items/sample-lumiere |
| items/sample-regent/index.html | /items/sample-regent |
| items/sample-rin/index.html | /items/sample-rin |
| items/sample-sogetsu/index.html | /items/sample-sogetsu |
| items/sample-tsukikage/index.html | /items/sample-tsukikage |
| items/sample-vert/index.html | /items/sample-vert |

クラブ詳細は公開中の11社分のみ。未公開のセレクティブクラブ（/items/selective-club）は本番でも 404 で、含まれていません。
/mirror/ 配下、/api/ 配下、/club-admin 配下は取得対象から除外しています。

## リンクの扱い

- ページ同士の内部リンクは、ローカルファイルへの相対リンクに書き換え済み（全547件の解決を確認）
- フォルダ内の index.html をブラウザで開けば、ページ遷移つきで閲覧できます

## 制約（重要）

1. **アセットは本番参照のまま**：画像・CSS・JS はローカルに保存せず、本番サイト（koosai-review.vercel.app）の絶対URLを参照しています。表示にはネット接続が必要です。本番側で画像が差し替わったり消えたりすると、展示版の表示も変わります
2. **取り下げは反映されません**：静的コピーのため、本番でクラブが取り下げ・非表示になっても、展示版には残り続けます
3. **実在クラブ2件（東京Ritz／南青山Classy）は、本番の公開状態のまま含まれています**。この展示版を誰かに見せる形で公開してよいかは、Ao の最終判断待ちです（未判断の間は公開しない）
4. **動的機能は動きません**：口コミ投稿フォーム（reviews/post）の送信、シミュレーターの計算、クラブ側の取り下げ操作など、裏側のプログラムが要る機能は表示のみで動作しません
5. 内容は 2026-11-05 取得時点のものです。本番の更新は自動では反映されません
