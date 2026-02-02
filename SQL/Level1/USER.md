# ユーザーを作成・権限付与・削除できる
Root権限を持つユーザーで MySQL へ接続してください。

- - -

```
mysql -uroot
```

## 1. ユーザーの作成
MySQL のユーザーを作成してください。名前とパスワードは任意、ホストは localhost を指定してください。

- - -

```
CREATE USER test_user@localhost IDENTIFIED BY 'password';
```

## 2. ユーザーの表示
ユーザーを作成できたことを確認するために、ユーザーの一覧を表示してください。

- - -

```
SELECT user, host FROM mysql.user;
```

## 3. ユーザーへの権限付与
作成したユーザーに、MySQL 内のすべてのデータベースとテーブルへの root のフルアクセス権を付与してください。

なお、ユーザーへの権限付与を学習するために本問題を用意していますが、現場ですべてのデータベースへの root のフルアクセス権限を付与することはほぼありません。データベースのセキュリティを危険にさらす可能性があるためです。

- - -

```
GRANT ALL PRIVILEGES ON *.* TO test_user@localhost WITH GRANT OPTION;
```

## 4. 権限のリロード
ユーザーに権限を付与したら、すべての権限をリロードしてください。これにより設定が有効になります。

- - -

```
FLUSH PRIVILEGES;
```


## 5. ユーザーの削除
作成したユーザーを削除してください。削除後、削除できていることを確認してください。

- - -

rootユーザーでログインして下記コマンドを実行

```
DROP USER user_name@host_name;
```

## 6. ユーザーの再作成
再度ユーザーを作成、権限付与、権限のリロードを行ってください。

今後は root ユーザーは基本的に使用せず、今回作成したユーザーを使用してください。

- - -

```
CREATE USER apprentice@localhost IDENTIFIED BY 'password';
SELECT user, host FROM mysql.user;
GRANT ALL PRIVILEGES ON *.* TO apprentice@localhost WITH GRANT OPTION;
FLUSH PRIVILEGES;
mysql -u apprentice -p
password
```
