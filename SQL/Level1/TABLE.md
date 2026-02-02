# テーブルを作成・修正・削除できる
作成済みのデータベースを指定して MySQL に接続してください。MySQL に接続後、使用するデータベースを指定しても大丈夫です。

- - -

データベース作成
```
CAREATE DATABASE APPRENTICE;
```

データベース一覧表示
```
show databases;
```

データベース選択
```
USE APPRENTICE;
```

データベース削除
```
DROP DATABASE APPRENTICE;
```

## 1. テーブルの作成
任意のテーブルを作成してください。テーブルのカラムは自由に作成してください。

- - -

studentsテーブルを作り、カラムは、番号：整数型, 名前：255までの文字列型, 年齢：整数型, 趣味：255までの文字列型
```
CREATE TABLE students (id INT, name VARCHAR(255), age INT, hobby VARCHAR(255));
```

## 2. テーブルの表示
テーブルが作成できたことを確認するために、テーブルの一覧を表示してください。

- - -

```
SHOW TABLES;
```

## 3. カラムの追加
作成したテーブルに、任意のカラムを一列追加してください。

- - -

```
ALTER TABLE students ADD produce VARCHAR(255);
```

## 4. カラムの表示
カラムが追加できたことを確認するために、テーブルのカラムの一覧を表示してください。

- - -

```
SHOW COLUMNS FROM students;
```

## 5. カラムの削除
追加したカラムを削除してください。削除後、削除できていることを確認してください。

- - -

```
ALTER TABLE students DROP COLUMN age;
SHOW COLUMNS FROM students;
```

## 6. テーブルの削除
作成したテーブルを削除してください。削除後、削除できていることを確認してください。

- - -

```
DROM TABLE students;
show tables;
```

## 7. テーブルの再作成
再度テーブルを作成しましょう。

今後、作成したテーブルを指定して作業します。

```
CREATE TABLE practice (id INT, free VARCHAR(255));
```
