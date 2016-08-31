Ruby on Rails用のアプリケーションテンプレートです。

ruby、rails、phantomjs、mysql、dockerが利用可能な環境で動作します。
環境構築については[こちら](環境構築)を参照してください。

rails5_template.rbの実行方法
---------

```
$ rails new hoge_app -d mysql -T --skip-bundle -m https://raw.github.com/tk-hamaguchi/rails_templates/master/rails5_template.rb
```
```
    Do you want to use bootstrap? yes
```
```
$ cd hoge_app
```
```
$ bundle exec rake db:drop db:create db:migrate && RAILS_ENV=test rake db:migrate
```
```
$ rails s
```



rails5_template.rbの処理内容
--------

`rails5_template.rb`は下記の処理を行うテンプレートです。


### 1. Gemの追加

Gemfileへ下記のGemを追加します

* コメントアウトを外しているGem
 * therubyracer
 * bcrypt
 * redis
* プロダクションに追加しているGem
 * rails-i18n
 * config
 * haml-rails
 * devise
 * devise-i18n
 * email_validator
 * simple_form
 * kaminari
 * figaro
 * paranoia
 * bootstrap (bootstrap選択時)
 * font-awesome-rails (bootstrap選択時)
 * rails-assets-tether (bootstrap選択時)
* ドキュメント・静的解析用Gem
 * yard
 * rubocop
 * rubocop-checkstyle_formatter
 * brakeman
 * bullet
* 開発・試験用Gem
 * pry-byebug
 * timecop
 * rspec-rails
 * rails-controller-testing
 * factory_girl_rails
 * faker
 * faker-japanese
 * shoulda-matchers
 * simplecov
 * simplecov-rcov
 * coderay
 * cucumber-rails
 * database_cleaner
 * aruba
 * poltergeist
 * letter_opener

### 2. Railsの設定変更

* タイムゾーンの変更
 * `Rails.application.config.time_zone = 'Tokyo'`
* デフォルト言語の設定
 * `Rails.application.config.i18n.default_locale = :ja`
* production用のデータベースを`ENV['DATABASE_URL']`から読む
* ViewをERBからhamlへコンバート
* `config/database.yml`及び`config/cable.yml`の退避

### 3. Gitの設定

* `.gitignore`の追記

### 4. 各種View及びlayoutの作成

TBD

### 5. 各Gemの初期化

* figaro
* config
* haml
* rspec
* simple_form
* kaminari
* devise

### 6. バージョン指定

* `lib/#{app_name}/version.rb`にバージョンを定数で指定

### 7. RSpecの設定

* `spec/support/`配下の追加読み込み
* `shoulda_matchers`の読み込み
* Deviseのテストヘルパー適用
* simplecovの読み込み

### 8. SimpleFormの設定

* bootstrap4を活用できる設定ファイルの追加

### 9. Deviseの設定とユーザモデル作成

* `config.action_mailer.default_url_options = { host: 'localhost:3000' }`
* `config.timeout_in = Rails.env.test? ? 10.seconds : 30.minutes`
* `config.remember_for = Rails.env.test? ? 30.seconds : 2.weeks`
* `config.secret_key`の有効化
* `resource_name`、`resource`、`devise_mapping`のメソッド追加
* `username`フィールドと論理削除を加えたUserモデル作成
* アカウント登録、ログイン、パスワード再発行ページの作成
* コントローラとのマッピング作成
* 各種ユニットテストの作成

### 10. rubocopの設定

* `.rubocop.yml`の生成

### 11. cucumberの設定

* database_cleanerの設定
* PhantomJS用の設定
* アカウント登録、ログイン、パスワード再発行、セッションタイムアウト、ログイン情報の記憶に対する試験シナリオ追加

### 12. Rakefileの追加設定

* rspecタスクの追加
* cucumberタスクの追加
* yardタスクの追加
* rubocopタスクの追加
* brakemanタスクの追加
* ドキュメント生成タスクの追加
* デフォルトタスクの変更

### 13. Docker用の設定生成

* `Dockerfile`の生成
* `docker-compose.yml`の生成
* Nginx用の設定ファイル生成


生成後の開発
--------

### 生成したアプリケーションのディレクトリに移動

`cd YOUR_APP_NAME`

### 開発・試験用データベースの作成

`bundle exec rake db:drop db:create db:migrate && RAILS_ENV=test rake db:migrate`

### 生成内容の確認

`git status -u`でシンプルに`rails new`した時点からの差が表示されます

### 各種ドキュメントの試験生成

`bundle exec rake docs`でドキュメントが生成されます。
生成されたドキュメントは`docs`フォルダ内に生成されます

### Dockerでのプロダクションイメージ確認

`docker-compose up`を実行することにより、Dockerを利用したproduction環境設定下での実行確認を行えます。
実行している環境は、`http://#{DockerMachineのIPアドレス}/`をブラウザで開くことで確認が可能です

### コミット・プッシュ等各タイミング毎のテスト

`rake`を実行することにより、ユニットテスト（rspec）、インテグレーションテスト(cucumber)、詳細設計書(yard)、コーディング規約確認(rubocop)、セキュリティスキャン(breakman)を一通り実行するため、各タイミングに合わせて手軽に確認を行えます