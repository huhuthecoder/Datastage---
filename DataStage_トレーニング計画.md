# IBM DataStage ETL エンジニア 新人極速オンボーディングガイド

## 核心原則

* **Read First, Ask Later**: 問題に遭遇したら、まず公式ドキュメントまたはAIを参照し、15分以上解決できない場合のみ質問する。
* **Output Oriented**: コード/ドキュメントを提出して初めて作業完了とみなす。
* **実践重視**: 読むだけでは不十分、必ず手を動かして検証する。

---

## 提出規範

* **リポジトリ構造**:
```
datastage_training/
├── candidates/{your_name}/
│   ├── day1/
│   ├── day2/
│   ├── day3/
│   ├── day4/
│   └── day5/
├── input_files/
│   ├── csv/
│   ├── xml/
│   └── txt/
└── docs/
```

* **命名規則**: `{日付}_{タスク名}_{バージョン}`
* **提出物**: 各日の成果物は該当フォルダに格納

---

## 技術スタック

| カテゴリ | 技術/ツール |
|---------|------------|
| ETLツール | IBM DataStage |
| データベース | Oracle Database, Snowflake |
| 入力形式 | CSV, XML, TXT |
| 接続方式 | ODBC/JDBC Connector |

---

# 📅 Day 1: DataStage基礎概念と環境構築

## 🎯 目標
DataStageの基本概念を理解し、開発環境を構築して最初のジョブを実行する。

## 📚 学習内容

### 1. ETL基礎概念
- **ETLとは**: Extract（抽出）→ Transform（変換）→ Load（ロード）
- **DataStageアーキテクチャ**:
  - Information Server
  - DataStage Designer (クライアント)
  - DataStage Director (監視)
  - DataStage Administrator (管理)

### 2. 基本用語
| 用語 | 説明 |
|------|------|
| Project | ジョブやコンポーネントを格納するコンテナ |
| Job | データ処理の単位（Parallel Job, Server Job） |
| Stage | データ処理の各ステップ（Source, Transform, Target） |
| Link | Stage間のデータフローを接続 |

### 3. 環境構築チェックリスト
- [ ] DataStage Designer インストール確認
- [ ] サーバー接続設定
- [ ] プロジェクト作成
- [ ] テスト用フォルダ作成

## 📝 今日の作業

### 作業1: 環境構築確認書の作成
以下の項目を確認し、ドキュメントにまとめる：
```markdown
# 環境構築確認書

## サーバー情報
- ホスト名: _______________
- ポート: _______________
- プロジェクト名: _______________

## クライアント情報
- DataStage Designer バージョン: _______________
- インストールパス: _______________

## 接続テスト結果
- サーバー接続: [ ] 成功 / [ ] 失敗
- プロジェクトアクセス: [ ] 成功 / [ ] 失敗
```

### 作業2: Hello World ジョブ作成
**要件**: CSVファイルを読み込み、そのまま別のCSVに出力する単純なジョブ

#### 入力ファイル例 (`input_files/csv/day1_employee.csv`)
```csv
employee_id,first_name,last_name,department,salary
001,田中,太郎,営業部,450000
002,鈴木,花子,人事部,380000
003,佐藤,次郎,開発部,520000
004,高橋,美咲,経理部,410000
005,伊藤,健一,営業部,480000
```

#### ジョブ構成
```
[Sequential File Stage] → [Copy Stage] → [Sequential File Stage]
    (Source)              (Pass-through)      (Target)
```

#### 期待される出力 (`day1/output/day1_employee_output.csv`)
入力と同一内容のCSVファイル

### 作業3: ジョブ設計図の作成
作成したジョブの構成を図にまとめる（PowerPoint、draw.io、または手書きスキャン可）

## ✅ Day 1 検証基準

| # | チェック項目 | 合否 |
|---|-------------|------|
| 1 | DataStage Designerでサーバーに接続できる | [ ] |
| 2 | 新規プロジェクトを作成できる | [ ] |
| 3 | Hello Worldジョブが正常に実行完了 | [ ] |
| 4 | 出力CSVファイルが正しく生成される | [ ] |
| 5 | 環境構築確認書を提出 | [ ] |
| 6 | ジョブ設計図を提出 | [ ] |

---

# 📅 Day 2: ファイル連携とデータ変換

