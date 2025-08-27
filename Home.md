# 概要 
- GET編
    - viewを知る
    - 実践：https://github.com/NaCl-Ltd/intern-2025-F/issues/1
- POST編
    - 実践：https://github.com/NaCl-Ltd/intern-2025-F/issues/2

# railsとは
- Rubyを使用したWebアプリ向けフレームワーク

# Webアプリを作ろう
## 主要なディレクトリ
### app
Webアプリの中身となるファイルが入っています。
- controllers
    - Webアプリの **動き** に当たるファイル群です
    - ディレクトリ構造
        - \controllers
            - コントローラ名(複数形)_controller.rb
    - 後述のroutes.rbに記載したルーティング（≒URL）にアクセスしたときに実行される処理が記載されます
    - コントローラ内に書かれているパブリックメソッドを **アクション** といい、コントローラ名とアクション名がルーティングと対応します
- views
    - htmlなどのWebアプリの **見た目** に当たるファイル群です
    - ディレクトリ構造
        - \views
            - \コントローラ名(複数形)
                - アクション名.html.erbなど
    - コントローラのアクションを呼び出した後に画面に描画する内容が入っています
    - .html.erbとは
        - htmlの中にrubyの埋め込みが可能なファイル形式
            - `<% %>` でrubyのコードを囲むことでhtml内にrubyのコードが書けます
            - `<%= %>` でrubyのコードを囲むことでhtmlでの画面出力にrubyの出力ができます
- models
    - Webアプリの **データ** に当たるファイル群です
    - ディレクトリ構造
        - \models
            - モデル名(単数形).rb
    - データベースからデータを取り出してRailsで扱うときに、`ActiveRecord` という形式で扱います。
    - テーブルごとに、`ActiveRecord`の操作・バリデーションなどについての設定をします
    - 多くの場合、モデルとコントローラは同じ名称のものがつくられます

### config
- locales
    - 翻訳を記述するファイル群です。
    - I18nという仕組みがあり、翻訳の設定に応じて表示言語を変化させることができます。
        - I18n.tメソッドでアプリ中から呼び出せます
        -  詳細な呼び出し方は以下を参照してください。
            - https://railsguides.jp/i18n.html
    - ディレクトリ構造
        - \locales
            - 言語(日本語であればja).yml
    - 初期設定では、英語のlocaleを設定するようになっていますので、以下のファイルを設定します。
        ```diff
        # config/application.rb
        # ---
        
        require_relative "boot"
        require "rails/all"
        Bundler.require(*Rails.groups)

        module SampleApp
          class Application < Rails::Application
            config.load_defaults 7.0
            config.active_storage.variant_processor = :mini_magick
        +     config.i18n.default_locale = :ja
            config.i18n.available_locales = [:en, :ja]
          end
        end
        ```
- routes.rb
    - ルーティングを記述するファイルです。
    - ここに記述したルーティングをもとに、ブラウザなどからurlを指定して、コントローラのアクションを呼び出すまでの導線を記述します。

# GET編
## 概要
GETメソッドについてのチュートリアルです。
GETメソッドは画面表示する内容を取得するとき（index, show, new, editなどのアクション）に主に使われます。

## やってみよう
https://github.com/NaCl-Ltd/intern-2025-A/issues/1

### 画面に最新ポスト一覧に遷移するボタンを作成する
app/views/layouts/_header.html.erb
```diff
        class="nav navbar-nav navbar-right">
        <li><%= link_to 'Home', root_path %></li>
        <li><%= link_to 'Help', help_path %></li>
+      <li><%= link_to t('links.latest') %></li>
        <% if logged_in? %>
          <li><%= link_to t('Users'), users_path %></li>
          <li class="dropdown">
```
config/locales/ja.yml
```diff
+ ja:
+   links:
+     latest: "最新"
```
### ルーティングを作成する
config/routes.rb
```diff
  resources :account_activations, only: [:edit]
  resources :password_resets,     only: [:new, :create, :edit, :update]
- resources :microposts,          only: [:create, :destroy]
+ resources :microposts,          only: [:create, :destroy] do
+   collection do
+     get :latest
+   end
+ end
```
app/controllers/microposts_controller.rb
```diff
class MicropostsController < ApplicationController
  before_action :logged_in_user, only: [:create, :destroy]
  before_action :correct_user,   only: :destroy

  def create
...
  end
  
+ def latest; end 
```
app/views/microposts/latest.html.erb　をつくる（中身はカラ）

