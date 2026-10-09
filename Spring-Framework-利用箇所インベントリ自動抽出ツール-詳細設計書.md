```markdown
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

## 2. 各モジュールの実装仕様

### 2.1 Java依存関係抽出処理
* **コマンド**: `jdeps -cp [CLASSPATH] -R -v target/classes`
* **フィルタリング正規表現**: `(org\.springframework|javax\.annotation|jakarta\.annotation)`
* **抽出データ**: 参照元から呼び出されているSpring関連のパッケージ・クラスの完全修飾名。

### 2.2 XML解析処理
* **対象ファイル**: `src/main/resources/**/*.xml`
* **走査対象属性・タグ**:
  * `<bean class="...">` の `class` 属性値。
  * `xmlns` または `xsi:schemaLocation` 内のURL（`springframework.org` を含むもの）。
  * ルートタグ名。

---

## 3. エラーハンドリング仕様
* **ビルド未完了時**: `target/classes` が存在しない場合、エラーメッセージを出力して終了コード `1` で即時終了する。
* **XMLパースエラー時**: 不正なフォーマットのXMLファイルが存在する場合、例外をキャッチして当該ファイルをスキップし、処理を継続する。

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

# 1. jdeps execution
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

# 2. XML parsing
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

```

```