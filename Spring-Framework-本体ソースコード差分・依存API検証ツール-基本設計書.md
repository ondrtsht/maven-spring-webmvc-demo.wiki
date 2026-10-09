# Spring Framework 本体ソースコード差分・依存API検証ツール 基本設計書

## 1. 概要・目的
本ツールは、前段で抽出された自社アプリケーションのSpring利用インベントリ（`used_spring_inventory.json`）を起点として、**Spring Framework本体（フレームワークのソースコード側）の対応クラス・メソッドを特定**し、異なるバージョン間におけるソースコードの差分や、内部で使用されている下位APIの変更・互換性を再帰的に静的解析・判定するためのツールです。

* **目的**: 
  1. Spring Frameworkのバージョンアップ（例: EOL対応やSpring 7.0へのメジャーバージョンアップ）に伴い、利用しているSpring本体のクラスや内部APIに破壊的変更（Breaking Changes）や互換性のない差異がないかを機械的に検出する。
  2. 自プロジェクトからは直接見えない、Spring内部の依存API（再帰的な呼び出し先）まで含めてバージョン差異を網羅的に判定する。

---

## 2. アーキテクチャと検証フロー

```text
[ 入力元 ]
 ├── used_spring_inventory.json (利用箇所インベントリ)
 └── spring-framework-src/      (比較対象となるSpring本体のソースコード群：旧版/新版)
       ↓
[ 本体ソース検証エンジン (Python) ]
 ├── モジュール1: Spring本体ソース特定・マッピング
 ├── モジュール2: バージョン間ソース差分解析 (Diff Engine)
 └── モジュール3: 再帰的内部API依存関係トラッカー
       ↓
[ 出力 ]
 └── spring_version_compat_report.json (互換性・差分判定レポート)
```

---

## 3. 各モジュールの設計思想とロジック詳細

### 3.1 Spring本体ソースコード特定モジュール
* **設計思想**:
  自プロジェクトのインベントリに記載されている完全修飾名（FQCN、例: `org.springframework.jdbc.core.JdbcTemplate`）をキーとして、Spring Framework本体のソースツリー内における該当 `.java` ファイルのパスを動的に逆引き・特定します。
* **ロジック**:
  インベントリのクラス名からファイルパス（例: `org/springframework/jdbc/core/JdbcTemplate.java`）を組み立て、Spring本体のソースコードリポジトリ（または展開されたソースディレクトリ）内に存在するかを検証します。

### 3.2 バージョン間ソース差分検証モジュール（Diff Engine）
* **設計思想**:
  Spring本体の「アップグレード前」と「アップグレード後」の2つのソースツリー（あるいは特定のバージョン間）を対象に、該当クラスのソースコードに差分（`git diff` または ASTベースの差分）が存在するかを判定します。
* **ロジック**:
  Pythonの `difflib` または `subprocess` による `git diff` を活用し、クラス内のメソッドシグネチャや処理ロジックに変更があるかを検出します。変更がある場合は「要注意（互換性確認対象）」としてフラグを立てます。

### 3.3 再帰的API依存関係トラッカー
* **設計思想**:
  指定されたSpringクラスが内部で呼び出している他のSpring内部クラスやメソッド（下位API）を再帰的にパースし、その下位APIも含めてバージョン間の差分や削除（EOLによる廃止など）がないかを追跡します。
* **ロジック**:
  1. 対象のSpringクラスの `.java` ソースコードを構文解析（または正規表現によるインポート・メソッド呼び出し抽出）し、内部で依存している他の `org.springframework.*` クラスを抽出する。
  2. 抽出された下位クラス群に対しても再帰的に差分検証を適用し、依存ツリー全体での非互換性をあぶり出す。

---

## 4. 出力データ仕様（`spring_version_compat_report.json`）

```json
{
  "metadata": {
    "generated_at": "2026-10-10T13:00:00Z",
    "compared_versions": {
      "base_version": "6.2.0",
      "target_version": "7.0.0"
    }
  },
  "compatibility_analysis": [
    {
      "spring_class": "org.springframework.jdbc.core.JdbcTemplate",
      "source_file": "org/springframework/jdbc/core/JdbcTemplate.java",
      "has_class_diff": true,
      "diff_summary": "Signature changed in execution method.",
      "recursive_dependencies": [
        {
          "callee_class": "org.springframework.dao.DataAccessException",
          "has_diff": false
        }
      ]
    }
  ]
}
```

---

## 5. 実行スクリプト（Pythonインライン実行用骨子）

```python
import sys, os, json, subprocess, difflib, glob
from datetime import datetime

inventory_file = "used_spring_inventory.json"
spring_src_base = "./spring-framework-v1/spring-core" # 比較元Springソース
spring_src_target = "./spring-framework-v2/spring-core" # 比較先Springソース
output_report = "spring_version_compat_report.json"

if not os.path.exists(inventory_file):
    print(f"[ERROR] {inventory_file} not found.", file=sys.stderr)
    sys.exit(1)

with open(inventory_file, 'r', encoding='utf-8') as f:
    inv_data = json.load(f)

targets = inv_data.get("java_dependencies", [])
analysis_results = []

for target in targets:
    # Convert FQCN to relative file path (e.g. org.springframework.xxx -> org/springframework/xxx.java)
    rel_path = target.replace(".", "/") + ".java"
    file_base = os.path.join(spring_src_base, rel_path)
    file_target = os.path.join(spring_src_target, rel_path)
    
    has_diff = False
    diff_summary = "No changes or source not found."
    
    if os.path.exists(file_base) and os.path.exists(file_target):
        try:
            with open(file_base, 'r', encoding='utf-8', errors='ignore') as f1, \
                 open(file_target, 'r', encoding='utf-8', errors='ignore') as f2:
                lines1 = f1.readlines()
                lines2 = f2.readlines()
                
                diff = list(difflib.unified_diff(lines1, lines2, fromfile=file_base, tofile=file_target))
                if diff:
                    has_diff = True
                    diff_summary = f"{len(diff)} diff lines detected."
                else:
                    diff_summary = "Identical across versions."
        except Exception as e:
            diff_summary = f"Error reading source: {str(e)}"
            
    analysis_results.append({
        "spring_class": target,
        "source_file": rel_path,
        "has_class_diff": has_diff,
        "diff_summary": diff_summary
    })

report_data = {
    "metadata": {
        "generated_at": datetime.utcnow().isoformat() + "Z",
        "compared_base": spring_src_base,
        "compared_target": spring_src_target
    },
    "compatibility_analysis": analysis_results
}

with open(output_report, 'w', encoding='utf-8') as f:
    json.dump(report_data, f, indent=2, ensure_ascii=False)

print(f"Spring compatibility report generated successfully: {output_report}")
```