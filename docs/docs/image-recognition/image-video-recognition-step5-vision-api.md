---
sidebar_position: 6
title: 【画像認識ハンズオン】Step 5
---

# Step 5 詳細手順：Google の認識 API と比べる

[ハンズオン計画](./image-video-recognition-google-cloud-handson.md) の Step 5 を、普段 Python や Google Cloud を使わない人でも進められるように詳しく書いた手順書です。[Step 4 詳細手順](./image-video-recognition-step4-cloud-storage-api.md)（Step 4）までが終わっていることが前提です。

## 0. この手順書について

### このステップでやること

ここまでは、自分で YOLO を動かして人物を検出してきました。Google Cloud には、画像を渡すだけで人物などを検出してくれる **Vision API** があります。Step 3 で精度を確かめたのと**同じ10枚のフレーム**を Vision API にかけ、YOLO と結果を並べて比べます。

```mermaid
flowchart LR
  IMG["out_check/frame…_original.jpg<br>（Step 3 で取り出した10枚）"] --> V["Vision API<br>物体検出"]
  V --> J["out_vision/vision_results.json<br>API の結果"]
  J --> C["compare_vision.py"]
  CK["out_check/check.csv<br>（Step 3 の YOLO の結果）"] --> C
  C --> R["out_vision/compare.csv<br>out_vision/frame…_vision.jpg"]
```

> **Video Intelligence API ではなく Vision API を使う理由**
> このステップは、はじめ動画をまるごと渡せる **Video Intelligence API** で計画していました。ところが、ハンズオンのプロジェクトで呼ぶと `403 … API is not visible to project …`（`SERVICE_NOT_VISIBLE`）で拒否されました。課金先のプロジェクト（2-1）を正しくしても同じで、**このプロジェクトで使える API の一覧に、Video Intelligence API が出てきませんでした**（`gcloud services list --available` で確かめられる）。Google 側でこのプロジェクトに提供されていないため、設定では直せません。そこで、このプロジェクトで使えることを確かめた Vision API に切り替えています。
>
> 「有効にできた」ことと「使える」ことは別です。新しい API を使う前に、次のコマンドで、使える API の一覧に入っているかを確かめておくと安心です。
>
> ```bash
> gcloud services list --available --filter="config.name=vision.googleapis.com" --format="value(config.name)"
> ```

### かかる時間

| 作業 | 目安 |
|---|---|
| 準備（第2章。課金先のプロジェクトをそろえる設定を含む） | 1時間 |
| プログラムの作成（第3章） | 20分 |
| API で処理する（第4章） | 5分 |
| 結果を比べて表にまとめる（第5章） | 1時間 |

### 前提

- Step 4 が終わっていること（Step 4 の 2-4 で作ったログイン情報〔ADC〕を使います）
- Step 3 の `check_frames.py` を、今の `sample.mp4` で実行して、`out_check/` に `check.csv` と `frame…_original.jpg` があること。Step 3 の 6-4 で、`actual`（実際の人数）などを書き込んでいれば、なおよい
- ターミナルを開いたら、最初に `cd ~/dev/image-recognition-handson` と `source cloud-env.sh` を実行すること（Step 4 の 2-3）。2-1 で direnv を設定したあとは、`source` はせず、`cd` するだけで読み込む

### 注意：画像が国外で処理されることがある

Vision API には東京のリージョンが無く、画像は国外で処理されることがあります。

- このステップでは、公開されているサンプル動画（OpenCV の `vtest.avi` を変換したもの）から取り出した画像だけを使います
- 自分や同僚を録画した動画の画像は、API にかけません（計画の第3章 3-1・3-3）

### 費用について

Vision API は、**画像1枚・機能1つごとに課金**されます（このステップでは「物体検出」の機能だけを使います）。毎月一定の枚数までは無料で、このステップの10枚は無料の範囲に収まる見込みです。料金は変わるので、公式の料金ページで確認してください。

このステップのプログラムは、API の結果をファイル（`out_vision/vision_results.json`）に保存し、2回目からは API を呼ばずにそのファイルを使えるようにしています。**API を呼ぶのは最初の1回だけ**にします。

### このステップの作り方と、その理由

| 作り方 | 理由 |
|---|---|
| Step 3 の `check_frames.py` が取り出した**同じ10枚**を使う | 同じ画像を見比べることで、どちらが見落とし・誤検出をしたかを、目で確かめられます。動画をアップロードし直す必要もありません |
| API の結果をファイルに保存し、2回目からは API を呼ばない | 画像の枚数で課金されるためです。比べ方を変えて何度も試せます |
| API の枠を画像に描いて保存する | Step 3 の `frame…_conf0.4.jpg`（YOLO）と並べて見られます |
| ライブラリは `--dev` で入れる | 比べるのは手元だけです。Step 6 で VM に載せる Docker イメージには入れません |

### 進め方

Step 4 と同じく、操作は CLI（コマンド）で行い、コンソール（ブラウザの画面）で変化を確かめます。コマンドの前にある **「コンソールで確かめる（実行の前と後）」** の囲みの画面を先に開いて今の状態を見ておき、コマンドを実行したら画面を再読み込みして、何が変わったかを見比べます。画面の上部で、ハンズオンのプロジェクトが選ばれていることを毎回確かめます（Step 4 の 0「進め方」）。

