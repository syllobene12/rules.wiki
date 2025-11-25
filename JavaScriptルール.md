# JavaScript コーディング規約

## 📌 基本
- インデント：スペース2  
- **セミコロン必須**  
- var 禁止、const 優先、必要な場合のみ let  
- Strict モードは自動有効（ESM前提）

---

## 🎯 命名
- 変数・関数：lowerCamelCase  
- クラス：UpperCamelCase  
- 定数：UPPER_SNAKE_CASE  

---

## 📁 構造
- 変数宣言 → 関数宣言 → 実行処理  
という順で配置  
- 関数は必要以上にネストさせない

---

## 🧩 コメント
- JSDoc 推奨  
例：
```
/**
 * 商品価格を計算する
 * @param {number} price
 * @param {number} tax
 * @return {number}
 */
```

---

## 📦 モジュール化
- ESM（import/export）を使用  
- 関数数 > 3 の処理はファイルを分割

---

## ⚠️ 非同期処理
- async/await を優先  
- then チェーン長くなる場合は分割

---

## 🔧 Lint
- ESLint（推奨設定：eslint:recommended）  
- Prettier を併用可能（セミコロン必須設定）