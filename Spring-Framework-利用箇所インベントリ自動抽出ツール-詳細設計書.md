# Spring Framework 利用箇所インベントリ自動抽出ツール 詳細設計書

## 1. 処理フローとスクリプト構成
本ツールは、ビルド制御を行うシェルスクリプト（`run_spring_inventory.sh`）と、実際の静的解析・パース処理を担うインラインPythonスクリプトで構成されます。

* **ステップ1: 事前チェックとクラスパス解決**
  * `target/classes` の存在確認を行い、Mavenからビルド依存関係（クラスパス）を取得する。
* **ステップ2: Javaバイトコード解析（jdeps）**
  * クラスファイル群を対象に `jdeps` を実行し、Spring関連の参照を抽出する。
* **ステップ3: XML設定ファイル解析（Python DOM）**
  * `src/main/resources` 配下のXMLをパースし、Bean定義のクラス名やネームスペースを抽出する。
* **ステップ4: JSON出力**
  * 抽出結果を重複排除・ソートし、指定フォーマットでJSONファイルに書き出す。

---

## 2. 各モジュールの内部ロジック詳細

### 2.1 クラスパス解決ロジック
* **目的**: 解析対象のクラスファイルが外部参照している依存ライブラリ（Spring Framework本体や関連ライブラリ）のクラスパスを正確に取得し、`jdeps` の解析精度を高める。
* **処理アルゴリズム**:
  1. シェル上で `mvn dependency:build-classpath` コマンドを実行する。
  2. Maven特有の出力ログ（`[INFO]` プレフィックス等）を `grep -v` で除外する。
  3. 取得したクラスパス文字列をPython側に引数として渡し、`jdeps` の `-cp` オプションへ動的にバインドする。

### 2.2 Javaバイトコード解析・抽出ロジック (`jdeps`)
* **目的**: コンパイル済みの `.class` ファイル群から、Spring FrameworkおよびJakarta/javaxアノテーションへの依存関係を漏れなく拾い上げる。
* **処理アルゴリズム**:
  1. `subprocess` モジュールを使用し、コマンド `jdeps -R -v -cp [CLASSPATH] target/classes` を非同期実行する。
  2. 標準出力（`stdout`）の各行を走査し、正規表現 `r'(org\.springframework|javax\.annotation|jakarta\.annotation)'` にマッチする行をフィルタリングする。
  3. マッチした行を空白文字で分割し、トークン単位でキーワード（`org.springframework`, `javax.annotation`, `jakarta.annotation`）が含まれているものをPythonの `set`（集合）に格納することで、自動的に重複を排除する。

### 2.3 XML設定ファイル解析・DOM走査ロジック
* **目的**: Javaコードから直接参照されない、XML設定ファイル（Bean定義やネームスペース）で利用されているSpringコンポーネントやスキーマを特定する。
* **処理アルゴリズム**:
  1. `glob.glob` を用いて `src/main/resources` 配下のすべての `.xml` ファイルを再帰的に探索する。
  2. 各ファイルを `xml.etree.ElementTree.parse()` にてDOMツリーとして読み込む。
  3. `root.iter()` によりツリー内の全要素（Element）を走査する：
     * 要素の属性に `class` が存在し、かつその値に `org.springframework` が含まれている場合、Beanクラス名として抽出する。
     * 各属性の値（`elem.attrib.values()`）を走査し、`springframework.org` を含むURL（スキーマ定義等）を抽出する。
     * ルート要素のタグ名（`root.tag`）に `springframework.org` が含まれる場合、ネームスペース定義として抽出する。

### 2.4 統合・正規化・JSON出力ロジック
* **目的**: 抽出されたJava依存関係とXML設定のデータを構造化し、バージョン差分比較に適したクリーンなJSONファイルとして永続化する。
* **処理アルゴリズム**:
  1. 収集したそれぞれの `set` データを `sorted()` 関数によりアルファベット順にソートし、リストに変換する。
  2. メタデータ（生成日時 `generated_at` 等）とともに辞書型データ構造（Dictionary）に統合する。
  3. `json.dump` を用いてインデント付き（`indent=2`）、UTF-8エンコーディング、日本語文字化け防止（`ensure_ascii=False`）の条件でファイルに書き出す。

---

## 3. エラーハンドリング仕様
* **ビルド未完了時**: `target/classes` ディレクトリが存在しない場合、標準エラー出力にエラーメッセージを出力し、即座に終了コード `1` でシェルスクリプトを中断する。
* **XMLパースエラー時**: 構文エラー等でパースに失敗するXMLファイルが存在する場合、`try-except` ブロックで例外を捕捉し、該当ファイルをスキップして他のファイルの解析処理を継続する（可用性の確保）。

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

# 1. jdeps execution logic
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

# 2. XML DOM parsing logic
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

# 3. Normalization and JSON output logic
data = {
    "metadata": {"generated_at": datetime.utcnow().isoformat() + "Z"},
    "java_dependencies": sorted(list(java_deps)),
    "xml_configurations": sorted(list(xml_configs))
}

with open(output_file, 'w', encoding='utf-8') as f:
    json.dump(data, f, indent=2, ensure_ascii=False)

print(f"Inventory generated successfully: {output_file}")
EOF