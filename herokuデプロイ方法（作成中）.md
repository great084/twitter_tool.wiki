# 注意点
- アプリはpostgresqlにて作成
- 複数人開発の場合、共同編集者のメールアドレスの追加が必要（１番下参照）

# 初回操作

### 1. Webにてherokuアカウント作成

### 以後、ターミナル操作

### 2. herokuにデプロイしたいディレクトリに移動

### 3. `heroku login`

### 4. `heroku create`

### 5. `bundle install`

### 6. `git push heroku master`

### 7. `heroku run rake db:migrate`

### 8. 実際にURLを叩き、Webページ確認

以後、マージしたタイミングで6,8を繰り返す(適宜、7を実行)


# その他herokuコマンド
### 環境設定確認方法
`heroku config`

### 環境変数設定方法
`heroku config:set ENV_VAR="環境変数を指定" --app "アプリ名を指定"`

# 共同編集者追加方法
`heroku access:add ojoe@example.com`