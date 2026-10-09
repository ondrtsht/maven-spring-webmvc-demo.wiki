# Spring Framework 利用箇所インベントリ自動抽出ツール アウトプットファイル仕様書

## 1. 概要
本仕様書は、Spring Framework 利用箇所インベントリ自動抽出ツールが出力する成果物である `used_spring_inventory.json` のデータ構造、各項目の意味、および利用目的を定義します。

本JSONファイルは、バージョンアップ前後の差分検証（`git diff` 等）のインプットとして利用されることを前提に、常に決定論的（Deterministic）な順序で生成される仕様となっています。

---

## 2. ファイル基本情報
* **ファイル名**: `used_spring_inventory.json`
* **フォーマット**: JSON (JavaScript Object Notation)
* **文字コード**: UTF-8（BOMなし）
* **インデント**: スペース 2 行
* **出力先**: 実行スクリプト配置ディレクトリ（または指定パス）

---

## 3. JSONスキーマ構造定義

```json
{
  "metadata": {
    "generated_at": "2026-10-10T12:08:00Z",
    "target_directory": "./target/classes"
  },
  "java_dependencies": [
    "org.springframework.context.ApplicationContext",
    "org.springframework.jdbc.core.JdbcTemplate",
    "org.springframework.transaction.annotation.Transactional"
  ],
  "xml_configurations": [
    "org.springframework.jdbc.datasource.DriverManagerDataSource",
    "[http://www.springframework.org/schema/beans/spring-beans.xsd](http://www.springframework.org/schema/beans/spring-beans.xsd)",
    "[http://www.springframework.org/schema/tx/spring-tx.xsd](http://www.springframework.org/schema/tx/spring-tx.xsd)"
  ]
}
```

---

## 4. 各フィールドの詳細仕様

### 4.1 `metadata`（メタデータセクション）
インベントリの生成環境や実行タイミングを記録するオブジェクトです。差分比較時には、タイムスタンプによる不要なノイズを防ぐための参考情報となります。

| キー名 | 型 | 必須 | 説明 |
| :--- | :--- | :--- | :--- |
| `generated_at` | String (ISO 8601) | 必須 | インベントリが生成された日時（UTC）。例: `"2026-10-10T12:08:00Z"` |
| `target_directory` | String | 必須 | 解析対象となったコンパイル済みクラスのルートパス。例: `"./target/classes"` |

### 4.2 `java_dependencies`（Java依存関係配列）
Javaバイトコード（`.class`）の静的解析（`jdeps`）により抽出された、Spring Frameworkおよび関連するアノテーションの完全修飾名（FQCN）のリストです。

* **値の性質**: 
  * Pythonの `set` により重複が完全に排除されていること。
  * `sorted()` によりアルファベット順（昇順）にソートされていること。
* **主な対象例**:
  * Spring Core / Context / JDBC などのクラスおよびパッケージ。
  * バージョン7.0で必須となる `jakarta.annotation.*` などの標準アノテーション（移行漏れ監査用）。

### 4.3 `xml_configurations`（XML設定定義配列）
XML設定ファイルのDOM解析により抽出された、Bean定義クラス名、スキーマURL、ネームスペースのリストです。

* **値の性質**:
  * 重複排除およびアルファベット順ソートが適用されていること。
* **主な対象例**:
  * `<bean class="...">` に指定されたSpringコンポーネントのクラス名。
  * `xmlns` や `xsi:schemaLocation` に定義されている `springframework.org` を含むスキーマ定義URL。
  * ルートタグに現れるSpring固有のネームスペース名。

---

## 5. バージョンアップ運用の活用方針

生成された `used_spring_inventory.json` は、Spring Framework のバージョンアップ前後でそれぞれ取得し、Gitや専用の差分スクリプトを用いて以下のように比較検証します。

1. **廃止API（Removed APIs）の検知**:
   * 旧バージョンのJSONと新バージョンのJSONを比較し、削除されたクラスやパッケージが自社コードのどこで使われていたかを即座に特定する。
2. **Jakarta EE移行監査**:
   * `java_dependencies` 内に古い `javax.annotation` が残存していないかを機械的にチェックする。
3. **影響範囲の特定**:
   * バージョンアップに伴う挙動変更リスクのあるコンポーネント（JDBC、トランザクション管理、AOP等）の利用有無を網羅的に把握する。