## 1. Google の画像・動画の認識 API

| API | できること | このステップ |
|---|---|---|
| Vision API | 画像（1枚）の物体検出（`Person` を返す）、顔の検出、文字の読み取りなど | 物体検出を使う |
| Video Intelligence API | 動画の人物検出と追跡、顔の検出、物体の追跡など | このプロジェクトでは使えなかった（0 の囲み） |

どちらの API も、顔の**検出**（どこに顔があるか）まではしますが、**本人の特定**（誰の顔か）はしません。本人の特定は、計画の第6章（追加課題）の内容です。

自分で動かす YOLO と、Vision API の違いは、次のとおりです。

| | 自分で動かす YOLO | Vision API |
|---|---|---|
| どこで動くか | 自分の PC や VM | Google のサーバー（国外のことがある） |
| 準備 | Python・ライブラリ・モデル・VM の用意が必要 | API を有効にして、呼ぶだけ |
| 処理の中身 | 自分で選べる・変えられる（モデル、しきい値、追跡の方法） | 選べない（Google が決めたモデル） |
| 動画の扱い | フレームごとに検出し、追跡（ID）もできる | 画像1枚ずつ。追跡はしない |
| 結果の使い方 | 線を越えた人数などを、その場で自由に計算できる | 結果を受け取ってから、自分で計算する |
| 費用 | PC は無料。VM は動かしている時間で課金 | 画像の枚数で課金 |

## 2. 準備する

### 2-1. Python が API を呼ぶプロジェクトをそろえる（direnv）

このステップで初めて、Python のプログラムから「リソースを持たない種類」の API を呼びます。そのとき、**どのプロジェクトの利用として数えられるか**が、ここまでとは違う決まり方をします。先にそれを理解して、間違ったプロジェクトで呼ばないように設定しておきます。

#### なぜ必要か：課金先のプロジェクト

Google Cloud の API を呼ぶと、Google は次の2つを決めます。

1. **誰が呼んだか**：自分の Google アカウント、またはサービスアカウント
2. **どのプロジェクトの利用として数えるか**：料金・利用の上限・API が有効かどうかを、どのプロジェクトで判断するか

サービスアカウントは1つのプロジェクトに属しているので、2つ目は自然に決まります。ところが、**人のアカウントはプロジェクトに属していません。** 同じアカウントで、いくつものプロジェクトに入れるからです。そこで、ローカルの Python が使うログイン情報（ADC。Step 4 の 2-4 で作ったもの）には、「この人の呼び出しは、このプロジェクトの利用として数える」という**課金先のプロジェクト（quota project）**が記録されています。

さらに、API には2つの種類があります。

| 種類 | 例 | どのプロジェクトの利用として数えるか |
|---|---|---|
| リソースを操作する API | Cloud Storage（バケット）、Firestore、Cloud Run | **操作するリソースがあるプロジェクト**。迷わない |
| リソースを持たない API | Vision、Video Intelligence、翻訳など | 操作するリソースが無いので、**呼んだ人のログイン情報に記録された課金先** |

Step 4 で使ったのは前者だけでした（`gcloud` のコマンドと ID トークンで動かしたので、ADC の課金先も使っていません）。このステップの Vision API は後者なので、ADC の課金先がそのまま使われます。

#### 何が起きるか：別の作業の設定が残っている

ADC は、PC の中のすべての作業で共有される**1つのファイル**（`~/.config/gcloud/application_default_credentials.json`）です。別のプロジェクトの作業で ADC を作り直したり、課金先を変えたりすると、その設定がこのハンズオンにも残ります。また、`gcloud config set project`（gcloud のコマンドのプロジェクト）と ADC の課金先は**別の設定**で、片方を変えてももう片方は変わりません。

次の3つが重なると、API を間違ったプロジェクトとして呼んでしまいます。

1. ローカルで、人のアカウントのログイン情報（ADC）を使っている
2. リソースを持たない種類の API を呼んでいる
3. ADC の課金先が、今作業しているプロジェクトと違う

すると、別のプロジェクトでその API を有効にしていないため、たとえば次のようなエラーになります。

```text
google.api_core.exceptions.PermissionDenied: 403 Cloud Vision API has not been used in project 別のプロジェクトのID before or it is disabled. …
```

エラーに出てくるプロジェクト ID が、ハンズオンのプロジェクトと違うのが見分けるポイントです（このハンズオンを作ったときは、Video Intelligence API で同じことが起き、別のプロジェクトの ID が出てきました）。

今の状態は、次の2つを見比べて確かめられます。

```bash
gcloud config get-value project
grep quota_project_id ~/.config/gcloud/application_default_credentials.json
```

1つ目が gcloud のコマンドのプロジェクト、2つ目が ADC の課金先です。違っていたら、上のエラーが起きます。

#### 対処の考え方：フォルダごとに上書きする

