# 開発運用・Lint／レビュー方針

## 🔍 PR（プルリク）ルール
- **最低 2 名の承認がないとマージ不可**
- 作業者以外が必ずレビュアーになる
- チェック項目：
  - コーディング規約に準拠しているか  
  - 意図が理解しやすいか  
  - 仕様変更があれば記録されているか  
  - セキュリティ観点（XSS, SQL Injection 等）

---

## 🔧 Lint / Formatter

### JavaScript
- ESLint（eslint:recommended）
- Prettier（セミコロン必須設定）

### PHP
- PHP-CS-Fixer or PHPCS  
- PSR-12準拠 + インデント2スペース設定

### CSS
- Stylelint（任意）

### SQL
- 現状 手動レビュー

---

## 📅 運用ポリシー
- 半年に 1 度「規約レビュー会」を実施  
- 新技術導入時は Wiki 更新必須  
- ライブラリ追加時は README と Wiki へ記録