## 🎯 目標
複数形式のファイル（CSV, XML, TXT）を扱い、基本的なデータ変換処理を実装する。

## 📚 学習内容

### 1. ファイルStage種類
| Stage | 用途 |
|-------|------|
| Sequential File | CSV, TXTファイルの読み書き |
| XML Stage | XMLファイルの解析・生成 |
| Complex Flat File | 複雑な固定長/可変長ファイル |

### 2. Transform Stage基礎
- Transformer Stage の役割
- カラムマッピング
- 派生列（Derivation）の作成
- データ型変換

### 3. データ型マッピング
| ソース型 | DataStage型 | 説明 |
|---------|------------|------|
| 文字列 | VarChar | 可変長文字列 |
| 整数 | Integer | 4バイト整数 |
| 小数 | Decimal | 固定小数点 |
| 日付 | Date | 日付型 |
| タイムスタンプ | Timestamp | 日時型 |

## 📝 今日の作業

### 作業1: CSV変換ジョブ

#### 入力ファイル (`input_files/csv/day2_sales.csv`)
```csv
order_id,customer_name,product_code,quantity,unit_price,order_date
ORD001,山田商事,PROD-A001,10,1500,2024-01-15
ORD002,田中工業,PROD-B002,5,3200,2024-01-16
ORD003,鈴木電機,PROD-A001,20,1500,2024-01-17
ORD004,佐藤物産,PROD-C003,8,2800,2024-01-18
ORD005,高橋建設,PROD-B002,15,3200,2024-01-19
```

#### 変換要件
1. `total_amount` 列を追加（quantity × unit_price）
2. `order_date` を `YYYY年MM月DD日` 形式に変換
3. `customer_name` を大文字に変換

#### 期待される出力 (`day2/output/day2_sales_transformed.csv`)
```csv
order_id,customer_name,product_code,quantity,unit_price,order_date,total_amount
ORD001,ヤマダショウジ,PROD-A001,10,1500,2024年01月15日,15000
ORD002,タナカコウギョウ,PROD-B002,5,3200,2024年01月16日,16000
ORD003,スズキデンキ,PROD-A001,20,1500,2024年01月17日,30000
ORD004,サトウブッサン,PROD-C003,8,2800,2024年01月18日,22400
ORD005,タカハシケンセツ,PROD-B002,15,3200,2024年01月19日,48000
```

### 作業2: XMLファイル処理ジョブ

#### 入力ファイル (`input_files/xml/day2_products.xml`)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<products>
  <product>
    <code>PROD-A001</code>
    <name>製品A</name>
    <category>電子機器</category>
    <price>1500</price>
    <stock>100</stock>
  </product>
  <product>
    <code>PROD-B002</code>
    <name>製品B</name>
    <category>機械部品</category>
    <price>3200</price>
    <stock>50</stock>
  </product>
  <product>
    <code>PROD-C003</code>
    <name>製品C</name>
    <category>消耗品</category>
    <price>2800</price>
    <stock>200</stock>
  </product>