ADC のファイルを書き換えると、別のプロジェクトの作業に影響します。そこで、ファイルは変えずに、**このハンズオンのフォルダで作業するときだけ**、環境変数で上書きします。

| 環境変数 | 意味 |
|---|---|
| `GOOGLE_CLOUD_PROJECT` | Python のライブラリが使う、既定のプロジェクト |
| `GOOGLE_CLOUD_QUOTA_PROJECT` | ADC の課金先を、このプロジェクトに上書きする |

この2つを `cloud-env.sh` に書き足し、さらに **direnv** というツールで、フォルダに入ったら自動で読み込むようにします。

| direnv を使うと | 意味 |
|---|---|
| `cd ~/dev/image-recognition-handson` で、`cloud-env.sh` の値が自動で入る | `source cloud-env.sh` を忘れて、`$PROJECT_ID` が空のままコマンドを打つことが無くなる |
| フォルダから出ると、値が自動で消える | 別のプロジェクトのフォルダで作業するときに、このハンズオンの値が混ざらない。**フォルダを替えるだけで、プロジェクトを切り替えられる** |
| VS Code のターミナルでも同じように動く | どこからターミナルを開いても、同じ状態になる |

#### ① cloud-env.sh に書き足す

```bash
cd ~/dev/image-recognition-handson
cat >> cloud-env.sh <<'EOF'
# Python のライブラリ（ADC）が、このプロジェクトとして API を呼ぶようにする（Step 5 で追加）
export GOOGLE_CLOUD_PROJECT=$PROJECT_ID
export GOOGLE_CLOUD_QUOTA_PROJECT=$PROJECT_ID
EOF
```

書き足すのは1回だけです。`cloud-env.sh` の中で `PROJECT_ID` より後に書かれている必要がありますが、末尾に足すので問題ありません。

#### ② direnv を入れる

```bash
sudo apt update
sudo apt install -y direnv
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
```

3行目は、「`cd` するたびに direnv が働く」ように、ターミナルの起動時の設定（`~/.bashrc`）に書き足すものです。**書き足したら、ターミナルを閉じて開き直します。**

#### ③ フォルダに `.envrc` を作り、読み込みを許可する

direnv は、フォルダの中の `.envrc` というファイルを読み込みます。`.envrc` から `cloud-env.sh` を読み込むように書きます。

```bash
cd ~/dev/image-recognition-handson
cat > .envrc <<'EOF'
# このフォルダに入ると、direnv が自動で読み込む
source_env cloud-env.sh
EOF
direnv allow
```

- `source_env cloud-env.sh` は、`source cloud-env.sh` と同じく `cloud-env.sh` を読み込みます。加えて、あとで `cloud-env.sh` を書き換えたときに、direnv が自動で読み込み直します
- `direnv allow` は、「このフォルダの `.envrc` を自動で動かしてよい」という許可です。direnv は、許可していない `.envrc` を動かしません。よそから持ってきたフォルダに `.envrc` が入っていても、勝手にコマンドが動かないようにするためです。**`.envrc` を書き換えたときは、もう一度 `direnv allow` が必要です**

#### ④ 切り替わることを確かめる

**まず、ターミナルを閉じて、新しく開き直します。** 開き直したら、`source cloud-env.sh` は実行しません。

> **なぜ開き直すのか**
> direnv がフォルダを出たときに消すのは、**direnv 自身が入れた値だけ**です。それより前に、手で `source cloud-env.sh` を実行して入れた値は、「direnv が動く前からあった値」として扱われ、フォルダを出ても消えません（ターミナルを閉じるまで残ります）。Step 4 からずっと同じターミナルで `source cloud-env.sh` をしてきた場合は、そのままでは値が消えないので、開き直して手で入れた値を一度なくします。

新しいターミナルで、フォルダに入る前の値を確かめます。

```bash
echo "[$GOOGLE_CLOUD_QUOTA_PROJECT]"
```

ふつうは `[]` のように、中が空で表示されます。`~/.bashrc` などで、別のプロジェクトのために `GOOGLE_CLOUD_QUOTA_PROJECT` を設定している場合は、その値が表示されます。どちらの場合も、**表示された値を覚えておきます**。フォルダを出たときに、この値に戻ることを確かめます。

> **環境変数と ADC のファイルは別のもの**
> 別のプロジェクトの課金先は、ふつうは環境変数ではなく、**ADC のファイル**（`~/.config/gcloud/application_default_credentials.json` の `quota_project_id`）に記録されています。`GOOGLE_CLOUD_QUOTA_PROJECT` は、そのファイルの値を**一時的に上書きするだけ**で、ファイルは書き換えません。環境変数が消えれば、ADC のファイルの値がそのまま使われる状態に戻ります。

フォルダに入って、値が入ることを確かめます。

```bash
cd ~/dev/image-recognition-handson
echo "[$GOOGLE_CLOUD_QUOTA_PROJECT] [$API_URL]"
```

フォルダに入ったときに、`direnv: loading …/.envrc` と `direnv: export +API_URL +BUCKET +GOOGLE_CLOUD_PROJECT …` のような表示が出て、2行目の `echo` でハンズオンのプロジェクト ID と API の URL が表示されれば成功です。読み込みのときに `cloud-env.sh` の中の `gcloud` のコマンド（API の URL を調べる）が動くので、1〜2秒かかります。

