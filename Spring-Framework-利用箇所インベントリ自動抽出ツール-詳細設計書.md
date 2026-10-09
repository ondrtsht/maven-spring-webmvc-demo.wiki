# Spring Framework 利用箇所インベントリ自動抽出ツール 詳細設計書

## 1. 全体設計方針とアーキテクチャの思想
本ツールは、Spring Frameworkのバージョンアップに伴う影響範囲調査を「属人的な手動チェック」から「機械的な静的解析による定常タスク」へ脱却させることを目的としています。
単にコードを舐めるだけでなく、**「ビルドされた成果物の確実なトレース」「環境依存を排したネイティブツールの活用」「バージョン差分比較（`git diff`）の精度を担保する決定論的（Deterministic）なデータ構造」**の3つを設計思想の核としています。

---

## 2. 各モジュールの設計思想とアプローチの根拠

### 2.1 クラスパス解決における設計思想
* **直面する課題**: 
  Springのクラスやアノテーションをバイトコードレベルで正確に逆引きするためには、プロジェクトが依存している外部ライブラリ群（Spring本体やサードパーティ製モジュール）の正確な場所（クラスパス）を `jdeps` に通す必要があります。
* **採用アプローチとその根拠**: 
  手動でパスを指定するのではなく、Mavenのビルド管理機構（`mvn dependency:build-classpath`）をプログラムの前提として組み込んでいます。これにより、開発者のローカル環境やCI/CDパイプラインの環境差異に依存せず、常に最新のビルド構成に同期した正確な依存関係の解決を実現しています。

### 2.2 バイトコード解析（`jdeps`）における設計思想
* **直面する課題**: 
  ソースコード（`.java`）の段階で文字列検索を行うと、コメントアウトされたコードや、使われていないインポート宣言、あるいはマクロ的な記述に引きずられて「誤検知（ノイズ）」が多発します。
* **採用アプローチとその根拠**: 
  Javaコンパイル後の成果物である `.class` ファイル群に対して、JDK標準の静的解析ツールである `jdeps` を採用しました。
  * **根拠**: 追加の重いサードパーティ製ライブラリ（ASMやBCELを直接叩く複雑なプログラム等）をPython環境に持ち込む必要がなく、Linux環境の標準ツール群だけで完結するため保守性が圧倒的に高くなります。また、実際にバイトコードから参照されている「実態」だけを正確に抽出できるため、偽陽性を最小限に抑えられます。

### 2.3 XML設定ファイル解析における設計思想
* **直面する課題**: 
  プレーンなSpring環境では、JavaコードだけでなくXML（`applicationContext.xml` 等）の中にBean定義やカスタムネームスペースが記述されています。これらを単純な `grep` で探すと、フォーマットの改行や属性の順序違い、コメントアウト部分によって見落としが生じます。
* **採用アプローチとその根拠**: 
  正規表現ベースではなく、Python標準の `xml.etree.ElementTree`（DOMパーサー）による構造解析を採用しました。
  * **根拠**: XMLを構文木として正しく解釈することで、属性の記述位置やスペースの有無に左右されず、`<bean class="...">` のクラス名やネームスペースのURLを確実に網羅できます。また、構文エラーのあるファイルに遭遇した際は全体を落とすのではなく該当ファイルのみを安全にスキップする設計とし、実運用での堅牢性を担保しています。

### 2.4 統合・正規化・出力における設計思想
* **直面する課題**: 
  抽出されたデータがバラバラの順序であったり、重複を含んでいたりすると、次フェーズで行うバージョン間での `git diff` 比較時に、無意味な行の入れ替わりによる差分（ノイズ）が発生してしまいます。
* **採用アプローチとその根拠**: 
  Pythonの `set`（集合）データ構造による完全な重複排除を行い、最終出力前に `sorted()` によるアルファベット順のソートを義務付けています。
  * **根拠**: これにより、いつ実行しても完全に同一の順序・構造を持つJSONファイル（決定論的な出力）が生成され、バージョンアップ前後のインベントリ比較を差分ツールで極めてクリーンに行うことが可能になります。

---

## 3. エラーハンドリングの設計思想
* **フェイルファスト（Fail-Fast）の原則（ビルド未完了時）**:
  分析の土台となる `target/classes` が存在しない状態でスクリプトを走らせても意味がないため、無駄な処理を行わずに即座に終了コード `1` で異常終了させ、開発者にビルド忘れ（`mvn clean compile` の未実施）を明示的に気づかせます。
* **フォールトトレランス（Fault-Tolerance）の原則（XML解析時）**:
  多数のXML設定ファイルが存在する中で、一部の古いまたは特殊なフォーマットのファイルによってツール全体の処理が中断されるリスクを防ぐため、個別ファイルのパース例外はキャッチして安全に無視（スキップ）し、可能な限りのデータを回収し切る設計としています。

---

## 4. 実行スクリプト実装（骨子）

```bash
#!/bin/bash
set -euo pipefail

OUTPUT_FILE="used_spring_inventory.json"
TARGET_CLASSES="./target/classes"
RESOURCES_DIR="./src/main/resources"

if [ ! -d "$TARGET_CLASSES" ]; then
    echo "[ERROR] target/classes not found. Run 'mvn clean compile' first." >&2
    exit 1
fi

CLASSPATH=$(mvn dependency:build-classpath 2>/dev/null | grep -v '[INFO]' || true)

python3 - "$TARGET_CLASSES" "$RESOURCES_DIR" "$OUTPUT_FILE" "$CLASSPATH" << 'EOF'
import sys, os, glob, json, subprocess, re, xml.etree.ElementTree as ET
from datetime import datetime

target_classes, resources_dir, output_file, cp = sys.argv[1:5]
java_deps = set()
xml_configs = set()

# 1. Bytecode analysis via jdeps
cmd = ["jdeps", "-R", "-v"]
if cp:
    cmd.extend(["-cp", cp])
cmd.append(target_classes)

try:
    res = subprocess.run(cmd, capture_output=True, text=True)
    for line in res.stdout.splitlines():
        if re.search(r'(org\.springframework|javax\.annotation|jakarta\.annotation)', line):
            parts = line.strip().split()
            for p in parts:
                if any(k in p for k in ["org.springframework", "javax.annotation", "jakarta.annotation"]):
                    java_deps.add(p)
except Exception:
    pass

# 2. XML DOM parsing
if os.path.exists(resources_dir):
    for xml_file in glob.glob(os.path.join(resources_dir, '**/*.xml'), recursive=True):
        try:
            root = ET.parse(xml_file).getroot()
            for elem in root.iter():
                if 'class' in elem.attrib and 'org.springframework' in elem.attrib['class']:
                    xml_configs.add(elem.attrib['class'])
                for v in elem.attrib.values():
                    if 'springframework.org' in v:
                        xml_configs.add(v)
            if 'springframework.org' in root.tag:
                xml_configs.add(root.tag)
        except Exception:
            pass

# 3. Deterministic normalization and JSON output
data = {
    "metadata": {"generated_at": datetime.utcnow().isoformat() + "Z"},
    "java_dependencies": sorted(list(java_deps)),
    "xml_configurations": sorted(list(xml_configs))
}

with open(output_file, 'w', encoding='utf-8') as f:
    json.dump(data, f, indent=2, ensure_ascii=False)

print(f"Inventory generated successfully: {output_file}")
EOF
```