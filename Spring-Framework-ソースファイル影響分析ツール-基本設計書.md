# Spring Framework ソースファイル影響分析ツール 基本設計書

## 1. 概要
本ツールは、前段ツールが生成した統合インベントリ `used_spring_inventory.json` を入力として受け取り、ターゲットとなるプロジェクトのソースコード（`.java`）やビルド設定ファイル群をスキャンして、**「どのソースファイルのどの行で、そのSpring依存要素が利用されているか」**を特定し、マッピングレポートを出力するツールです。

## 2. 目的・背景
* インベントリによって「どのクラスやXMLが使われているか」は判明するものの、バージョンアップやJakarta EE移行（`javax` -> `jakarta`）の際には、**「具体的にどのソースコードの何行目を修正すべきか」**を迅速に特定する必要がある。
* 目視による全件探索を排除し、機械的な逆引きマッピングにより修正作業の工数を劇的に削減する。

## 3. 前提条件・制約事項
* **実行環境**: LinuxベースOS（Bash, Python 3 標準搭載環境）
* **入力成果物**: `used_spring_inventory.json`
* **対象スコープ**: プロジェクトのソースコードディレクトリ（`src/main/java` 等）およびXML設定ファイル群

---

## 4. システム構成・アーキテクチャ

```text
[ 入力元 ]
 ├── used_spring_inventory.json (インベントリ)
 └── src/main/java/             (Java ソースコード群)
       ↓
[ 逆引き解析エンジン (Python) ]
 ├── モジュール1: インベントリパーサー
 └── モジュール2: ソースコード静的スキャナー (行単位マッチング)
       ↓
[ 出力 ]
 └── spring_impact_report.json (影響範囲マッピングレポート)
```

---

## 5. 機能詳細設計・設計思想

### 5.1 インベントリローダー
* **処理ロジック**: `used_spring_inventory.json` を読み込み、`java_dependencies` および `xml_configurations` のリストをメモリ上に展開する。

### 5.2 ソースコード逆引きスキャナー
* **設計思想**: 単純な文字列一致による誤検知を防ぐため、Javaソースコードの場合は「インポート宣言」または「完全修飾名・メソッド/アノテーションの使用箇所」を正確に捉え、XMLの場合は該当Beanやネームスペースが出現する行番号を特定する。
* **処理ロジック**:
  1. `src/main/java/**/*.java` を再帰的に走査する。
  2. 各ファイルを1行ずつ読み込み（またはASTに近いアプローチとして正規表現で）、インベントリ内のクラス名・パッケージ名が含まれているかをチェックする。
  3. ヒットした場合は、**「ファイルパス」「行番号」「該当コードスニペット」「マッチしたSpring要素」**を紐付けて記録する。

### 5.3 影響範囲レポート統合モジュール
* **処理ロジック**: 検出されたソースコード上のヒット情報を集約し、開発者が修正作業を行いやすい構造化されたJSON（および必要に応じてサマリー）として出力する。

---

## 6. 出力データ仕様（`spring_impact_report.json`）

```json
{
  "metadata": {
    "generated_at": "2026-10-10T12:30:00Z",
    "inventory_source": "./used_spring_inventory.json"
  },
  "impact_mapping": [
    {
      "spring_element": "org.springframework.transaction.annotation.Transactional",
      "occurrences": [
        {
          "file_path": "src/main/java/com/example/service/UserService.java",
          "line_number": 42,
          "snippet": "@Transactional"
        }
      ]
    },
    {
      "spring_element": "org.springframework.jdbc.core.JdbcTemplate",
      "occurrences": [
        {
          "file_path": "src/main/java/com/example/dao/UserDao.java",
          "line_number": 15,
          "snippet": "private final JdbcTemplate jdbcTemplate;"
        }
      ]
    }
  ]
}
```

---

## 7. 実装スクリプト（Pythonインライン実行用骨子）

```python
import sys, os, glob, json, re
from datetime import datetime

inventory_file = "used_spring_inventory.json"
src_dir = "./src/main/java"
output_report = "spring_impact_report.json"

if not os.path.exists(inventory_file):
    print(f"[ERROR] {inventory_file} not found. Run inventory tool first.", file=sys.stderr)
    sys.exit(1)

with open(inventory_file, 'r', encoding='utf-8') as f:
    inv_data = json.load(f)

# Targets to search (Focusing on java_dependencies classes/packages)
targets = inv_data.get("java_dependencies", [])
impact_mapping = []

for target in targets:
    # Extract simple class name or full qualifier for robust matching
    short_name = target.split(".")[-1]
    occurrences = []

    if os.path.exists(src_dir):
        for java_file in glob.glob(os.path.join(src_dir, '**/*.java'), recursive=True):
            try:
                with open(java_file, 'r', encoding='utf-8', errors='ignore') as jf:
                    for line_num, line in enumerate(jf, 1):
                        # Match if the short class name or full name is present
                        if short_name in line or target in line:
                            occurrences.append({
                                "file_path": java_file,
                                "line_number": line_num,
                                "snippet": line.strip()
                            })
            except Exception:
                pass
    
    if occurrences:
        impact_mapping.append({
            "spring_element": target,
            "occurrences": occurrences
        })

report_data = {
    "metadata": {
        "generated_at": datetime.utcnow().isoformat() + "Z",
        "inventory_source": inventory_file
    },
    "impact_mapping": impact_mapping
}

with open(output_report, 'w', encoding='utf-8') as f:
    json.dump(report_data, f, indent=2, ensure_ascii=False)

print(f"Impact report generated successfully: {output_report}")
```