フォルダの外に出て、値が消えることを確かめます。

```bash
cd ~
echo "[$GOOGLE_CLOUD_QUOTA_PROJECT]"
```

フォルダを出たときに `direnv: unloading` と表示され、フォルダに入る前に覚えておいた値（ふつうは `[]`）に戻っていれば成功です。

**これからは、`cd ~/dev/image-recognition-handson` するだけで準備ができます。手で `source cloud-env.sh` を実行するのはやめます。** 手で読み込んだ値は direnv の管理の外になり、フォルダを出ても消えなくなるためです。この先の手順に `source cloud-env.sh` が出てきたら、代わりにフォルダに入り直します（`cd ~` のあと `cd ~/dev/image-recognition-handson`）。

#### さらに進めるなら：複数のプロジェクトを並行するときのやり方

| やり方 | 内容 |
|---|---|
| フォルダごとの設定ファイル＋direnv | このステップで行ったもの。手軽で、まずはこれで十分 |
| gcloud の設定を名前付きで分ける | `gcloud config configurations create 名前` で、プロジェクト・アカウント・リージョンの組をいくつも持ち、切り替える。gcloud のコマンドのほうの取り違えを防ぐ |
| プログラムの中で明示する | ライブラリにプロジェクトや課金先を直接渡し、暗黙の設定に頼らない |
| DevContainer ごとに完全に分ける | gcloud の設定フォルダ（`CLOUDSDK_CONFIG`）ごと分けると、ログイン情報も ADC も混ざらない |
| クラウドではサービスアカウントで動かす | Step 6 の VM のように、動く場所に付けたアカウントを使えば、課金先はそのアカウントのプロジェクトに決まる |

### 2-2. Vision API を有効にする

> **コンソールで確かめる（実行の前と後）**
> 画面：「API とサービス」→「有効な API とサービス」
> - **前**：一覧に「Cloud Vision API」が無い
> - **後**：「Cloud Vision API」が加わっている。クリックすると「指標」の画面が開く（4-1 で使う）

```bash
cd ~/dev/image-recognition-handson
gcloud services list --available --filter="config.name=vision.googleapis.com" --format="value(config.name)"
gcloud services enable vision.googleapis.com
```

1行目で `vision.googleapis.com` と表示されれば、このプロジェクトで使える API です（0 の囲み）。何も表示されない場合は、Video Intelligence API と同じく、このプロジェクトでは使えません。

### 2-3. ライブラリを入れる

```bash
uv add --dev google-cloud-vision
```

`--dev` は「開発のときだけ使う」という指定です。Step 6 の Docker イメージは `uv sync --no-dev` で作るので、このライブラリはイメージに入りません。

API を呼ぶときは、Step 4 の 2-4 で作ったログイン情報（ADC）が使われ、課金先は 2-1 で設定したとおり、ハンズオンのプロジェクトになります。

> **Video Intelligence API で進めていた場合**
> 前の版の手順書で `google-cloud-videointelligence` を入れていたら、使わないので外します。`compare_vi.py` と `out_vi/` も、作っていれば削除して構いません。
>
> ```bash
> uv remove --dev google-cloud-videointelligence
> ```

### 2-4. 比べるフレームを用意する

Step 3 の `check_frames.py` を、今の `sample.mp4` で実行していなければ、実行しておきます（実行済みなら不要です）。

```bash
uv run python check_frames.py --source sample.mp4
ls out_check/*_original.jpg
```

`out_check/` に、取り出した10枚の元の画像（`frame…_original.jpg`）と、YOLO が検出した人数の表（`check.csv`）があれば準備完了です。Vision API には、この元の画像を渡します。

## 3. compare_vision.py を作る

VS Code で `compare_vision.py` を作り、次の内容を保存します（`code compare_vision.py` で開けます）。

