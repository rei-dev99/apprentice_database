# テーブルを結合できる
## 1. 内部結合
部署マネージャーテーブルに、従業員テーブルのデータを内部結合させた全データを取得してください。

- - -

```
SELECT * FROM dept_manager INNER JOIN employees ON dept_manager.emp_no = employees.emp_no;
```

## 2. 列の選択
部署ごとに、部署番号、歴代のマネージャーの従業員番号、マネージャーのファーストネーム、マネージャーのラストネームを取得してください。

- - -

```
SELECT d.dept_no,
    d.emp_no,
    e.first_name,
    e.last_name
FROM dept_manager d
INNER JOIN employees e
ON d.emp_no = e.emp_no;
```

## 3. 複数の内部結合
部署ごとに、部署番号、部署名、歴代のマネージャーの従業員番号、マネージャーのファーストネーム、マネージャーのラストネームを取得してください。

- - -

```
SELECT dm.dept_no,
       d.dept_name,
       dm.emp_no,
       e.first_name,
       e.last_name
FROM dept_manager dm
INNER JOIN employees e
ON dm.emp_no = e.emp_no
INNER JOIN departments d
ON d.dept_no = dm.dept_no;
```

## 4. 絞り込み
部署ごとに、部署番号、部署名、現在のマネージャーの従業員番号、マネージャーのファーストネーム、マネージャーのラストネームを取得してください。

- - -

```
SELECT dm.dept_no,
       d.dept_name,
       dm.emp_no,
       e.first_name,
       e.last_name
FROM dept_manager dm
INNER JOIN employees e
ON dm.emp_no = e.emp_no
INNER JOIN departments d
ON d.dept_no = dm.dept_no
WHERE dm.to_date = '9999-01-01';
```

## 5. 給与
従業員番号10001から10010の従業員ごとに、ファーストネーム、ラストネーム、いつからいつまで給与がいくらだったかを取得してください。

- - -

```
SELECT e.first_name, e.last_name, s.salary, s.from_date, s.to_date
FROM employees e
INNER JOIN salaries s
ON s.emp_no = e.emp_no
WHERE e.emp_no BETWEEN 10001 AND 10010;
```

## 6. 内部結合と外部結合の違い
INNER JOIN と OUTER JOIN の違いについて、SQL 初心者にわかるように説明してください。またどのように使い分けるのかも合わせて説明してください。


**「両方のテーブルに共通して存在するデータのみを抽出するか、片方のデータを無理やり残すか」**の違い。

- 内部結合（INNER JOIN）： 結合条件（IDなど）が両方のテーブルで一致するものだけを表示。どちらか一方にしかないデータは、結果から消滅。
- 外部結合（LEFT/RIGHT OUTER JOIN）： 片方のテーブルをベース（主役）とし、条件に合うデータが相手側に存在しなくても、ベース側のデータはすべて残す。相手側にデータがない項目は NULL（空っぽ）と表示。

