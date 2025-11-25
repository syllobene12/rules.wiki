# PHP コーディング規約

## 📌 ベース
- PSR-12 を基準  
- ただしインデントは **スペース2**（プロジェクト方針）
- 短縮タグ `<?` 禁止、必ず `<?php`

---

## 🎯 命名
- クラス：UpperCamelCase  
- メソッド／関数：lowerCamelCase  
- 定数：UPPER_SNAKE_CASE  
- 変数：lowerCamelCase  

---

## 🧩 ファイル構造
- 1 ファイルは 1 クラスを基本  
- 副作用（echo 等）と定義を混在させない  
- 名前空間：PSR-4 準拠

---

## 📝 PHPDoc
- 全関数・クラスに必須  
（引数・戻り値・例外を明記）

---

## 🧱 コーディングルール
- 中括弧 `{` は改行して配置  
- 行長：120文字以内  
- 配列は短縮構文 `[]` を使用  
- SQL は PDO prepared statement を必須とする

---

## 🐛 エラー処理
- 例外を使用  
- try/catch はログ出力必須  
- fatal error を起こさない設計（nullチェックなど）

---

## 🔧 自動整形
- PHP-CS-Fixer または php-cs-fixer を使用（設定共有）