```python
"""Vision API で人物を検出し、YOLO（Step 3 の check_frames.py）の結果と同じフレームで比べる。"""
import argparse
import csv
import json
from pathlib import Path

import cv2
from google.cloud import vision


def detect_people(client: vision.ImageAnnotatorClient, image_path: Path) -> list[dict]:
    """画像1枚を Vision API の物体検出にかけ、人物（Person）の枠と信頼度を返す。"""
    request = vision.AnnotateImageRequest(
        image=vision.Image(content=image_path.read_bytes()),
        features=[vision.Feature(type_=vision.Feature.Type.OBJECT_LOCALIZATION, max_results=50)],
    )
    response = client.batch_annotate_images(requests=[request]).responses[0]
    if response.error.message:
        raise SystemExit(f"Vision API のエラー（{image_path.name}）: {response.error.message}")

    people = []
    for obj in response.localized_object_annotations:
        if obj.name != "Person":  # 人物以外（車・木など）は使わない
            continue
        xs = [v.x for v in obj.bounding_poly.normalized_vertices]  # 位置は 0〜1 の割合で返ってくる
        ys = [v.y for v in obj.bounding_poly.normalized_vertices]
        box = [round(v, 4) for v in (min(xs), min(ys), max(xs), max(ys))]  # 左・上・右・下
        people.append({"score": round(obj.score, 3), "box": box})
    return people


def iou(a: list[float], b: list[float]) -> float:
    """2つの枠の重なり具合（0〜1）。1 なら完全に同じ枠、0 なら重なっていない。"""
    width = max(0.0, min(a[2], b[2]) - max(a[0], b[0]))
    height = max(0.0, min(a[3], b[3]) - max(a[1], b[1]))
    overlap = width * height
    union = (a[2] - a[0]) * (a[3] - a[1]) + (b[2] - b[0]) * (b[3] - b[1]) - overlap
    return overlap / union if union else 0.0


def remove_duplicates(people: list[dict], threshold: float = 0.9) -> list[dict]:
    """ほぼ同じ位置の枠が重なって返ってきたら、信頼度の高いほうだけを残す。"""
    kept: list[dict] = []
    for person in sorted(people, key=lambda p: p["score"], reverse=True):
        if all(iou(person["box"], k["box"]) < threshold for k in kept):
            kept.append(person)
    return kept


def main() -> None:
    parser = argparse.ArgumentParser(description="Vision API と YOLO の人物検出を、同じフレームで比べる")
    parser.add_argument("--check", default="out_check/check.csv", help="Step 3 の check_frames.py が作った表")
    parser.add_argument("--images", default="out_check", help="check_frames.py が保存した画像のフォルダ")
    parser.add_argument("--out-dir", default="out_vision", help="結果の保存先フォルダ")
    parser.add_argument("--from-json", help="前に保存した結果（vision_results.json）を使う。API は呼ばない")
    args = parser.parse_args()

    out_dir = Path(args.out_dir)
    out_dir.mkdir(parents=True, exist_ok=True)
    with open(args.check, encoding="utf-8-sig", errors="replace") as f:
        check_rows = list(csv.DictReader(f))

    # ① API を呼ぶ（または、前に保存した結果を読む）
    if args.from_json:
        results = json.loads(Path(args.from_json).read_text(encoding="utf-8"))
    else:
        client = vision.ImageAnnotatorClient()
        results = {}
        for row in check_rows:
            image_path = Path(args.images) / f"frame{int(row['frame']):05d}_original.jpg"
            results[row["frame"]] = detect_people(client, image_path)
        results_path = out_dir / "vision_results.json"
        results_path.write_text(json.dumps(results, ensure_ascii=False), encoding="utf-8")
        print(f"Vision API を {len(results)} 回呼びました（画像 {len(results)} 枚）")
        print(f"保存しました: {results_path}（次からは --from-json {results_path} で、API を呼ばずに使えます）")

    # ② フレームごとに YOLO（conf 0.4）と人数を比べ、Vision API の枠を画像に描く
    #    Vision API は同じ人に同じ枠を2つ返すことがあるので、重なった枠は1つにしてから数える
    rows = []
    print("フレーム    秒  YOLO(conf0.4)  Vision API  （重複を除く前）")
    for row in check_rows:
        raw = results.get(row["frame"], [])
        people = remove_duplicates(raw)
        image = cv2.imread(str(Path(args.images) / f"frame{int(row['frame']):05d}_original.jpg"))
        if image is not None:
            height, width = image.shape[:2]
            for person in people:  # 割合をピクセルに直して描く
                left, top, right, bottom = person["box"]
                cv2.rectangle(image, (int(left * width), int(top * height)),
                              (int(right * width), int(bottom * height)), (0, 128, 255), 2)
                cv2.putText(image, f"{person['score']:.2f}", (int(left * width), max(int(top * height) - 5, 12)),
                            cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 128, 255), 1)
            cv2.putText(image, f"Vision API: {len(people)}", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 128, 255), 2)
            cv2.imwrite(str(out_dir / f"frame{int(row['frame']):05d}_vision.jpg"), image)
        yolo = row.get("detected_conf0.4", "")
        rows.append([row["frame"], row["seconds"], yolo, len(people), len(raw), row.get("actual", "")])
        print(f"{row['frame']:>6}  {row['seconds']:>5}  {yolo:>13}  {len(people):>10}  （{len(raw)}）")

    with open(out_dir / "compare.csv", "w", newline="", encoding="utf-8-sig") as f:
        writer = csv.writer(f)
        writer.writerow(["frame", "seconds", "yolo_conf0.4", "vision_api", "vision_api_raw", "actual"])
        writer.writerows(rows)
    print(f"保存しました: {out_dir}（compare.csv と、Vision API の枠を描いた画像 {len(rows)} 枚）")


if __name__ == "__main__":
    main()
```

### プログラムの読み方