</products>
```

#### 変換要件
XMLからCSVに変換し、`inventory_value`（price × stock）列を追加

#### 期待される出力 (`day2/output/day2_products_from_xml.csv`)
```csv
code,name,category,price,stock,inventory_value
PROD-A001,製品A,電子機器,1500,100,150000
PROD-B002,製品B,機械部品,3200,50,160000
PROD-C003,製品C,消耗品,2800,200,560000
```

### 作業3: 固定長TXTファイル処理

#### 入力ファイル (`input_files/txt/day2_customers.txt`)
```
001山田太郎    東京都      03-1234-5678
002鈴木花子    大阪府      06-9876-5432
003佐藤次郎    愛知県      052-111-2222
004高橋美咲    福岡県      092-333-4444
005伊藤健一    北海道      011-555-6666
```

#### レイアウト定義
| フィールド | 開始位置 | 長さ | 型 |
|-----------|---------|------|-----|
| customer_id | 1 | 3 | 文字列 |
| customer_name | 4 | 10 | 文字列 |
| prefecture | 14 | 8 | 文字列 |
| phone | 22 | 13 | 文字列 |

#### 期待される出力 (`day2/output/day2_customers_parsed.csv`)
```csv
customer_id,customer_name,prefecture,phone
001,山田太郎,東京都,03-1234-5678
002,鈴木花子,大阪府,06-9876-5432
003,佐藤次郎,愛知県,052-111-2222
004,高橋美咲,福岡県,092-333-4444
005,伊藤健一,北海道,011-555-6666
```

## ✅ Day 2 検証基準

| # | チェック項目 | 合否 |
|---|-------------|------|
| 1 | CSV変換ジョブが正常実行 | [ ] |
| 2 | total_amount計算が正確 | [ ] |
| 3 | 日付形式変換が正確 | [ ] |
| 4 | XMLからCSV変換が成功 | [ ] |
| 5 | 固定長ファイルのパースが正確 | [ ] |
| 6 | 全ジョブの設計書を提出 | [ ] |

---

# 📅 Day 3: Oracle接続とデータ連携

## 🎯 目標
DataStageからOracleデータベースへの接続を設定し、データの読み書きを行う。

## 📚 学習内容

### 1. Oracle Connector設定
- ODBC/JDBC接続の違い
- Oracle Instant Client設定
- tnsnames.ora設定
- 接続プロパティ

### 2. DB Stage種類
| Stage | 用途 |
|-------|------|
| Oracle Enterprise Stage | Oracleネイティブ接続 |
| ODBC Connector Stage | ODBC経由接続 |
| DB2/Oracle Stage | 汎用DB接続 |

### 3. 接続設定パラメータ
```
Server: {hostname}:{port}/{service_name}
Username: {username}
Password: {password}
Schema: {schema_name}
```

## 📝 今日の作業

### 作業1: Oracle接続設定

#### 接続設定書テンプレート
```markdown
# Oracle接続設定書

## 接続情報
| 項目 | 値 |
|------|-----|
| ホスト名 | ______________ |
| ポート | 1521 |
| サービス名 | ______________ |
| ユーザー名 | ______________ |
| スキーマ | ______________ |