#### Tips: resourcesとは
routes.rbに記述するルーティングには[さまざまな書き方](https://railsguides.jp/routing.html)が存在します。
その中で今回使用したのは、`resources`です。
これは、基本の7つのアクション（`index`, `show`, `edit`, `update`, `new`, `create`, `destroy`）を備えた記述です。

先ほど書いたコードでは、`only`で`create`と`destroy`のみを指定するようにしています。
```diff
resources :microposts,          only: [:create, :destroy] do
  collection do
    get :latest
  end
end
```

`resources`の中には独自のアクションを指定できます。それが、`collection`以下の記述です。

独自のアクションを指定する箇所には`collection`と`member`の二種類の指定ができます。
それぞれの違いは、`resources`で指定したコントローラのidを渡すか否かの違いです。
`member`はidを渡し、`collection`はidを渡しません。
urlとしてはそれぞれ以下のようになります。
- `member`
    - /microposts/:id/(アクション名)
- `collection`
    - /microposts/(アクション名)

独自のアクションは以下のような指定になります。
```
<htmlメソッド> :<アクション名>
```
htmlメソッドの箇所には `get` `post` `put` `patch` `delete`が記述でき、アクション名は任意です。

ルーティングの内容は以下のコマンドで確認できます。ふつう、すべてのルーティングが表示されて探すのが困難なため、`grep`とともに使用します。
```bash
$ rails routes | grep micropost
```
ここで表示されるルーティング名（`latest_microposts`など）は末尾に `_path` をつける（`latest_microposts_path`など）ことで、コード内から変数によって参照できます。

### フォローしているユーザのポストを取得する

app/models/micropost.rb
```diff
  default_scope -> { order(created_at: :desc) }
+   scope :following, -> (user){ where(user: user.following) }
  
  validates :user_id, presence: true
  validates :content, presence: true, length: { maximum: 140 }
```
### 48時間以内、最新10件を取得する
app/models/micropost.rb
```diff
  default_scope -> { order(created_at: :desc) }
  scope :following, -> { where(user: current_user.following) }
+   scope :latest, -> (user){ following(user).order(created_at: :desc).limit(10) }
  validates :user_id, presence: true
  validates :content, presence: true, length: { maximum: 140 }
```
app/controllers/microposts_controller.rb
```diff
- def latest; end
+ def latest
+   @microposts = Micropost.latest(current_user)
+ end
```

#### Tips: scopeとは
ActiveRecordの抽出をする際に、modelにscopeを指定したものを参照できます。
使用する際は、普通のメソッドのように使えます。

### 画面に表示する
app/views/microposts/latest.html.erb
```diff
<ol class="microposts">
  <%= render @microposts %>
</ol>
```

#### Tips: renderとは
viewに記述する際に、別のファイルに分けて記述する際など使用します。

上記のrenderは略記で、実体はこのようになっています。
```ruby
<ol class="microposts">
  <% @microposts do |rc| %>
    <%= render partial 'micropost', locals { micropost: rc } %>
  <% end %>
</ol>
```

`render partial` で指定するファイル、`'micropost'`は、app/views/microposts/_micropost.html.erb を指します。_(テンプレート名)という指定をすることで呼び出せます。

`locals`はrender先の変数を意味し、app/views/microposts/_micropost.html.erb 内の変数 `micropost`に`rc`が入っているということです。


### Issue#1をコミットしよう
1. 変更したファイルを確認する

ファイルの確認`git status`

差分の確認`git diff`

2. 問題が無ければステージングし、コミット

`git add .`

`git commit -m "Issue#1 最新のポスト10件を表示するページを追加"`

3. プッシュ

`git push origin HEAD`

4. 次の作業のブランチを切る

`git checkout -b <名前>_issue-2`


# POST編
## 概要
POSTメソッドについてのチュートリアルです。
POSTメソッドはサーバーに内容を送信するとき（create, update, destroyなどのアクション）に主に使われます。
注）厳密には、updateはPATCHやPUT、destroyはDELETEメソッドが使用されますが、名称が異なるだけで、使い方は似ています。

## やってみよう
https://github.com/NaCl-Ltd/intern-2025-A/issues/2

### 自己紹介文の入力フォームを作る
app/views/users/edit.html.erb
```diff
      <%= f.label :password_confirmation, "Confirmation" %>
      <%= f.password_field :password_confirmation, class: 'form-control' %>

+     <%= f.label :introduction, "introduction" %>
+     <%= f.text_field :introduction, class: 'form-control' %>

      <%= f.submit "Save changes", class: "btn btn-primary" %>
    <% end %>
```

### 受け取り側から参照できるようにする
画面から実際に受け取る値を確認してみましょう

app/controllers/users_controller.rb
```diff
　　def user_params
+     Rails.logger.debug "[DEBUG] --------------------------"
+     Rails.logger.debug "[DEBUG] params: #{params}"
      params.require(:user).permit(:name, :email, :password,
                                   :password_confirmation)
    end
```

受け取る値を追加
app/controllers/users_controller.rb
```diff
  def user_params     
    Rails.logger.debug "[DEBUG] --------------------------"
    Rails.logger.debug "[DEBUG] params: #{params}"
    params.require(:user).permit(:name, :email, :password,
-                                    :password_confirmation)
+                                    :password_confirmation,
+                                    :introduction)
  end
```

### DBに格納する余地を追加
以下をコマンドラインで実行。

```bash
$ rails g migration AddIntroductionToUser
```

作成されたファイルを編集。

```diff
class AddIntroductionToUser < ActiveRecord::Migration[7.0]
+   def change
+     add_column :users, :introduction, :text
+   end
end
```

注意）作成されたマイグレーションファイルに編集権限がついていない可能性があります。その場合以下を実行してください。

```bash
$ sudo chown -R <ユーザ名>:<グループ名> db/migrate
```

マイグレーションを実行
```bash
$ docker compose exec app rails db:migrate
```

#### Tips: データはどこで保存されている？
データは以下の`update`メソッドで保存されています。
`update`メソッドに渡す`user_params`に先ほど追加した、`introduction`が追加されています。

app/controllers/users_controller.rb
```ruby
  def update
    if @user.update(user_params)
      flash[:success] = "Profile updated"
      redirect_to @user
    else
      render 'edit', status: :unprocessable_entity
    end
  end
```

#### Tips: migrationとは
マイグレーション（migration）とは、データベースの構造（スキーマ）を変更・管理するためのファイルです。

具体的には、テーブルの作成・変更・削除や、カラム（列）の追加・削除・型変更など、データベースの設計をバージョン管理しながら変更できる仕組みを提供します。
マイグレーションファイルには「どのような変更を加えるのか」が記述されており、コマンドを実行することで実際にデータベースへ反映されます。

https://railsguides.jp/active_record_migrations.html

### 自己紹介文を表示する - ユーザ一覧画面
### 自己紹介文を表示する - ユーザ詳細画面

ここからは自分たちで考えてやってみてください！

### Issue#2をコミットしよう

1. 変更したファイルを確認する

ファイルの確認　`git status`

差分の確認　`git diff`

2. 問題が無ければステージングし、コミット

`git add .`

`git commit -m "Issue#2 自己紹介文を追加"`

3. プッシュ

`git push origin HEAD`

### 注意点
`docker-compose exec app rails g migration AddIntroductionToUser` <br>
で作成された <日時>_AddIntroductionToUserは作成したタイミングでそれぞれ別ファイルとして認識されます。<br>
そのため、自分のbranchでdb:migrateを行っていた場合、mainに取り込まれたmigrationを実行するとPostgreSQLのエラーが発生します。<br>
なので、mainに移る前に、dbをrollbackしましょう。<br>
今いるブランチがissue#2を行っているブランチか確認 `git branch`<br>
マイグレーション実行状況を確認 `docker-compose exec app rails db:migrate:status`<br>
マイグレーションをrollback `docker-compose exec app rails db:rollback STEP=1` <br>


### 最新のmainを取り込もう
GithubでPullRequestを作成し、mainにマージしたら、各自のローカル環境に取り込みましょう。<br>
リモートが自分の班になっているかを確認 `git remote -v` <br>
mainに移動 `git checkout main` <br>
リモート上のmainを取り込み `git pull origin main` <br>

### 新しい作業を始めるときは 新しいbranchを切ろう
Issue#3を始めるとき、<br>
`git checkout -b issue-3`