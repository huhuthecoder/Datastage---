# Snowflake接続設定書

## 基本情報
| 項目 | 内容 |
|------|------|
| 記入者 | |
| 記入日 | |

---

## 接続情報

| 項目 | 値 |
|------|-----|
| アカウント | .snowflakecomputing.com |
| リージョン | |
| ウェアハウス | |
| データベース | |
| スキーマ | |
| ロール | |
| ユーザー名 | |
| 認証方式 | [ ] ユーザー/パスワード / [ ] キーペア / [ ] SSO |

---

## Snowflake ODBC Driver情報

| 項目 | 値 |
|------|-----|
| ドライバーバージョン | |
| インストールパス | |
| DSN名 | |

---

## ODBC接続文字列

```
Driver=SnowflakeDSIIDriver;
Server=.snowflakecomputing.com;
Database=;
Schema=;
Warehouse=;
Role=;
UID=;
PWD=;
```

---

## DataStage Connector設定

| プロパティ | 値 |
|-----------|-----|
| Connector Type | ODBC |
| DSN | |
| User Name | |
| Password | (設定済み) |
| Additional Properties | |

---

## 接続テスト

### テスト1: SnowSQL接続
**コマンド**:
```
snowsql -a [account] -u [user] -d [database] -s [schema] -w [warehouse]
```

**結果**:
- [ ] 成功
- [ ] 失敗

**出力**:
```

```

### テスト2: ODBC接続テスト
**テスト日時**:

**結果**:
- [ ] 成功
- [ ] 失敗

### テスト3: DataStage接続
**テスト日時**:

**結果**:
- [ ] 成功
- [ ] 失敗

**エラーメッセージ（あれば）**:
```

```

---

## ウェアハウス設定

| 項目 | 設定値 |
|------|-------|
| サイズ | [ ] X-Small / [ ] Small / [ ] Medium / [ ] Large |
| 自動停止 | 分 |
| 自動再開 | [ ] 有効 / [ ] 無効 |

---

## トラブルシューティング

### 発生したエラーと対処

| エラーコード | エラー内容 | 原因 | 対処方法 |
|-------------|----------|------|---------|
| | | | |
| | | | |

---

## 備考

```

```
