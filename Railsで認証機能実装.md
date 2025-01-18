# 想定
ここでは、Userのログイン機能を作っていきます。

# Gemfile追記
deviseのGemを追記します。
```Gemfile
gem 'devise'
```
その後に```bundle install```をします。

# Deviseのインストール
```
rails generate devise User
```
Deviseの設定ファイルを生成します。

# モデルの作成とマイグレーションの実行
```
$ rails g devise User
```
モデルファイルとマイグレーションが作成されているのを確認します。
```app/models/user.rb
class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  devise :database_authenticatable, :registerable,
        :recoverable, :rememberable, :validatable
end
```
```db/migrate/日時_devise_create_users
# frozen_string_literal: true

class AddDeviseToUsers < ActiveRecord::Migration[7.0]
  def self.up
    change_table :users do |t|
      ## Database authenticatable
      t.string :email,              null: false, default: ""
      t.string :encrypted_password, null: false, default: ""

      ## Recoverable
      t.string   :reset_password_token
      t.datetime :reset_password_sent_at

      ## Rememberable
      t.datetime :remember_created_at

      ## Trackable
      # t.integer  :sign_in_count, default: 0, null: false
      # t.datetime :current_sign_in_at
      # t.datetime :last_sign_in_at
      # t.string   :current_sign_in_ip
      # t.string   :last_sign_in_ip

      ## Confirmable
      # t.string   :confirmation_token
      # t.datetime :confirmed_at
      # t.datetime :confirmation_sent_at
      # t.string   :unconfirmed_email # Only if using reconfirmable

      ## Lockable
      # t.integer  :failed_attempts, default: 0, null: false # Only if lock strategy is :failed_attempts
      # t.string   :unlock_token # Only if unlock strategy is :email or :both
      # t.datetime :locked_at


      # Uncomment below if timestamps were not included in your original model.
      # t.timestamps null: false
    end

    add_index :users, :email,                unique: true
    add_index :users, :reset_password_token, unique: true
    # add_index :users, :confirmation_token,   unique: true
    # add_index :users, :unlock_token,         unique: true
  end

  def self.down
    # By default, we don't want to make any assumption about how to roll back a migration when your
    # model already existed. Please edit below which fields you would like to remove in this migration.
    raise ActiveRecord::IrreversibleMigration
  end
end
```

```config/locales/devise.en.yml
#今回は省略
```

ルーティングが自動的に追加されます。
```config/routes.rb
Rails.application.routes.draw do
  resources :users
  root 'users#index'

  devise_for :users #追加
end
```





# 

```config/environments/development.rb
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```
設定後、マイグレーションを実行
```
rails db:migrate
```

# 参考記事

https://qiita.com/Hashimoto-Noriaki/items/4dbad98f2dcc009fa609

https://qiita.com/Hashimoto-Noriaki/items/585bb58b80cf696e6697

https://zenn.dev/code_journey_ys/articles/7ca7e8f1933dc3#devise%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B

- 公式ドキュメント

https://github.com/heartcombo/devise#getting-started

