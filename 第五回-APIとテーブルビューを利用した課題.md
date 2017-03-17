# 概要
エリア選択画面よりあるエリアを選択し、レストラン一覧を表示する。

## 画面構成

### ①エリア選択画面
plistファイルより東京都のエリア情報を取得し、一覧形式で画面に表示する。<br>
表示項目は、エリア名。

<img width="200" alt="2017-03-17 21 46 23" src="https://cloud.githubusercontent.com/assets/9479568/24043844/023d8892-0b5c-11e7-90dd-927fdea8f204.png">

### ②レストラン一覧画面
該当エリアのレストラン一覧を表示する。<br>
表示項目は、店名、最寄り駅（徒歩何分）、住所、電話番号、予算、サムネイル画像。<br>

<img width="200" alt="2017-03-17 21 47 52" src="https://cloud.githubusercontent.com/assets/9479568/24043859/0cd6fbee-0b5c-11e7-88f3-ee650d216b8f.png">

## API
レストラン一覧は、ぐるなびのレストラン検索APIより取得する。<br><br>
※なお、1リクエストあたりの取得件数は50件とする。<br>
一覧の最下部へスクロールしたときに、51件目以降を追加で取得する。<br>

http://api.gnavi.co.jp/api/manual/restsearch/

### リクエストパラメタ

| パラメータ名 | 必須 | 型 | 説明 | 備考 |
|---|---|---|---|---|
|keyid|◯| string | アクセスキー |ぐるなびより提供されたアクセスキー|
|format| | string| レスポンス形式| xmlまたはjson(callback関数指定時にJSONP形式で出力) |
|areacode_l| | string| エリアLコード| コードはエリアLマスタ取得APIより取得 |
|hit_per_page| | integer| ヒット件数| 一度リクエストで得るレスポンスデータの最大件数（デフォルト:10） |
|offset_page| | integer| 検索開始位置| 検索開始ページ位置（デフォルト:1） |

### レスポンスデータ

<img width="1000" alt="2017-03-17 22 24 46" src="https://cloud.githubusercontent.com/assets/9479568/24044957/c8032952-0b60-11e7-8a9c-c3c7c3195859.png">
<img width="1000" alt="2017-03-17 22 25 19" src="https://cloud.githubusercontent.com/assets/9479568/24044965/cb49d534-0b60-11e7-9ca7-f3a9a137b0db.png">
<img width="1000" alt="2017-03-17 22 26 04" src="https://cloud.githubusercontent.com/assets/9479568/24044967/cd878dbe-0b60-11e7-830b-bddda412c823.png">


