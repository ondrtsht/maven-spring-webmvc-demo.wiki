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

# Spring Framework 7.0 仕様と設計根拠に関するリファレンス

## 1. Spring Framework 7.0 における主な仕様と設計の根拠

### ① `javax.*` から `jakarta.*` への完全移行（アノテーションの変更）
* **設計上の配慮**: Java依存関係やアノテーション解析において、従来の `javax.annotation` や `javax.inject` が完全に削除されている点をスコープに含める必要があります。
* **公式仕様の根拠**: 
  * [Spring Framework 7.0 Release Notes - Removed APIs (javax.annotation / javax.inject)](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes#removed-apis)
  * **内容**: `@PostConstruct`, `@Resource`, `@Inject` などの `javax.*` パッケージのサポートが完全に廃止され、`jakarta.*` への移行が必須となっています。そのため、静的解析ツール側でも `jakarta.annotation` をターゲットに含める根拠となります。

### ② バイトコード解析およびメタデータ読み取りの仕組み (`spring-core`)
* **設計上の配慮**: アプリケーションのコンパイル済みクラス（`.class`）や `@Configuration` クラスをスキャンする際、Spring Framework自身も内部でバイトコード解析を行っています。
* **公式仕様の根拠**:
  * [Spring Framework 7.0 Release Notes - Class-File API usage / MetadataReaderFactory](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)
  * **内容**: Spring Framework 7.0 の `spring-core` モジュール（`org.springframework.core.type.classreading` パッケージ等）では、アノテーションやクラスメタデータを収集するためにバイトコードリーダ（従来のASMベースからJavaの最新Class-File APIへの適応など）が利用されています。自作のインベントリツールが `target/classes` を対象に `jdeps` やバイトコードレベルで静的解析を行うアプローチは、フレームワーク自体のメタデータ読み取り構造と方向性が一致しています。

### ③ XML設定ファイルとネームスペースの扱い
* **設計上の配慮**: プレーンなSpring環境において依然として残るXML設定ファイル（`applicationContext.xml` など）のスキーマ定義や `<bean class="...">` の追跡。
* **公式仕様の根拠**:
  * [Spring Framework 7.0 Reference Documentation (XML Config / Beans)](https://github.com/spring-projects/spring-framework)
  * **内容**: Spring 7.0 でもプレーンなXMLベースの Bean 定義やネームスペース（`http://www.springframework.org/schema/...`）によるコンテナ構築は引き続きサポートされていますが、Jakarta EE 11 や Servlet 6.1 のベースライン引き上げに伴い、定義されているスキーマやクラスの整合性が厳格に検証されます。

---

## 2. 根拠URL一覧のまとめ

* **Spring Framework 7.0 Release Notes (GitHub Wiki)**:
  [https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)
  * *主な確認ポイント*: 破壊的変更（Removed APIs）、Jakarta EE 11 準拠、`spring-core` のメタデータ読み取り仕様。