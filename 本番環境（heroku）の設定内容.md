# heroku url
- アプリ： https://my-tweet-research.herokuapp.com/
  ※Bassi認証を設定済み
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

# herokuのログ確認方法
- CLI(コマンドインターフェース）で確認する場合

`heroku logs --app my-tweet-research`  #直近のログを表示

`heroku logs --tail --app my-tweet-research` #直近のログを表示＆自動更新

- GUI(Web画面）で実施する場合

ダッシュボードの右上の「More」→「View logs」から確認

# heroku上でbashを操作する場合

`heroku run bash --app my-tweet-research`