| 部分 | していること |
|---|---|
| `detect_people()` | 画像1枚を Vision API に送り、物体検出（`OBJECT_LOCALIZATION`）の結果を受け取る。見つかったもののうち、名前が `Person` のものだけを残す |
| `max_results=50` | 1枚から返してもらう物体の数の上限。初期値のままだと、人が多い画像で一部しか返ってこないことがあるため、多めにしている |
| `normalized_vertices` | 枠の位置。画像の幅と高さに対する割合（0〜1）で返ってくる。描くときにピクセルに直す |
| `iou()` | 2つの枠がどれくらい重なっているか（0〜1）を計算する。重なった部分の面積 ÷ 2つを合わせた面積。1 なら完全に同じ枠 |
| `remove_duplicates()` | 重なり具合が 0.9 以上の枠は「同じ人に2つ付いた枠」とみなし、信頼度の高いほうだけを残す（5-3 の囲み） |
| `main()` の ① | API を呼ぶ（初期値）か、前に保存した結果を読む（`--from-json`）。API を呼んだときは、API の結果を**そのまま**（重複を除く前のまま）`vision_results.json` に保存する |
| `main()` の ② | `check.csv` のフレームごとに、重複を除いてから人数を数え、YOLO と並べて表示する。かっこの中は重複を除く前の数。Vision API の枠（オレンジ）を描いた画像と `compare.csv` を保存する |

#### 主なオプション

| オプション | 初期値 | 意味 |
|---|---|---|
| `--check` | `out_check/check.csv` | Step 3 の表 |
| `--images` | `out_check` | Step 3 が保存した元の画像のフォルダ |
| `--out-dir` | `out_vision` | 結果の保存先 |
| `--from-json` | なし | 前に保存した API の結果（`out_vision/vision_results.json`）を使う。API は呼ばない |

このプログラムは、念のため手元で、Vision API の代わりに決まった結果を返す偽物の部品を使って動かし、表示・`compare.csv`・画像の保存・`--from-json` の流れが動くことを確かめてあります。本物の Vision API の結果は、第4章で初めて得られます。

## 4. 実行する

### 4-1. API で処理する（最初の1回だけ）

> **コンソールで確かめる（実行の前と後）**
> 画面：「API とサービス」→「有効な API とサービス」→「Cloud Vision API」→「指標」
> - **前**：リクエストの数のグラフが 0 のまま（まだ一度も呼んでいない）
> - **後**：グラフに、いま呼んだ分（10件）が加わり、エラーの割合が 0% になっている。反映まで数分かかることがあるので、数分おいて再読み込みする
> - **呼んだ回数（画像の枚数）がそのまま料金につながります**。2回目からは 4-2 のとおり API を呼ばないようにします

```bash
cd ~/dev/image-recognition-handson
echo "[$GOOGLE_CLOUD_QUOTA_PROJECT]"
time uv run python compare_vision.py
```

1行目の `echo` で、ハンズオンのプロジェクト ID が表示されることを確かめてから実行します（2-1）。2026年12月に試したときは、次のように表示されました（Vision API の結果は、時期によって少し変わることがあります）。

```text
Vision API を 10 回呼びました（画像 10 枚）
保存しました: out_vision/vision_results.json（次からは --from-json out_vision/vision_results.json で、API を呼ばずに使えます）
フレーム    秒  YOLO(conf0.4)  Vision API  （重複を除く前）
     0    0.0              3           3  （5）
    79    7.9              6           5  （7）
   159   15.9              6           5  （6）
   238   23.8              7           6  （9）
   318   31.8              5           5  （7）
   397   39.7              3           3  （3）
   477   47.7              3           3  （6）
   556   55.6              6           4  （7）
   636   63.6              6           5  （8）
   715   71.5              8           6  （9）
保存しました: out_vision（compare.csv と、Vision API の枠を描いた画像 10 枚）
```

かっこの中が、Vision API が返した `Person` の枠の数そのもの、その左が重複を除いた人数です。この差については 5-3 で説明します。

最後に表示される `real` が、10枚を API に送って結果を受け取るまでの時間です。メモしておきます（第5章の表で使います）。

> **コンソールで確かめる（翌日以降）**
> 画面：「お支払い」→「レポート」
> - サービスを「Cloud Vision API」に絞ると、この API にかかった料金が見られる（無料枠の範囲なら 0 円と表示される）

### 4-2. 2回目からは API を呼ばない

比べ方を変えて実行し直すときは、保存した結果を使います。料金はかかりません。

```bash
uv run python compare_vision.py --from-json out_vision/vision_results.json
```

Step 3 の 6-4 で `check.csv` に `actual`（実際の人数）を書き込んだあとに実行すると、`compare.csv` にもその人数が入ります。

## 5. 結果を比べる

### 5-1. 同じフレームの画像を並べて見る

```bash
explorer.exe .
```

同じフレーム番号の、次の2枚を並べて見ます。

| ファイル | 中身 |
|---|---|
| `out_check/frame00159_conf0.4.jpg` | YOLO（conf 0.4）の検出結果（青い枠） |
| `out_vision/frame00159_vision.jpg` | Vision API の検出結果（オレンジの枠と、その信頼度） |

Step 3 の 6-4 で確かめた「柱の陰に半分隠れた人」「遠くの小さい人」を、Vision API は見つけたかを確かめます。

### 5-2. フレームごとの人数を比べる

