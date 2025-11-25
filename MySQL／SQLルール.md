# MySQL / SQL コーディング規約

## 📌 命名
- テーブル：snake_case（複数形）  
例：`users`, `order_items`
- カラム：snake_case  
- PK：`id`  
- FK：`xxx_id`

---

## 🧩 SQLスタイル
- キーワード：大文字  
- テーブル・カラム：小文字  
- エイリアス：`AS` を使用

---

## 📐 インデント
- スペース2  
- 主要句ごとに改行  
```
SELECT
  id,
  name
FROM
  users
WHERE
  status = 1;
```

---

## 🔒 トランザクション
- BEGIN → COMMIT の明示  
- 重要処理は ROLLBACK を想定した設計

---

## 📝 コメント
- 複雑な JOIN やサブクエリはコメント必須

---

## 🧰 スキーマ管理
- マイグレーションスクリプトを作成  
- 手動更新は禁止