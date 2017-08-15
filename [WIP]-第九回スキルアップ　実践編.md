# 概要
Twitterクライアントアプリを作成してください。<br>

### アカウントについて
ログインは、端末内に登録されているTwitterアカウントを使用してください。<br>
なお、ログインされていない場合は、設定画面へ遷移させること。<br>

### 利用するAPIについて
利用するAPIは、下記のとおりです。<br>
通信中は、インジケータを表示し、通信中である旨をユーザにわかるようにしてください。

#### タイムライン一覧取得API<br>
https://api.twitter.com/1.1/statuses/home_timeline.json<br>
https://dev.twitter.com/rest/reference/get/statuses/home_timeline<br><br>

#### 指定ユーザのタイムライン一覧取得API<br>
https://api.twitter.com/1.1/statuses/user_timeline.json<br>
https://dev.twitter.com/rest/reference/get/statuses/user_timeline

### サムネイル画像について
サムネイル画像は、アプリ内に保存されていないときは、オンラインから取得し、<br>
取得した画像をアプリ内に保存してください。<br>
アプリ内に保存されている場合は、その画像を利用して画面に表示してください。

### 通信環境について
オンライン時はTwitter APIを利用してタイムラインを表示してください。<br>
オフライン時は、「通信環境の良い場所で再度お試しください。」とアラートを表示してください。<br>

## 制限時間
120分

## 画面構成
### 1.設定画面（Twitterのアカウント情報）
予め、アカウントを作成しておいてください。<br>
本画面は、iPhoneの設定画面のため作成不要です。

<img width="320" alt="2017-08-11 8 04 03" src="https://user-images.githubusercontent.com/9479568/29195861-b3278950-7e6b-11e7-912d-43f8e6fe670a.png">

### 2.タイムライン画面
<img width="320" alt="2017-08-14 8 12 00" src="https://user-images.githubusercontent.com/9479568/29254072-5c8b2cc8-80c8-11e7-9fd6-8dbccd3f5c34.png">

#### 2.1. 表示項目
表示項目は、下記のとおりです。<br>
表示件数は、上位50件とする。

|表示項目| 取得元　 |
|---|---|
|ユーザ名| タイムラインAPIのuser.name|
|スクリーン名| タイムラインAPIのuser.screen_name |
|サムネイル画像| タイムラインAPIのuser.profile_image_url_httpsから取得 |
|ツイート文言| タイムラインAPIのtext |

#### 2.2. アクション
・タイムラインの該当セルをタップすると、指定ユーザのタイムライン画面へ遷移する

### 3.指定ユーザのタイムライン画面
<img width="280" alt="2017-08-15 12 24 33" src="https://user-images.githubusercontent.com/9479568/29301081-c0610f32-81b4-11e7-9b70-228aa5914c3b.png">

#### 3.1. 表示項目
表示項目は、下記のとおりです。<br>
表示件数は、上位20件とする。

|表示項目| 取得元　 |
|---|---|
|ユーザ名| タイムラインAPIのuser.name|
|スクリーン名| タイムラインAPIのuser.screen_name |
|サムネイル画像| タイムラインAPIのuser.profile_image_url_httpsから取得 |
|ツイート文言| タイムラインAPIのtext |

#### 3.2. アクション
・タイムラインボタンを押下すると、タイムライン画面へ戻る

## 制限事項
特になし。<br>
ライブラリ等自由に使って結構です。