`out_vision/compare.csv` を Excel で開くと、フレームごとに次の列が並んでいます。

| 列 | 中身 |
|---|---|
| `yolo_conf0.4` | YOLO（conf 0.4）が検出した人数 |
| `vision_api` | Vision API が検出した人数（重複を除いたもの） |
| `vision_api_raw` | Vision API が返した `Person` の枠の数そのもの（重複を除く前） |
| `actual` | Step 3 で目で数えた実際の人数（書き込んでいれば） |

フレームごとに、見落とし（実際の人数より少ない）と誤検出（人でないものの枠がある）を、画像を見ながら数えます。

### 5-3. API の結果をそのまま数えてはいけない理由

4-1 の結果では、多くのフレームで「重複を除く前」の数が、実際に写っている人より多くなっています。`out_vision/vision_results.json` を開くと、その理由が分かります。

```text
{"score": 0.724, "box": [0.8281, 0.416, 0.8906, 0.5625]}
{"score": 0.705, "box": [0.3262, 0.3828, 0.3672, 0.5391]}
{"score": 0.696, "box": [0.3262, 0.3828, 0.3672, 0.5391]}   ← 2行目と同じ位置
{"score": 0.688, "box": [0.8281, 0.416, 0.8906, 0.5625]}    ← 1行目と同じ位置
{"score": 0.528, "box": [0.6445, 0.2695, 0.6875, 0.4043]}
```

これは 0 番目のフレームの結果です。Vision API は、**同じ人に、まったく同じ位置の `Person` の枠を2つ**返すことがあります（信頼度だけが少し違う）。画像に描くと2つの枠がぴったり重なり、1つにしか見えません。そのまま数えると、1人を2人と数えてしまいます。

このハンズオンを作ったときに試すと、10フレームのうち9フレームで、このような重複がありました。そこで `compare_vision.py` は、重なり具合（`iou()`）が 0.9 以上の枠を1つにまとめてから数えています。重なった枠のうち信頼度の高いほうを残すこの処理は、物体検出でよく使われる考え方（NMS：Non-Maximum Suppression）を簡単にしたものです。YOLO も、結果を返す前に内部で同じような処理をしています。

ここから分かるのは、**API の結果も、そのまま信じずに中身を確かめる**ことの大切さです。画像に枠を描いて目で見比べる、数と枠が合っているかを確かめる、といった確認をしないと、「Vision API のほうが多く見つけた」と誤った結論を出してしまいます。

> **前の版の `compare_vision.py` を使っていた場合**
> 重複を除く処理が入っていない版で実行していた場合は、プログラムを上の版に置き換えて、次のコマンドで数え直します。保存した結果を使うので、API は呼ばず、料金もかかりません。
>
> ```bash
> uv run python compare_vision.py --from-json out_vision/vision_results.json
> ```

### 5-4. 比べた結果を表にまとめる

| 項目 | 自分で動かす YOLO | Vision API |
|---|---|---|
| 10フレームで検出した人数の合計 | （`compare.csv` の `yolo_conf0.4` の合計） | （`compare.csv` の `vision_api` の合計） |
| 10フレームの見落としの合計 | （Step 3 の 6-6） | |
| 10フレームの誤検出の合計 | （Step 3 の 6-6） | |
| 10枚の処理時間 | （参考：Step 2 の 6-3 の処理 FPS から計算） | （4-1 の `real`） |
| 10枚の料金 | ローカル PC なら無料。VM の料金は Step 6・7 で計算 | （公式の料金表から計算し、翌日以降に「お支払い」→「レポート」で実際の金額と比べる） |
| 追跡（同じ人に同じ ID） | できる | できない（画像1枚ずつ） |
| 線を越えた人数などの独自の処理 | Step 3 のように自由に作れる | 結果を受け取ってから自分で作る |
| 準備の手間 | 環境・モデル・VM の管理が必要 | API を呼ぶだけ |
| 画像を処理する場所 | 自分の PC・東京の VM | 国外のことがある |

最後に、次の2つを自分の言葉でまとめます。

- 精度・速さ・費用・手間・データの置き場所・追跡の要否を考えると、**どちらを選ぶか**、またそれはどんな場合か
- 例：「人が写った社内の映像を国外に出せないなら YOLO」「動画で人を追跡したいなら YOLO」「まずは手間をかけず、写真の人数を数えたいなら API」

## 6. うまくいかないとき

