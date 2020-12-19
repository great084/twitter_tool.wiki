# heroku url
- アプリ： https://my-tweet-research.herokuapp.com/
- ダッシュボード： https://dashboard.heroku.com/apps/my-tweet-research

アプリ名：my-tweet-research

# デプロイの方法
herokuへのデプロイはgithubのmasterにマージされたタイミングで
自動的にデプロイされる設定にしています。

## デプロイ元ブランチ、デプロイタイミング
デプロイ元リポジトリ＆ブランチ：`https://github.com/great084/twitter_tool/`の`master`ブランチ<br />
デプロイタイミング：上記リポジトリ・ブランチにマージされたタイミング

## 自動デプロイ内容
- githubからのpull
- ソースのコンパイル・ビルド
- bundlerによるgemのインストール
- yarnによるjsライブラリのインストール
- asset(scss, imageなど）のプリコンパイル
- DBのマイグレーション（Procfileへの設定による）

## 自動デプロイのログ確認方法
以下のactiviyから、ビルドログを確認可能<br />

https://dashboard.heroku.com/apps/my-tweet-research/activity

## 手動で設定が必要な内容

### 環境変数の設定
github管理でないため手動で設定が必要。
local環境では、`.env`に記載していたが、herokuではconfigに設定する

- CLI(コマンドインターフェース）で実施する場合

`heroku config:set ENV_NAME="環境変数を指定" --app my-tweet-research`

- GUI(Web画面）で実施する場合

以下のURLの「Config Vars」から設定する

https://dashboard.heroku.com/apps/my-tweet-research/settings


# 以下は、編集前の記事内容（今後削除予定）

```
# 注意点
- アプリはpostgresqlにて作成
- 複数人開発の場合、共同編集者のメールアドレスの追加が必要（１番下参照）

# 初回操作

### 1. Webにてherokuアカウント作成

### 以後、ターミナル操作

### 2. herokuにデプロイしたいディレクトリに移動

### 3. `heroku login`

### 4. ローカルリポジトリとherokuアプリの紐付け
- 新規アプリデプロイ(オーナー)　`heroku create`
- すでにデプロイ済みのアプリに紐づけ(共同開発者)　`heroku git:remote --app アプリ名`

### 5. `bundle install`

### 6. `git push heroku master`

### 7. `heroku run rake db:migrate`

### 8. `heroku open`

以後、マージしたタイミングで6,8を繰り返す(適宜、7を実行)


# その他herokuコマンド
### 環境設定確認方法
`heroku config`

### 環境変数設定方法
`heroku config:set ENV_VAR="環境変数を指定" --app "アプリ名を指定"`

### herokuのデプロイ削除
`heroku apps:destroy --app アプリ名 --confirm アプリ名`

# 共同編集者追加方法
`heroku access:add ojoe@example.com`
```