## 接続テスト
- 接続日時: ____________
- 結果: [ ] 成功 / [ ] 失敗
- エラーメッセージ（あれば）: ____________
```

### 作業2: CSVからOracleへのロードジョブ

#### 入力ファイル (`input_files/csv/day3_employees_load.csv`)
```csv
emp_id,emp_name,department,hire_date,salary,manager_id
E001,山田太郎,営業部,2020-04-01,450000,M001
E002,鈴木花子,人事部,2019-07-15,380000,M002
E003,佐藤次郎,開発部,2021-01-10,520000,M003
E004,高橋美咲,経理部,2018-09-20,410000,M002
E005,伊藤健一,営業部,2022-03-01,350000,M001
E006,渡辺優子,開発部,2020-11-15,480000,M003
E007,中村大輔,総務部,2017-06-01,390000,M002
E008,小林恵子,営業部,2023-01-16,320000,M001
```

#### Oracle テーブル定義 (DDL)
```sql
CREATE TABLE EMPLOYEES (
    EMP_ID VARCHAR2(10) PRIMARY KEY,
    EMP_NAME VARCHAR2(50) NOT NULL,
    DEPARTMENT VARCHAR2(30),
    HIRE_DATE DATE,
    SALARY NUMBER(10),
    MANAGER_ID VARCHAR2(10),
    CREATED_AT TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UPDATED_AT TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### ジョブ構成
```
[Sequential File] → [Transformer] → [Oracle Enterprise]
    (CSV読込)        (型変換)        (INSERT)
```

#### 変換ルール
| CSVカラム | Oracleカラム | 変換処理 |
|----------|-------------|---------|
| emp_id | EMP_ID | そのまま |
| emp_name | EMP_NAME | Trim処理 |
| department | DEPARTMENT | そのまま |
| hire_date | HIRE_DATE | 日付型変換 |
| salary | SALARY | 数値型変換 |
| manager_id | MANAGER_ID | そのまま |

### 作業3: OracleからCSVへのエクスポートジョブ

#### SQLクエリ
```sql
SELECT
    EMP_ID,
    EMP_NAME,
    DEPARTMENT,
    TO_CHAR(HIRE_DATE, 'YYYY-MM-DD') AS HIRE_DATE,
    SALARY
FROM EMPLOYEES
WHERE DEPARTMENT = '営業部'
ORDER BY HIRE_DATE
```

#### 期待される出力 (`day3/output/day3_sales_dept_employees.csv`)
```csv
EMP_ID,EMP_NAME,DEPARTMENT,HIRE_DATE,SALARY
E001,山田太郎,営業部,2020-04-01,450000
E005,伊藤健一,営業部,2022-03-01,350000
E008,小林恵子,営業部,2023-01-16,320000
```

### 作業4: データ型マッピング検証

#### 検証用テーブル作成
```sql
CREATE TABLE DATA_TYPE_TEST (
    COL_VARCHAR VARCHAR2(100),
    COL_NUMBER NUMBER(15,2),
    COL_DATE DATE,
    COL_TIMESTAMP TIMESTAMP,
    COL_CLOB CLOB
);
```

#### 入力ファイル (`input_files/csv/day3_datatype_test.csv`)
```csv
col_varchar,col_number,col_date,col_timestamp,col_clob
テストデータ1,12345.67,2024-01-15,2024-01-15 10:30:45,長いテキストデータサンプル1
テストデータ2,98765.43,2024-02-20,2024-02-20 14:15:30,長いテキストデータサンプル2
日本語テスト,11111.11,2024-03-25,2024-03-25 09:00:00,マルチバイト文字テスト
```

## ✅ Day 3 検証基準

| # | チェック項目 | 合否 |
|---|-------------|------|
| 1 | Oracle接続が確立できる | [ ] |
| 2 | CSVからOracleへのロードが成功 | [ ] |
| 3 | 全8件のデータがINSERTされている | [ ] |
| 4 | OracleからCSVへのエクスポートが成功 | [ ] |
| 5 | WHERE条件でのフィルタが正確 | [ ] |
| 6 | 各データ型の変換が正確 | [ ] |
| 7 | 接続設定書を提出 | [ ] |

---

# 📅 Day 4: Snowflake接続とクラウドDB連携

## 🎯 目標
DataStageからSnowflakeへの接続を設定し、クラウドデータウェアハウスとのデータ連携を実現する。

## 📚 学習内容

### 1. Snowflake Connector設定
- Snowflake ODBC Driver設定
- 接続文字列の構成
- ウェアハウス/データベース/スキーマの指定
- 認証方式（ユーザー/パスワード、キーペア）

### 2. Snowflake特有の考慮事項
| 項目 | 説明 |
|------|------|
| Warehouse | 計算リソース（サイズ選択） |
| Database | データベース名 |
| Schema | スキーマ名 |
| Role | 権限ロール |

### 3. 接続文字列フォーマット
```
Driver=SnowflakeDSIIDriver;
Server={account}.snowflakecomputing.com;
Database={database};
Schema={schema};
Warehouse={warehouse};
Role={role};
```

## 📝 今日の作業

### 作業1: Snowflake接続設定

#### 接続設定書テンプレート
```markdown
# Snowflake接続設定書

## 接続情報
| 項目 | 値 |
|------|-----|
| アカウント | ______________.snowflakecomputing.com |
| ウェアハウス | ______________ |
| データベース | ______________ |
| スキーマ | ______________ |
| ロール | ______________ |
| ユーザー名 | ______________ |

## 接続テスト
- 接続日時: ____________
- 結果: [ ] 成功 / [ ] 失敗
```

### 作業2: CSVからSnowflakeへのロードジョブ

#### 入力ファイル (`input_files/csv/day4_transactions.csv`)
```csv
transaction_id,customer_id,product_id,quantity,amount,transaction_date,payment_method
TXN001,C001,P001,2,30000,2024-01-15 10:30:00,CREDIT_CARD
TXN002,C002,P002,1,15000,2024-01-15 11:45:00,BANK_TRANSFER
TXN003,C001,P003,3,24000,2024-01-16 09:15:00,CREDIT_CARD
TXN004,C003,P001,1,15000,2024-01-16 14:20:00,CASH
TXN005,C002,P004,5,50000,2024-01-17 16:00:00,CREDIT_CARD
TXN006,C004,P002,2,30000,2024-01-17 17:30:00,BANK_TRANSFER
TXN007,C001,P005,1,80000,2024-01-18 10:00:00,CREDIT_CARD
TXN008,C005,P003,4,32000,2024-01-18 13:45:00,CASH
```

#### Snowflakeテーブル定義 (DDL)
```sql
CREATE TABLE TRANSACTIONS (
    TRANSACTION_ID VARCHAR(20) PRIMARY KEY,
    CUSTOMER_ID VARCHAR(10) NOT NULL,
    PRODUCT_ID VARCHAR(10) NOT NULL,
    QUANTITY INTEGER,
    AMOUNT DECIMAL(12,2),
    TRANSACTION_DATE TIMESTAMP_NTZ,
    PAYMENT_METHOD VARCHAR(20),
    LOAD_TIMESTAMP TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

#### ジョブ構成
```
[Sequential File] → [Transformer] → [Snowflake Connector]
    (CSV読込)        (型変換)        (INSERT)
```

### 作業3: OracleからSnowflakeへのデータ移行ジョブ

#### ジョブ構成
```
[Oracle Enterprise] → [Transformer] → [Snowflake Connector]
    (SELECT)           (マッピング)      (INSERT)
```

#### ソーステーブル (Oracle)
Day 3で作成したEMPLOYEESテーブル

#### ターゲットテーブル (Snowflake)
```sql
CREATE TABLE EMPLOYEES_MIGRATED (
    EMP_ID VARCHAR(10) PRIMARY KEY,
    EMP_NAME VARCHAR(50),
    DEPARTMENT VARCHAR(30),
    HIRE_DATE DATE,
    SALARY NUMBER(10),
    SOURCE_SYSTEM VARCHAR(20) DEFAULT 'ORACLE',
    MIGRATION_DATE TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

#### 期待される結果
Oracleの8件のデータがSnowflakeに移行される

### 作業4: Snowflakeからの集計データ抽出

#### SQLクエリ
```sql
SELECT
    PAYMENT_METHOD,
    COUNT(*) AS TRANSACTION_COUNT,
    SUM(AMOUNT) AS TOTAL_AMOUNT,
    AVG(AMOUNT) AS AVG_AMOUNT
FROM TRANSACTIONS
GROUP BY PAYMENT_METHOD
ORDER BY TOTAL_AMOUNT DESC
```

#### 期待される出力 (`day4/output/day4_payment_summary.csv`)
```csv
PAYMENT_METHOD,TRANSACTION_COUNT,TOTAL_AMOUNT,AVG_AMOUNT
CREDIT_CARD,4,184000,46000.00
BANK_TRANSFER,2,45000,22500.00
CASH,2,47000,23500.00
```

### 作業5: データ型マッピング比較表作成

#### 成果物テンプレート
| Oracle型 | Snowflake型 | DataStage型 | 変換時の注意点 |
|---------|------------|------------|--------------|
| VARCHAR2 | VARCHAR | VarChar | 長さ確認 |
| NUMBER | DECIMAL | Decimal | 精度確認 |
| DATE | DATE | Date | 形式統一 |
| TIMESTAMP | TIMESTAMP_NTZ | Timestamp | タイムゾーン |
| CLOB | VARCHAR(16777216) | LongVarChar | サイズ制限 |

## ✅ Day 4 検証基準

| # | チェック項目 | 合否 |
|---|-------------|------|
| 1 | Snowflake接続が確立できる | [ ] |
| 2 | CSVからSnowflakeへのロードが成功 | [ ] |
| 3 | 全8件のトランザクションがINSERT | [ ] |
| 4 | Oracle→Snowflake移行ジョブが成功 | [ ] |
| 5 | 移行データの整合性確認 | [ ] |
| 6 | 集計クエリ結果が正確 | [ ] |
| 7 | 接続設定書を提出 | [ ] |
| 8 | データ型マッピング比較表を提出 | [ ] |

---

# 📅 Day 5: 総合演習とナレッジシェアリング

## 🎯 目標
これまでの学習内容を統合した実践的なETLパイプラインを構築し、学んだ知識を文書化して共有する。

## 📚 学習内容

### 1. エラーハンドリング
- Reject Link の設定
- ログ出力設定
- リカバリー戦略

### 2. ジョブ設計ベストプラクティス
- パラメータ化
- 再利用可能なコンポーネント
- 命名規則

### 3. トラブルシューティング
- Director でのジョブ監視
- ログ解析
- よくあるエラーと対処法

## 📝 今日の作業

### 作業1: Mini-Project - 統合ETLパイプライン

#### シナリオ
企業の販売管理システムを構築する。複数ソースからデータを取得し、統合してSnowflakeのデータウェアハウスに格納する。

#### 入力ファイル1: 顧客マスタ (`input_files/csv/day5_customers_master.csv`)
```csv
customer_id,company_name,industry,region,registration_date,credit_limit
C001,山田商事株式会社,製造業,関東,2020-01-15,5000000
C002,鈴木工業有限会社,建設業,関西,2019-06-20,3000000
C003,佐藤電機株式会社,小売業,中部,2021-03-10,4000000
C004,高橋物産株式会社,卸売業,九州,2018-11-05,6000000
C005,伊藤建設株式会社,建設業,東北,2022-02-28,2500000
```

#### 入力ファイル2: 商品マスタ (`input_files/xml/day5_products_master.xml`)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<products>
  <product>
    <product_id>P001</product_id>
    <product_name>高性能サーバー</product_name>
    <category>IT機器</category>
    <unit_price>150000</unit_price>
    <supplier>東京電子</supplier>
  </product>
  <product>
    <product_id>P002</product_id>
    <product_name>ネットワークスイッチ</product_name>
    <category>IT機器</category>
    <unit_price>80000</unit_price>
    <supplier>大阪通信</supplier>
  </product>
  <product>
    <product_id>P003</product_id>
    <product_name>オフィスチェア</product_name>
    <category>オフィス家具</category>
    <unit_price>45000</unit_price>
    <supplier>名古屋家具</supplier>
  </product>
  <product>
    <product_id>P004</product_id>
    <product_name>複合機</product_name>
    <category>OA機器</category>
    <unit_price>250000</unit_price>
    <supplier>福岡OA</supplier>
  </product>
  <product>
    <product_id>P005</product_id>
    <product_name>会議用テーブル</product_name>
    <category>オフィス家具</category>
    <unit_price>120000</unit_price>
    <supplier>名古屋家具</supplier>
  </product>
</products>
```

#### 入力ファイル3: 売上トランザクション (Oracle SALES_TRANSACTIONS テーブル)
```sql
-- Oracleに事前ロード用データ
INSERT INTO SALES_TRANSACTIONS VALUES ('S001', 'C001', 'P001', 2, '2024-01-15', 'COMPLETED');
INSERT INTO SALES_TRANSACTIONS VALUES ('S002', 'C002', 'P003', 5, '2024-01-16', 'COMPLETED');
INSERT INTO SALES_TRANSACTIONS VALUES ('S003', 'C003', 'P002', 3, '2024-01-17', 'PENDING');
INSERT INTO SALES_TRANSACTIONS VALUES ('S004', 'C001', 'P004', 1, '2024-01-18', 'COMPLETED');
INSERT INTO SALES_TRANSACTIONS VALUES ('S005', 'C004', 'P005', 2, '2024-01-19', 'COMPLETED');
INSERT INTO SALES_TRANSACTIONS VALUES ('S006', 'C002', 'P001', 1, '2024-01-20', 'CANCELLED');
INSERT INTO SALES_TRANSACTIONS VALUES ('S007', 'C005', 'P002', 4, '2024-01-21', 'COMPLETED');
INSERT INTO SALES_TRANSACTIONS VALUES ('S008', 'C003', 'P004', 2, '2024-01-22', 'PENDING');
```

#### ジョブフロー設計

```
Job 1: Load_Customer_Master
[CSV] → [Transformer] → [Snowflake: DIM_CUSTOMER]

Job 2: Load_Product_Master
[XML] → [Transformer] → [Snowflake: DIM_PRODUCT]

Job 3: Load_Sales_Transactions
[Oracle] → [Lookup: Customer] → [Lookup: Product] → [Transformer] → [Snowflake: FACT_SALES]
              ↓                      ↓
         [Reject File]          [Reject File]

Job Sequence: Master_ETL_Sequence
[Job 1] → [Job 2] → [Job 3]
```

#### Snowflakeターゲットテーブル

```sql
-- 顧客ディメンション
CREATE TABLE DIM_CUSTOMER (
    CUSTOMER_KEY INTEGER AUTOINCREMENT PRIMARY KEY,
    CUSTOMER_ID VARCHAR(10) UNIQUE,
    COMPANY_NAME VARCHAR(100),
    INDUSTRY VARCHAR(50),
    REGION VARCHAR(20),
    REGISTRATION_DATE DATE,
    CREDIT_LIMIT DECIMAL(12,2),
    EFFECTIVE_DATE DATE,
    ETL_LOAD_DATE TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);

-- 商品ディメンション
CREATE TABLE DIM_PRODUCT (
    PRODUCT_KEY INTEGER AUTOINCREMENT PRIMARY KEY,
    PRODUCT_ID VARCHAR(10) UNIQUE,
    PRODUCT_NAME VARCHAR(100),
    CATEGORY VARCHAR(50),
    UNIT_PRICE DECIMAL(10,2),
    SUPPLIER VARCHAR(50),
    EFFECTIVE_DATE DATE,
    ETL_LOAD_DATE TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);

-- 売上ファクト
CREATE TABLE FACT_SALES (
    SALES_KEY INTEGER AUTOINCREMENT PRIMARY KEY,
    SALES_ID VARCHAR(10),
    CUSTOMER_KEY INTEGER REFERENCES DIM_CUSTOMER(CUSTOMER_KEY),
    PRODUCT_KEY INTEGER REFERENCES DIM_PRODUCT(PRODUCT_KEY),
    QUANTITY INTEGER,
    UNIT_PRICE DECIMAL(10,2),
    TOTAL_AMOUNT DECIMAL(12,2),
    SALES_DATE DATE,
    STATUS VARCHAR(20),
    ETL_LOAD_DATE TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

#### 期待される出力

**DIM_CUSTOMER (5件)**
| CUSTOMER_KEY | CUSTOMER_ID | COMPANY_NAME | INDUSTRY | REGION |
|--------------|-------------|--------------|----------|--------|
| 1 | C001 | 山田商事株式会社 | 製造業 | 関東 |
| 2 | C002 | 鈴木工業有限会社 | 建設業 | 関西 |
| ... | ... | ... | ... | ... |

**DIM_PRODUCT (5件)**
| PRODUCT_KEY | PRODUCT_ID | PRODUCT_NAME | CATEGORY | UNIT_PRICE |
|-------------|------------|--------------|----------|------------|
| 1 | P001 | 高性能サーバー | IT機器 | 150000 |
| 2 | P002 | ネットワークスイッチ | IT機器 | 80000 |
| ... | ... | ... | ... | ... |

**FACT_SALES (8件)**
| SALES_KEY | SALES_ID | CUSTOMER_KEY | PRODUCT_KEY | QUANTITY | TOTAL_AMOUNT |
|-----------|----------|--------------|-------------|----------|--------------|
| 1 | S001 | 1 | 1 | 2 | 300000 |
| 2 | S002 | 2 | 3 | 5 | 225000 |
| ... | ... | ... | ... | ... | ... |

### 作業2: エラーハンドリングの実装

#### Rejectファイル出力設定
不正データは以下のファイルに出力：
- `day5/output/reject_customer_lookup.csv`
- `day5/output/reject_product_lookup.csv`

#### テスト用不正データ
入力に以下の不正データを追加してテスト：
```csv
S009,C999,P001,1,2024-01-23,COMPLETED  # 存在しない顧客ID
S010,C001,P999,1,2024-01-23,COMPLETED  # 存在しない商品ID
```

### 作業3: ナレッジシェアリング - 学習ログ作成

#### 成果物テンプレート (`day5/docs/Learning_Log.md`)
```markdown
# DataStage学習ログ

## 執筆者
- 名前: _______________
- 日付: _______________

## 1. 学んだ主要概念

### ETL基礎
- (ここに記載)

### DataStageアーキテクチャ
- (ここに記載)

## 2. 技術的なつまずきポイント（Top 3）

### ポイント1: [タイトル]
- **問題**:
- **原因**:
- **解決策**:
- **参考リンク**:

### ポイント2: [タイトル]
- **問題**:
- **原因**:
- **解決策**:

### ポイント3: [タイトル]
- **問題**:
- **原因**:
- **解決策**:

## 3. ベストプラクティス

### 接続設定
- (ここに記載)

### ジョブ設計
- (ここに記載)

### エラーハンドリング
- (ここに記載)

## 4. 今後の学習課題
- [ ]
- [ ]
- [ ]
```

### 作業4: 接続設定ドキュメント完成版

#### 成果物テンプレート (`day5/docs/Connection_Settings_Guide.md`)
```markdown
# DataStage接続設定ガイド

## 1. Oracle接続設定

### 前提条件
- Oracle Instant Client インストール済み
- tnsnames.ora 設定済み

### 設定手順
1. (手順を記載)
2. (手順を記載)

### 接続テスト方法
```
(コマンドまたは手順)
```

## 2. Snowflake接続設定

### 前提条件
- Snowflake ODBC Driver インストール済み

### 設定手順
1. (手順を記載)
2. (手順を記載)

### 接続テスト方法
```
(コマンドまたは手順)
```

## 3. トラブルシューティング

### よくあるエラーと対処法
| エラー | 原因 | 対処法 |
|-------|------|-------|
| ORA-12154 | TNS設定エラー | tnsnames.ora確認 |
| ... | ... | ... |
```

## ✅ Day 5 検証基準

| # | チェック項目 | 合否 |
|---|-------------|------|
| 1 | 顧客マスタロードジョブ成功（5件） | [ ] |
| 2 | 商品マスタロードジョブ成功（5件） | [ ] |
| 3 | 売上トランザクションロードジョブ成功 | [ ] |
| 4 | ディメンション参照（Lookup）が正確 | [ ] |
| 5 | TOTAL_AMOUNT計算が正確 | [ ] |
| 6 | エラーハンドリングが機能 | [ ] |
| 7 | Rejectファイルに不正データ出力 | [ ] |
| 8 | ジョブシーケンスが正常実行 | [ ] |
| 9 | Learning_Log.md 提出 | [ ] |
| 10 | Connection_Settings_Guide.md 提出 | [ ] |

---

# 📋 最終成果物一覧

## 提出物チェックリスト

### Day 1
- [ ] 環境構築確認書
- [ ] Hello Worldジョブ（.dsx）
- [ ] ジョブ設計図

### Day 2
- [ ] CSV変換ジョブ
- [ ] XML処理ジョブ
- [ ] 固定長ファイル処理ジョブ
- [ ] 各ジョブの出力ファイル

### Day 3
- [ ] Oracle接続設定書
- [ ] CSVからOracleロードジョブ
- [ ] OracleからCSVエクスポートジョブ
- [ ] データ型検証結果

### Day 4
- [ ] Snowflake接続設定書
- [ ] CSVからSnowflakeロードジョブ
- [ ] Oracle→Snowflake移行ジョブ
- [ ] データ型マッピング比較表

### Day 5
- [ ] Mini-Project 全ジョブ
- [ ] Learning_Log.md
- [ ] Connection_Settings_Guide.md
- [ ] 最終プレゼンテーション資料

---

# ✅ 総合検証基準 (Definition of Done)

## 技術スキル
| スキル | 検証方法 | 合否 |
|--------|---------|------|
| ETL基本概念の理解 | Learning_Logの内容確認 | [ ] |
| DataStage基本操作 | ジョブ作成・実行 | [ ] |
| ファイル処理（CSV/XML/TXT） | Day 2成果物 | [ ] |
| Oracle接続・操作 | Day 3成果物 | [ ] |
| Snowflake接続・操作 | Day 4成果物 | [ ] |
| 統合ETL設計 | Mini-Project | [ ] |

## ドキュメンテーション
| 項目 | 検証方法 | 合否 |
|------|---------|------|
| 接続設定書 | 再現可能性確認 | [ ] |
| 学習ログ | 内容の充実度 | [ ] |
| トラブルシューティング | 実用性確認 | [ ] |

## 最終確認
- [ ] 全ジョブがエラーなく実行完了
- [ ] 出力データの整合性確認済み
- [ ] ドキュメント一式提出完了
- [ ] ナレッジシェアリング実施完了

---

# 📚 参考リソース

## 公式ドキュメント
- [IBM DataStage Documentation](https://www.ibm.com/docs/en/iis)
- [Oracle Database Documentation](https://docs.oracle.com/en/database/)
- [Snowflake Documentation](https://docs.snowflake.com/)

## 推奨学習順序
1. DataStage基礎 → 2. ファイル処理 → 3. DB接続 → 4. 統合設計

---

*このドキュメントは IBM DataStage ETL トレーニング用に作成されました。*