| 症状 | 原因と対処 |
|---|---|
| `403 … Cloud Vision API has not been used in project ハンズオンのプロジェクトID before or it is disabled`（`SERVICE_DISABLED`） | 2-2 で Vision API を有効にしていない、または有効にした直後。`gcloud services enable vision.googleapis.com` を実行して、数分待つ |
| 上と同じエラーで、プロジェクト ID が**別のプロジェクト**になっている、または `quota project` についての警告やエラー | ADC の課金先が、別のプロジェクトのままになっている。2-1 の設定をして、`echo $GOOGLE_CLOUD_QUOTA_PROJECT` でハンズオンのプロジェクト ID が表示されることを確かめてから、やり直す |
| `403 … API is not visible to project …`（`SERVICE_NOT_VISIBLE`） | その API が、このプロジェクトに提供されていない（0 の囲み）。設定では直せない。`gcloud services list --available` の一覧に入っているかを確かめる |
| フォルダを出ても `GOOGLE_CLOUD_QUOTA_PROJECT` などが消えない（`direnv: unloading` が表示されても値が残る） | そのターミナルで、手で `source cloud-env.sh` を実行している。手で入れた値は direnv が消さない。ターミナルを閉じて開き直し、`source` はせずに `cd` だけで読み込む（2-1 の④） |
| フォルダに入っても `direnv: loading …` が表示されない | 2-1 の②で `~/.bashrc` に書き足したあと、ターミナルを開き直していない。または、書き足した行が間違っている（`tail -1 ~/.bashrc` で確かめる） |
| `direnv: error … .envrc is blocked. Run 'direnv allow' to approve its content` | `.envrc` を作った・書き換えたあと、許可していない。中身を確かめてから `direnv allow` を実行する |
| `Could not automatically determine credentials` | ログイン情報（ADC）が無い。Step 4 の 2-4 の `gcloud auth application-default login` をやり直す |
| `FileNotFoundError: out_check/check.csv` や `frame…_original.jpg` が無い | Step 3 の `check_frames.py` を実行していない。2-4 を実行する |
| `Vision API のエラー（frame…_original.jpg）: …` | Vision API がその画像を処理できなかった。表示されたメッセージを確かめる。画像が壊れている場合は、2-4 の `check_frames.py` をやり直す |
| 画像の枠の数より、表示された人数のほうが多い | 同じ位置の枠が2つ重なって描かれている。重複を除く処理（`remove_duplicates()`）が入った版の `compare_vision.py` で、`--from-json` を付けて数え直す（5-3） |
| Vision API の人数がすべて 0 | `out_vision/vision_results.json` を開き、各フレームに `"score"` と `"box"` が入っているかを確かめる。空（`[]`）なら、その画像に Vision API が人物を見つけられなかった |

## 7. 完了条件

- [ ] フォルダに入ると `GOOGLE_CLOUD_QUOTA_PROJECT` などが自動で入り、出ると元の値に戻ることを確かめた（2-1）
- [ ] 「課金先のプロジェクト」が何のためにあり、なぜ Step 5 で初めて問題になるかを説明できる
- [ ] Vision API で、10枚の画像の人物検出ができた（`out_vision/vision_results.json` がある）
- [ ] 同じフレームの YOLO と Vision API の画像を並べて、違いを確かめた
- [ ] 5-4 の表を埋め、「どちらを選ぶか」を自分の言葉で説明できる
- [ ] Vision API が同じ人に2つの枠を返すことがあり、重複を除いてから数える理由を説明できる（5-3）
- [ ] 国外で処理されることがある API に、自分や同僚を録画した画像を渡していない
- [ ] コンソールの「指標」で、API を呼んだ回数を確かめた（翌日以降に「レポート」で料金も確かめる）

## 8. このあとの Step とのつながり

Step 5 が終わった時点で、プロジェクトのフォルダには次のファイルが増えています。

```text
~/dev/image-recognition-handson/
├── .envrc              ← フォルダに入ったら cloud-env.sh を読み込む（direnv）
├── cloud-env.sh        ← 課金先のプロジェクトの2行を書き足した
├── compare_vision.py   ← Vision API と比べる
├── out_vision/         ← 結果（Git には入らない）
│   ├── vision_results.json
│   ├── compare.csv
│   └── frame…_vision.jpg
└── （Step 1〜4 のファイル）
```

`out_vision/` は `.gitignore` に入っていないので、記録の対象から外します。

```bash
echo "out_vision/" >> .gitignore
git add .gitignore .envrc cloud-env.sh compare_vision.py pyproject.toml uv.lock
git commit -m "Step 5: Vision API と比べる"
```

`.envrc` と `cloud-env.sh` には秘密の値（パスワードや ID トークン）は入っていないので、Git に記録して構いません。

| Step 5 で分かったこと | 使う Step | 使い方 |
|---|---|---|
| API の処理時間・料金 | Step 6・7 | 自分の VM（CPU・GPU）で処理したときの時間・料金と比べる |
| API の精度 | Step 7 | GPU で大きなモデルを動かすと、どこまで API に近づくかを考える材料にする |
| データの置き場所の違い | 計画の第6章 | 顔などの個人を特定できる情報を扱うときの判断の材料にする |
| direnv（`.envrc`） | Step 6〜8 | `cd` するだけで `cloud-env.sh` が読み込まれる。Step 6 で `cloud-env.sh` に `IMAGE` を書き足したときも、自動で読み込み直される |
| 課金先のプロジェクトの考え方 | 業務 | 複数のプロジェクトを並行するときに、取り違えを防ぐ（2-1 の「さらに進めるなら」） |
| 「使える API の一覧」の確かめ方 | 業務 | 新しい API を使う前に、`gcloud services list --available` でプロジェクトに提供されているかを確かめる |

次は Step 6「AI の処理を Compute Engine 上で実行する」に進みます。
