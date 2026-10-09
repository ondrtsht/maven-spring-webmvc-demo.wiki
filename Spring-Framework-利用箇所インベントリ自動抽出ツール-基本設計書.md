# Spring Framework 利用箇所インベントリ自動抽出ツール 基本設計書

## 1. 概要
本ツールは、Linux環境およびMavenビルドシステムを採用したプレーンなSpring Frameworkアプリケーションを対象とします。Javaコンパイル済みクラスおよびXML設定ファイルを静的に解析し、Spring Frameworkに関連する依存要素（パッケージ、クラス、アノテーション、XML定義、ネームスペース）を網羅的に抽出して統合インベントリを出力するツールです。

## 2. 目的・背景
* 近年のSpring Frameworkの短いサポートサイクル（EOL）に伴う継続的なバージョンアップ作業において、影響範囲（利用箇所）の調査工数を大幅に削減する。
* 「静的解析による網羅的な利用箇所の特定」を機械化し、バージョンアップ時の差分検証（`git diff` 等）のインプットとなる正確なインベントリを確立する。

## 3. 前提条件・制約事項
* **実行環境**: LinuxベースOS（Bash, Python 3 標準搭載環境）
* **ビルドツール**: Apache Maven（事前にJavaコンパイルが完了していること）
* **対象スコープ**: プレーンなSpring Framework（Spring Boot不使用）

---

## 4. システム構成・アーキテクチャ

本ツールは、軽量なシェルスクリプト（ビルド・実行制御）と、柔軟なテキストおよび構造解析を行うPythonスクリプト（コア解析エンジン）の組み合わせにより構成します。

```text
[ 入力元 ]
 ├── target/classes/         (Java コンパイル済みクラス)
 └── src/main/resources/     (XML 設定ファイル群)
       ↓
[ 解析エンジン (Python + jdeps) ]
 ├── モジュール1: Javaバイトコード/依存関係スキャナー
 └── モジュール2: XML設定ファイルパーサー
       ↓
[ 出力 ]
 └── used_spring_inventory.json (統合インベントリ)
```

---

## 5. 機能詳細設計

### 5.1 Java依存関係解析モジュール
* **入力**: `target/classes` 配下の `.class` ファイル群、およびプロジェクトのクラスパス。
* **処理ロジック**:
  1. JDK標準ツール `jdeps` を使用し、クラスファイルが外部参照しているパッケージおよびクラスを抽出する。
  2. フィルタリング条件として、`org.springframework` および関連する標準アノテーションパッケージ（`javax.annotation`, `jakarta.annotation` 等）に合致するものを抽出する。
* **出力項目**: 依存しているSpringのパッケージ名、クラス名、参照元クラス。

### 5.2 XML設定ファイル解析モジュール
* **入力**: `src/main/resources/**/*.xml` などの設定ファイル群。
* **処理ロジック**:
  1. Pythonの `xml.etree.ElementTree` を使用してXMLをDOMパースする。
  2. 各要素を走査し、以下のパターンに合致する文字列を収集する：
     * `<bean class="org.springframework.xxx">` などの `class` 属性値。
     * `xmlns` または `xsi:schemaLocation` 内の `springframework.org` を含むスキーマURL。
     * Spring特有のネームスペースを持つタグ名（例: `tx:advice`, `aop:config` 等）。
* **出力項目**: 検出されたSpringクラス名、スキーマURL、タグ名。

### 5.3 インベントリ統合・正規化モジュール
* **処理ロジック**:
  * Java解析結果とXML解析結果をマージする。
  * 重複排除（Deduplication）とアルファベット順ソートを行う。
  * メンテナンス性を考慮し、機械可読性の高い JSON 形式で出力する。

---

## 6. 出力データ仕様（インベントリ定義）

出力ファイル名: `used_spring_inventory.json`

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

## 7. 運用・実行フロー

1. **ビルドの実行**:
   ```bash
   mvn clean compile
   ```
2. **抽出ツールの実行**:
   ```bash
   bash run_spring_inventory.sh
   ```
3. **成果物の確認・連携**:
   生成された `used_spring_inventory.json` を基に、新旧バージョンのSpringリポジトリ間での `git diff` 比較スクリプトへ入力として引き渡す。
>>>>