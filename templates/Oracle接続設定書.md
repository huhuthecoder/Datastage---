# Oracle接続設定書

## 基本情報
| 項目 | 内容 |
|------|------|
| 記入者 | |
| 記入日 | |

---

## 接続情報

| 項目 | 値 |
|------|-----|
| ホスト名 | |
| ポート | 1521 |
| サービス名 | |
| ユーザー名 | |
| スキーマ | |
| 接続方式 | [ ] ODBC / [ ] JDBC / [ ] Native |

---

## Oracle Client情報

| 項目 | 値 |
|------|-----|
| Oracle Instant Client バージョン | |
| インストールパス | |
| tnsnames.ora パス | |

---

## tnsnames.ora 設定内容

```
# TNS設定を記載
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = )(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = )
    )
  )
```

---

## DataStage接続設定

### ODBC DSN設定（ODBC使用時）
| 項目 | 値 |
|------|-----|
| DSN名 | |
| ドライバー | |

### Connector Stage設定
| プロパティ | 値 |
|-----------|-----|
| Connection String | |
| User Name | |
| Password | (設定済み) |

---

## 接続テスト

### テスト1: tnsping
**コマンド**: `tnsping [サービス名]`

**結果**:
- [ ] 成功
- [ ] 失敗

**出力**:
```

```

### テスト2: sqlplus接続
**コマンド**: `sqlplus [user]/[password]@[service]`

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
