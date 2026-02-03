# DataStage接続設定ガイド

## 概要
このドキュメントは、IBM DataStageからOracle DatabaseおよびSnowflakeへの接続設定手順をまとめたものです。

---

## 1. Oracle接続設定

### 1.1 前提条件
- [ ] Oracle Instant Client インストール済み
- [ ] tnsnames.ora 設定済み
- [ ] 環境変数 ORACLE_HOME, TNS_ADMIN 設定済み
- [ ] DataStageサーバーからOracleへのネットワーク疎通確認済み

### 1.2 必要なソフトウェア
| ソフトウェア | バージョン | ダウンロードURL |
|-------------|----------|----------------|
| Oracle Instant Client | | https://www.oracle.com/database/technologies/instant-client.html |
| ODBC Driver | | |

### 1.3 設定手順

#### Step 1: Oracle Instant Clientのインストール
```bash
# インストール手順を記載
```

#### Step 2: 環境変数の設定
```bash
# Windows
set ORACLE_HOME=C:\oracle\instantclient
set TNS_ADMIN=C:\oracle\instantclient\network\admin
set PATH=%ORACLE_HOME%;%PATH%

# Linux
export ORACLE_HOME=/opt/oracle/instantclient
export TNS_ADMIN=$ORACLE_HOME/network/admin
export LD_LIBRARY_PATH=$ORACLE_HOME:$LD_LIBRARY_PATH
```

#### Step 3: tnsnames.oraの設定
```
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = hostname)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = servicename)
    )
  )
```

#### Step 4: 接続テスト
```bash
tnsping ORCL
sqlplus user/password@ORCL
```

#### Step 5: DataStage Connector設定
1. Designer でジョブを開く
2. Oracle Enterprise Stage をキャンバスに配置
3. プロパティを開き、接続情報を入力
   - Server: `hostname:port/servicename`
   - Username: `username`
   - Password: `password`

### 1.4 接続テスト方法
1. Stage のプロパティで「Test Connection」をクリック
2. 「Connection successful」と表示されれば成功

---

## 2. Snowflake接続設定

### 2.1 前提条件
- [ ] Snowflake ODBC Driver インストール済み
- [ ] Snowflakeアカウント情報取得済み
- [ ] ウェアハウス、データベース、スキーマ作成済み

### 2.2 必要なソフトウェア
| ソフトウェア | バージョン | ダウンロードURL |
|-------------|----------|----------------|
| Snowflake ODBC Driver | | https://docs.snowflake.com/en/user-guide/odbc.html |

### 2.3 設定手順

#### Step 1: Snowflake ODBC Driverのインストール
```
# インストール手順を記載
```

#### Step 2: ODBC DSNの設定

##### Windows
1. ODBCデータソースアドミニストレーター（64bit）を開く
2. 「システムDSN」タブで「追加」をクリック
3. 「SnowflakeDSIIDriver」を選択
4. 以下の情報を入力:
   - Data Source Name: `Snowflake_DSN`
   - Server: `account.snowflakecomputing.com`
   - Database: `database_name`
   - Schema: `schema_name`
   - Warehouse: `warehouse_name`
   - Role: `role_name`

##### Linux (odbc.ini)
```ini
[Snowflake_DSN]
Driver=SnowflakeDSIIDriver
Server=account.snowflakecomputing.com
Database=database_name
Schema=schema_name
Warehouse=warehouse_name
Role=role_name
```

#### Step 3: 接続テスト
```bash
# SnowSQLでテスト
snowsql -a account -u username -d database -s schema -w warehouse
```

#### Step 4: DataStage Connector設定
1. Designer でジョブを開く
2. ODBC Connector Stage をキャンバスに配置
3. プロパティを開き、接続情報を入力
   - DSN: `Snowflake_DSN`
   - Username: `username`
   - Password: `password`

### 2.4 接続テスト方法
1. Stage のプロパティで「Test Connection」をクリック
2. 「Connection successful」と表示されれば成功

---

## 3. トラブルシューティング

### 3.1 Oracle接続エラー

| エラーコード | エラー内容 | 原因 | 対処法 |
|-------------|----------|------|--------|
| ORA-12154 | TNS:could not resolve the connect identifier | TNS設定エラー | tnsnames.ora の設定確認、TNS_ADMIN 環境変数確認 |
| ORA-12541 | TNS:no listener | リスナー停止 | Oracle側でリスナー起動確認 |
| ORA-01017 | invalid username/password | 認証エラー | ユーザー名/パスワード確認 |
| ORA-28000 | account is locked | アカウントロック | DBAにロック解除依頼 |
| ORA-12170 | TNS:Connect timeout occurred | ネットワーク問題 | ファイアウォール、ネットワーク疎通確認 |

### 3.2 Snowflake接続エラー

| エラーコード | エラー内容 | 原因 | 対処法 |
|-------------|----------|------|--------|
| 390100 | Incorrect username or password | 認証エラー | ユーザー名/パスワード確認 |
| 390201 | Account is not active | アカウント停止 | Snowflake管理者に確認 |
| 250001 | Warehouse not found | ウェアハウス名誤り | ウェアハウス名確認 |
| 002003 | SQL compilation error: Database does not exist | DB名誤り | データベース名確認 |

### 3.3 DataStage共通エラー

| エラー | 原因 | 対処法 |
|-------|------|--------|
| Connection refused | ネットワーク問題 | ポート開放、ファイアウォール確認 |
| Driver not found | ドライバー未インストール | ドライバーインストール確認 |
| Timeout | タイムアウト | タイムアウト値調整、ネットワーク確認 |

---

## 4. ベストプラクティス

### 4.1 セキュリティ
- パスワードは環境変数またはParameter Setで管理
- 本番環境では暗号化接続を使用
- 最小権限の原則に従う

### 4.2 パフォーマンス
- 適切なバッチサイズを設定
- パラレル処理を活用
- インデックスを考慮したクエリ設計

### 4.3 運用
- 接続情報は一元管理
- 接続テストの自動化
- エラーログの監視設定

---

## 5. 参考リンク

- [IBM DataStage Documentation](https://www.ibm.com/docs/en/iis)
- [Oracle Database Net Services Documentation](https://docs.oracle.com/en/database/)
- [Snowflake ODBC Driver Documentation](https://docs.snowflake.com/en/user-guide/odbc.html)

---

*最終更新日: *
