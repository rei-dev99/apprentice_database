# ER 図を書くことができる

## 1. ER 図
EC サイトの第三正規形の設計を、ER 図にしましょう。各テーブルがどのようなデータを持っており、テーブル間がどのような関連をしているかをER図で表現してください。なお、テーブル名とカラム名は日本語で大丈夫です。

ER 図の作成は手書きでもツールを使用してくださっても構いません。ツールを使う場合、PlantUML が編集しやすくオススメです。

- - -

1ユーザーはまとめて1つ注文できる
1商品は1カテゴリーを持つ

[ユーザー]:users
- ユーザーID（PK）
- 名前
- メールアドレス
- パスワード

[カテゴリー]:categories
- カテゴリーID（PK）
- カテゴリー名

[商品]:products
- 商品ID（PK）
- 商品名
- 価格
- カテゴリーID（FK）

[注文]:orders
- 注文ID（PK）
- ユーザーID（FK）
- 注文日

[注文商品]order_products
- 注文商品ID（PK）
- 注文ID (FK)
- 商品ID（FK）
- 注文数量

- - -

```erDiagram

  users ||--o{ orders : "ユーザーは複数注文する"
  categories ||--o{ products : "カテゴリーは複数商品を持つ"
  orders ||--o{ order_products : "注文は複数の商品明細を持つ"
  products ||--o{ order_products : "商品は複数の注文明細に含まれる"

  users {
    bigint id PK
    string name
    string email
    string crypted_password
    string salt
    timestamp created_at
    timestamp updated_at
  }

  categories {
    bigint id PK
    string category_name
  }

  products {
    bigint id PK
    bigint category_id FK
    string product_name
    number price
  }

  orders {
    bigint id PK
    bigint user_id FK
    timestamp order_date
  }

  order_products {
    bigint id PK
    bigint order_id FK
    bigint product_id FK
    number order_count
    number price
  }
```
