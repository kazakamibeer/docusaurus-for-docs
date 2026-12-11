---
sidebar_position: 7
title: 【画像認識ハンズオン】Step 6
---
# Step 6 詳細手順：AI の処理を Compute Engine 上で実行する

[ハンズオン計画](./image-video-recognition-google-cloud-handson.md) の Step 6 を、普段 Python や Google Cloud を使わない人でも進められるように詳しく書いた手順書です。[Step 4 詳細手順](./image-video-recognition-step4-cloud-storage-api.md)（Step 4）までが終わっていることが前提です（Step 5 は終わっていなくても進められます）。

## 0. この手順書について

### このステップで作るもの

ここまでローカル PC（WSL）で動かしてきた認識処理（`video.py`）を **Docker イメージ**にまとめ、Google Cloud の仮想マシン（**Compute Engine の VM**）で動かします。VM は、Cloud Storage から動画を取ってきて認識し、結果を Cloud Storage に保存して、まとめを Step 4 の API に送ります。

```mermaid
flowchart LR
  subgraph PC["ローカル PC（WSL）"]
    SRC["video.py・run_job.py<br>Dockerfile など"]
  end
  SRC -- "gcloud builds submit" --> CB["Cloud Build<br>イメージを作る"]
  CB --> AR[("Artifact Registry<br>worker:cpu")]
  subgraph VM["Compute Engine の VM（CPU）"]
    D["コンテナ<br>run_job.py"]
  end
  AR -- "docker run" --> D
  GCS[("Cloud Storage")] -- "① 動画を取る" --> D
  D -- "③ 結果を保存" --> GCS
  D -- "④ まとめを送る" --> API["Cloud Run<br>recognition-api"] --> FS[("Firestore")]
```

`run_job.py` の ② で、Step 2 と同じ `video.py` を使って認識します。

### かかる時間

| 作業 | 目安 |
|---|---|
| プログラムと Dockerfile の作成（第2〜3章） | 30分 |
| ローカルでイメージを試す（第4章） | 30分（初回はイメージの作成に10分ほど） |
| クラウドでイメージを作る（第5章） | 20分 |
| VM を作って動かす（第6〜7章） | 1時間 |

### 前提

- Step 4 が終わっていて、バケット・API（`recognition-api`）・`cloud_client.py` があること
- プロジェクトのフォルダの一番上に、Step 1 でダウンロードした `yolo11n.pt` があること
- Step 5 の 2-1 で direnv を設定していること。ターミナルを開いたら、`cd ~/dev/image-recognition-handson` でフォルダに入るだけで `cloud-env.sh` が読み込まれる（手で `source cloud-env.sh` はしない）

### 費用について

VM は、**動かしている時間で課金**されます。このステップで使う `e2-standard-4`（CPU 4つ・メモリ 16GB）は、動かしたままにすると1か月で数千円以上になります。**使い終わったら、すぐに削除します**（第8章）。停止しただけでは、ディスクの料金がかかり続けます。

VM の料金がかかるのは、**第7章の 7-1 で VM を作ってから、第8章で削除するまで**の間だけです。第2〜6章（プログラム・Dockerfile・イメージ・サービスアカウントの準備）では、VM の料金はかかりません。そこで、次のように進めます。

- **第7章と第8章は、同じ日に続けて行います。** 第6章までを先に済ませておき、時間を取れる日に、VM を作る → 動かして時間を測る → 削除する、までを一気に行います
- 第7章の途中で作業を中断するときは、VM を削除してから終えます（第8章のコマンド）。VM は 7-1 のコマンドですぐに作り直せるので、削除して困ることはありません
- その日の終わりに、コンソールの「Compute Engine」→「VM インスタンス」と「ディスク」に、何も残っていないことを確かめます

Artifact Registry のイメージや Cloud Storage のファイルにも、置いておくぶんの料金がかかりますが、このハンズオンの量ならわずかです。これらは Step 8 でまとめて削除します。

### このステップの作り方と、その理由

| 作り方 | 理由 |
|---|---|
| ローカルと同じ `uv.lock`・`.python-version` でイメージを作る | ローカルと全く同じ版の Python・ライブラリ（CPU 版の PyTorch を含む）が入ります。「ローカルでは動いたのに、クラウドでは動かない」を防ぎます |
| AI モデル（`yolo11n.pt`）とフォントをイメージに含める | 実行のたびにダウンロードしなくて済みます。インターネットにつながらない場所でも動きます |
| Ultralytics の利用状況の送信を、イメージの中でも止めておく | ローカル（Step 1）と同じ設定にするためです |
| 管理者（root）ではない利用者で動かす | 万一プログラムが乗っ取られても、できることを減らすためです |
| クラウドに送る前に、**WSL の Docker でイメージを試す** | クラウドで失敗するより、早く・安く直せます |
| イメージは Cloud Build で作る | 数GB ある重いイメージを、自分の PC からアップロードせずに済みます |
| VM には、必要な権限だけを持つ**専用のサービスアカウント**を付ける | このバケットの読み書き、この API の呼び出し、このイメージの取得だけができるようにします |
| 鍵ファイルを使わない | VM の中のプログラムは、VM に付けたアカウントで Google Cloud を使います |
| VM の OS は Container-Optimized OS にする | Docker が最初から入っていて、コンテナを動かすためだけの小さく安全な OS です |

### 進め方

Step 4 と同じく、操作は CLI（コマンド）で行い、コンソール（ブラウザの画面）で変化を確かめます。コマンドの前にある **「コンソールで確かめる（実行の前と後）」** の囲みの画面を先に開いて今の状態を見ておき、コマンドを実行したら画面を再読み込みして、何が変わったかを見比べます。画面の上部で、ハンズオンのプロジェクトが選ばれていることを毎回確かめます（Step 4 の 0「進め方」）。

## 1. 用語

| 用語 | 意味 |
|---|---|
| Docker イメージ | プログラム・ライブラリ・設定を1つにまとめたもの。どこでも同じように動く |
| コンテナ | イメージを動かしている状態のもの |
| Dockerfile | イメージの作り方を書いたファイル |
| Artifact Registry | Google Cloud の、Docker イメージの置き場 |
| Cloud Build | Google Cloud の、イメージを作るサービス |
| VM（仮想マシン） | クラウドの上に作るコンピュータ。Compute Engine で作る |
| Container-Optimized OS | Google が用意した、コンテナを動かすための OS |
| タグ | イメージに付ける名前の一部（`worker:cpu` の `cpu`）。Step 7 では `worker:gpu` を作る |

## 2. VM で動かすプログラムを作る

### 2-1. run_job.py を作る

ローカル（WSL）の `~/dev/image-recognition-handson` フォルダ（プロジェクトの一番上。`video.py` と同じ場所）に `run_job.py` を作ります（`code run_job.py` で開けます）。作るのはローカルで、3-1 の Dockerfile によってイメージに詰め込まれ、VM まで運ばれて、VM のコンテナの中で動きます。VM の中でファイルを作る必要はありません。

`run_job.py` は、次の4つを順に行います。

```python
"""Cloud Storage の動画を認識し、結果を Cloud Storage と API に送る（VM のコンテナの中で実行）。"""
import os
import sys
from pathlib import Path

from google.cloud import storage

from cloud_client import send_summary
from video import make_video_id, run


def main() -> None:
    if len(sys.argv) != 2 or not sys.argv[1].startswith("gs://"):
        raise SystemExit("使い方: run_job.py gs://バケット名/input/動画.mp4")
    bucket_name, blob_name = sys.argv[1].removeprefix("gs://").split("/", 1)
    bucket = storage.Client().bucket(bucket_name)

    # ① Cloud Storage から動画を取ってくる
    work = Path("/tmp/work")
    work.mkdir(parents=True, exist_ok=True)
    local_video = work / Path(blob_name).name
    bucket.blob(blob_name).download_to_filename(str(local_video))
    print(f"動画を取得しました: {sys.argv[1]}")

    # ② Step 2 と同じ video.py で認識する（画面表示なし）
    out_dir = work / "out"
    summary_path = run(str(local_video), out_dir)
    print("認識が終わりました")

    # ③ 結果のファイルを Cloud Storage に保存する
    prefix = f"output/{make_video_id(str(local_video))}"
    for name in ("output.mp4", "detections.jsonl", "summary.json"):
        bucket.blob(f"{prefix}/{name}").upload_from_filename(str(out_dir / name))
    print(f"結果を保存しました: gs://{bucket_name}/{prefix}/")

    # ④ まとめを API に送り、Firestore に保存してもらう
    send_summary(os.environ["API_URL"], summary_path)


if __name__ == "__main__":
    main()
```

| 部分 | していること |
|---|---|
| ① | `gs://バケット名/input/動画.mp4` の形で指定された動画を、Cloud Storage からコンテナの中（`/tmp/work`）にダウンロードする |
| ② | Step 2 の `video.py` の `run()` で認識する。画面表示はしない |
| ③ | 結果の3つのファイルを、Cloud Storage の `output/動画のID/` に保存する。Step 4 の 3-3 と同じ置き方 |
| ④ | Step 4 の `cloud_client.py` で、まとめを API に送る。ID トークンは、VM に付けたアカウントで取る |

`video.py` と `cloud_client.py` は書き換えずに、そのまま使います。

### 2-2. VM の中で使うライブラリ

Step 4 の 6-1 で `google-cloud-storage`・`google-auth`・`requests` を本体のプロジェクトに追加しているので、追加の作業はありません。`pyproject.toml` に入っていることを確かめます。

```bash
grep -E "google-cloud-storage|google-auth|requests" pyproject.toml
```

## 3. Dockerfile を書く

### 3-1. Dockerfile

ローカル（WSL）の `~/dev/image-recognition-handson` フォルダ（プロジェクトの一番上。`run_job.py` と同じ場所）に `Dockerfile` を作ります（`code Dockerfile` で開けます）。

> **`api/Dockerfile` とは別のもの**
> Step 4 で作った `api/Dockerfile` は、Cloud Run の API 用のイメージの作り方です。ここで作るのは、VM で動かす認識処理用のイメージの作り方で、**プロジェクトの一番上**に置きます。`api/` フォルダの中に作らないように注意します。2つのイメージは、中身も動く場所も別々です（3-2 で、このイメージには `api/` を入れないように設定します）。

```dockerfile
FROM python:3.13-slim

# uv（ローカルと同じ版）
COPY --from=ghcr.io/astral-sh/uv:0.13.7 /uv /bin/uv

# OpenCV が使うライブラリ
RUN apt-get update \
    && apt-get install -y --no-install-recommends libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
ENV UV_LINK_MODE=copy UV_COMPILE_BYTECODE=1 UV_PYTHON_DOWNLOADS=never UV_NO_CACHE=1

# ライブラリは uv.lock に書かれた版どおりに入れる（開発用の pytest などは入れない）
COPY pyproject.toml uv.lock .python-version ./
RUN uv sync --frozen --no-dev --no-install-project

# プログラムと AI モデル（モデルはイメージに含め、実行のたびにダウンロードしない）
COPY video.py cloud_client.py run_job.py yolo11n.pt ./

# 管理者ではない利用者で動かす
RUN useradd --create-home appuser
USER appuser
ENV PATH="/app/.venv/bin:$PATH"

# Ultralytics の初期設定：利用状況の送信を止め、枠のラベルを描くフォントを用意しておく
RUN python -c "from ultralytics import settings; settings.update({'sync': False}); from ultralytics.utils.checks import check_font; check_font('Arial.ttf')"

ENTRYPOINT ["python", "run_job.py"]
```

| 行 | 意味 |
|---|---|
| `FROM python:3.13-slim` | Python 3.13 の入った小さな Linux（Debian）から始める。`.python-version` と同じ版 |
| `COPY --from=ghcr.io/astral-sh/uv:0.13.7 ...` | uv を入れる。ローカルの `uv --version` と同じ版にする |
| `apt-get install ... libgl1 libglib2.0-0` | OpenCV が使う部品。Step 1 の 1-2 で WSL に入れたものと同じ |
| `ENV ... UV_PYTHON_DOWNLOADS=never UV_NO_CACHE=1` | uv の設定。Python はイメージに入っているものを使い、ダウンロードしたファイルの控えをイメージに残さない（残すと約1.5GB 大きくなる） |
| `uv sync --frozen --no-dev --no-install-project` | `uv.lock` に書かれた版どおりにライブラリを入れる。CPU 版の PyTorch も、Step 1 の設定どおりに入る。開発用（pytest・Vision API のライブラリ）は入れない |
| `COPY video.py cloud_client.py run_job.py yolo11n.pt ./` | 必要なプログラムとモデルだけを入れる。Step 3・5 のプログラムは入れない |
| `useradd` ・ `USER appuser` | 管理者ではない利用者で動かす |
| `RUN python -c "..."` | Ultralytics の利用状況の送信を止め、枠のラベルを描くフォント（`Arial.ttf`）を先にダウンロードしておく |
| `ENTRYPOINT ["python", "run_job.py"]` | コンテナを動かすと、`run_job.py` が動く。`docker run` の最後に書いた値（`gs://...`）が、そのまま `run_job.py` に渡る（下の「`ENTRYPOINT` と `docker run` の引数」で詳しく説明） |

#### `ENTRYPOINT` と `docker run` の引数

`ENTRYPOINT` は、「このイメージからコンテナを起動したら実行するコマンド」です。`WORKDIR /app` により `/app` フォルダで動き、`ENV PATH=...` により `python` は `uv sync` で作った仮想環境の Python になります。

7-4 で VM の中で実行するコマンドは、次の形です。

```bash
docker run --rm \
  -e API_URL=https://recognition-api-xxxxx.asia-northeast1.run.app \
  asia-northeast1-docker.pkg.dev/プロジェクトID/recognition/worker:cpu \
  gs://プロジェクトID-recognition-data/input/vm-test.mp4
```

このコマンドは、**イメージ名を境に**、前と後ろで役割が分かれます。

| 位置 | 書いたもの | 誰が使うか | 意味 |
|---|---|---|---|
| イメージ名より前 | `--rm` | Docker | 終わったらコンテナを消す |
| イメージ名より前 | `-e API_URL=…` | Docker → コンテナの中の環境変数になる | `run_job.py` の中で `os.environ["API_URL"]` として読める |
| イメージ名 | `…/worker:cpu` | Docker | どのイメージを起動するか |
| **イメージ名より後ろ** | `gs://…/vm-test.mp4` | **`ENTRYPOINT` の後ろに付け足される** | `run_job.py` への引数 |

その結果、コンテナの中では次のコマンドが実行されます。ローカルで `uv run python run_job.py gs://…` と打つのと同じことが、コンテナの中で起きています。

```text
python run_job.py gs://プロジェクトID-recognition-data/input/vm-test.mp4
```

Python では、コマンドに付けた引数は `sys.argv` という一覧に入ります。

| `sys.argv` の位置 | 中身 |
|---|---|
| `sys.argv[0]` | `run_job.py`（プログラム自身の名前） |
| `sys.argv[1]` | `gs://…/input/vm-test.mp4`（`docker run` のイメージ名より後ろに書いた値） |

`run_job.py` の最初の部分は、これを確かめています。

```python
if len(sys.argv) != 2 or not sys.argv[1].startswith("gs://"):
    raise SystemExit("使い方: run_job.py gs://バケット名/input/動画.mp4")
bucket_name, blob_name = sys.argv[1].removeprefix("gs://").split("/", 1)
```

- 引数が1つでない、または `gs://` で始まらないときは、使い方を表示して止まります
- `gs://バケット名/input/vm-test.mp4` を、バケット名（`プロジェクトID-recognition-data`）と、その中の場所（`input/vm-test.mp4`）に分けて、ダウンロードに使います

**Docker のオプションは、必ずイメージ名より前に書きます。** 次のように `-e` をイメージ名より後ろに書くと、`-e API_URL=https://…` まで `run_job.py` への引数として渡されます。引数が3つになるので、`run_job.py` は「使い方」を表示して止まります。

```bash
# 誤り：-e がイメージ名より後ろにある
docker run --rm …/worker:cpu -e API_URL=https://… gs://…/vm-test.mp4
```

##### 起動するコマンドを差し替える：`--entrypoint`

4-3（手元で試す手順）では、`--entrypoint` で `ENTRYPOINT` そのものを差し替えます。

```bash
docker run --rm --network none … --entrypoint python \
  recognition-worker:cpu video.py --source /data/sample.mp4 --out-dir /data/out
```

コンテナの中では、次のコマンドが実行されます。`--entrypoint python` で先頭が `python` に置き換わり、イメージ名より後ろの `video.py --source …` が引数として付きます。`run_job.py` は Cloud Storage が無いと動かないので、同じイメージの中の `video.py` だけを直接動かすために、この方法を使います。

```text
python video.py --source /data/sample.mp4 --out-dir /data/out
```

##### `[ ]` の書き方と、Step 4 の API の Dockerfile との違い

`ENTRYPOINT ["python", "run_job.py"]` のように `[ ]` で書く形（exec 形式）では、シェルを通さずにプログラムを直接起動します。そのため、引数はそのまま渡ります。一方、`$PORT` のような環境変数は、この形では展開されません。

Step 4 の API の Dockerfile が `CMD ["sh", "-c", "uvicorn … --port ${PORT:-8080}"]` と、わざわざ `sh -c` を挟んでいるのはこのためです。Cloud Run が渡す `PORT` の値を、シェルに展開させる必要があります。

### 3-2. イメージに入れないファイルを決める

イメージを作るときには、プロジェクトのフォルダの中身が Docker（ローカル）や Cloud Build（クラウド）に送られます。人が写った動画や、大きな仮想環境（`.venv`）を送らないように、送らないファイルを2つのファイルに書きます。

| ファイル | 使われる場面 |
|---|---|
| `.dockerignore` | ローカルの `docker build`（第4章） |
| `.gcloudignore` | クラウドの `gcloud builds submit`（第5章） |

`.dockerignore` を次の内容で作ります。ローカル（WSL）の `~/dev/image-recognition-handson` フォルダ（プロジェクトの一番上。`run_job.py` と同じ場所）に `.dockerignore` を作ります（`code .dockerignore` で開けます）。

```text
# 仮想環境・Git の記録・API（別のイメージ）
.venv/
.git/
api/
__pycache__/
.pytest_cache/

# 動画・画像・結果（人が写るため、アップロードしない）
*.mp4
*.avi
*.mov
*.jpg
*.png
*.csv
out/
out_*/

# 使わないモデル（yolo11n.pt はイメージに含めるので書かない）
yolo11n-pose.pt
yolo11s.pt

# 秘密情報
.env
```

同じ内容で `.gcloudignore` を作ります。次のコマンドで作れます。

```bash
cp .dockerignore .gcloudignore
```

> **`.gcloudignore` は必ず作る**
> `.gcloudignore` が無いと、`gcloud` は代わりに `.gitignore` を使います。`.gitignore` には Step 1 で `*.pt` を書いたので、`yolo11n.pt` が送られず、イメージを作るときに `yolo11n.pt` が見つからずに失敗します。

## 4. ローカルの WSL でイメージを試す

クラウドに送る前に、WSL の Docker でイメージを作って試します。WSL に Docker が入っていない場合は、この章を飛ばして第5章に進んでも構いません（クラウドで失敗したときに、原因を探しにくくなります）。

### 4-1. Docker が使えるかを確かめる

```bash
docker version --format '{{.Server.Version}}'
```

版（例：`29.5.3`）が表示されれば使えます。`permission denied` になる場合は、自分のアカウントが `docker` グループに入っていません。`sudo usermod -aG docker $USER` を実行し、Ubuntu のターミナルを開き直します（PowerShell で `wsl --shutdown` を実行してから開き直すと確実です）。

### 4-2. イメージを作る

```bash
time docker build -t recognition-worker:cpu .
docker images recognition-worker:cpu
```

2026年11月に試したときは、約1分15秒でイメージができました（ライブラリのダウンロードを含む。2回目からは、変更の無い部分が使い回されるので速くなります）。

```text
IMAGE                    ID             DISK USAGE   CONTENT SIZE   EXTRA
recognition-worker:cpu   615079929c24       2.71GB          607MB
```

`DISK USAGE`（2.71GB）が手元のディスクで使う大きさ、`CONTENT SIZE`（607MB）が圧縮した大きさです。ほとんどが PyTorch と OpenCV です。

> **イメージが 4GB 以上になったら**
> Dockerfile の `ENV` の行に `UV_NO_CACHE=1` が入っているかを確かめます。これが無いと、uv がダウンロードしたファイルの控え（約1.5GB）が、イメージの中に残ってしまいます。

### 4-3. コンテナの中で video.py を動かす

`run_job.py` は Cloud Storage を使うので、ローカルではそのまま動かせません。代わりに、同じイメージの中で `video.py` だけを動かし、認識処理が動くことを確かめます。

```bash
mkdir -p out_docker
time docker run --rm --network none \
  -v "$PWD/sample.mp4:/data/sample.mp4:ro" \
  -v "$PWD/out_docker:/data/out" \
  --entrypoint python \
  recognition-worker:cpu video.py --source /data/sample.mp4 --out-dir /data/out
```

| オプション | 意味 |
|---|---|
| `--rm` | 終わったらコンテナを消す |
| `--network none` | インターネットにつながない状態で動かす。モデルやフォントのダウンロードが要らないことを確かめるため |
| `-v 手元のパス:コンテナの中のパス` | 手元のファイル・フォルダを、コンテナの中から使えるようにする（`:ro` は読むだけ） |
| `--entrypoint python ... video.py ...` | `run_job.py` の代わりに、`video.py` を動かす |

```text
保存しました: /data/out/summary.json

real	0m32.353s
```

インターネットにつながない状態でも、約30秒で処理が終わりました。モデルとフォントがイメージに入っているので、ダウンロードは要りません。

`out_docker/` に、Step 2 と同じ3つのファイルができます。`out_docker/summary.json` の `person_tracks` の数を、ローカルの `out/summary.json` と比べます。

```bash
uv run python -c "import json; print(len(json.load(open('out/summary.json'))['person_tracks']), len(json.load(open('out_docker/summary.json'))['person_tracks']))"
```

```text
31 31
```

ローカルとコンテナで、同じ31の ID が記録されました。同じ版の Python・ライブラリ・モデルを使っているので、同じ結果になります。

### 4-4. コンテナの中の設定を確かめる

```bash
docker run --rm --entrypoint sh recognition-worker:cpu -c 'whoami; ls ~/.config/Ultralytics; grep -o "\"sync\": [a-z]*" ~/.config/Ultralytics/settings.json'
```

```text
appuser
Arial.ttf
settings.json
"sync": false
```

| 表示 | 意味 |
|---|---|
| `appuser` | 管理者ではない利用者で動いている |
| `Arial.ttf` | 枠のラベルを描くフォントが、イメージに入っている |
| `"sync": false` | Ultralytics の利用状況の送信が止まっている |

試し終わったら、`out_docker/` は削除して構いません（`rm -r out_docker`）。

## 5. クラウドでイメージを作る

### 5-1. イメージの置き場を作る

> **コンソールで確かめる（実行の前と後）**
> 画面：「Artifact Registry」→「リポジトリ」
> - **前**：Step 4 で自動で作られた `cloud-run-source-deploy` だけがある
> - **後**：`recognition` が加わっている。開くと、まだ中は空

```bash
gcloud artifacts repositories create recognition \
  --repository-format=docker \
  --location=$REGION \
  --description="認識処理のイメージ"
```

### 5-2. Cloud Build でイメージを作る

> **コンソールで確かめる（実行の前と後）**
> 画面1：「Cloud Build」→「履歴」
> - **前**：Step 4 の API のビルドが1件だけある
> - **後**：新しいビルドが加わり、実行中の間は進み具合が、終わると「成功」が表示される。開くと、Dockerfile の1行ずつ（`apt-get`・`uv sync` など）の実行のログと、それぞれにかかった時間が見られ、どこに時間がかかったかが分かる。「実行の詳細」では、ビルドに使われたサービスアカウント（Step 4 の 2-6 で権限を付けたもの）が確かめられる
>
> 画面2：「Artifact Registry」→「リポジトリ」→ `recognition`
> - **前**：空
> - **後**：`worker` ができ、開くとタグ `cpu` の付いたイメージがあり、大きさ（圧縮した大きさ。600MB 前後）と作成日時が表示されている

このあと何度も使う「イメージの名前」と「VM 用のサービスアカウントの名前」を、先に `cloud-env.sh` に書き足しておきます。どちらも秘密ではない値です。

```bash
cd ~/dev/image-recognition-handson
cat >> cloud-env.sh <<'EOF'
# Step 6 で追加：認識処理のイメージの名前と、VM 用のサービスアカウント
export IMAGE="${REGION}-docker.pkg.dev/${PROJECT_ID}/recognition/worker"
export WORKER_SA="recognition-worker@${PROJECT_ID}.iam.gserviceaccount.com"
EOF
direnv reload
echo $IMAGE
echo $WORKER_SA
```

- `direnv reload` は、書き換えた `cloud-env.sh` を、すぐに読み込み直す指示です（何もしなくても次のコマンドのときに読み込み直されますが、確実にするために実行します）
- 書き足すのは1回だけです。2つの `echo` で、`asia-northeast1-docker.pkg.dev/プロジェクトID/recognition/worker` と `recognition-worker@プロジェクトID.iam.gserviceaccount.com` が表示されれば成功です
- `WORKER_SA` を `cloud-env.sh` に入れておくのは、7-1 で VM を作るときに値が空のままだと、VM に既定のサービスアカウント（権限の広いもの）が付いてしまうためです

イメージを作ります。

```bash
time gcloud builds submit --tag="${IMAGE}:cpu" .
```

- プロジェクトのフォルダ（`.gcloudignore` に書いたものを除く）が Cloud Build に送られ、クラウドで `Dockerfile` のとおりにイメージが作られて、Artifact Registry に保存されます
- 初回は10〜20分ほどかかります。最後に `STATUS` が `SUCCESS` と表示されれば成功です

作ったイメージを確かめます。

```bash
gcloud artifacts docker images list ${REGION}-docker.pkg.dev/${PROJECT_ID}/recognition
```

## 6. VM の準備をする

### 6-1. VM 専用のサービスアカウントを作る

VM の中のプログラムが使うアカウントを作り、必要な権限だけを、必要な場所にだけ付けます。

> **コンソールで確かめる（実行の前と後）**
> 権限を「付けた場所」ごとに、見る画面も変わります。4つの画面を開いておきます。
>
> 画面1：「Cloud Storage」→「バケット」→ `プロジェクトID-recognition-data` →「権限」タブ
> - **前**：`recognition-worker@…` が無い
> - **後**：`recognition-worker@…` に「Storage オブジェクト ユーザー」が加わっている
>
> 画面2：「Cloud Run」→「サービス」→ `recognition-api` のチェックボックスを選ぶ →「権限」
> - **前**：`recognition-worker@…` が無い
> - **後**：`recognition-worker@…` に「Cloud Run 起動元」が加わっている
>
> 画面3：「Artifact Registry」→「リポジトリ」→ `recognition` のチェックボックスを選ぶ →「権限を表示」
> - **前**：`recognition-worker@…` が無い
> - **後**：`recognition-worker@…` に「Artifact Registry 読み取り」が加わっている
>
> 画面4：「IAM と管理」→「IAM」
> - **前**も**後**も、`recognition-worker@…` の行は**無い**（または、ロールが空）。プロジェクト全体には権限を付けていないので、**ここは変わらない**のが正しい

```bash
gcloud iam service-accounts create recognition-worker --display-name="recognition worker VM"
echo $WORKER_SA   # 5-2 で cloud-env.sh に入れた名前。空なら、フォルダに入り直す

# このバケットのファイルの読み書きだけ
gcloud storage buckets add-iam-policy-binding $BUCKET \
  --member="serviceAccount:${WORKER_SA}" --role="roles/storage.objectUser"

# この API の呼び出しだけ
gcloud run services add-iam-policy-binding recognition-api \
  --region=$REGION --member="serviceAccount:${WORKER_SA}" --role="roles/run.invoker"

# このリポジトリのイメージの取得だけ
gcloud artifacts repositories add-iam-policy-binding recognition \
  --location=$REGION --member="serviceAccount:${WORKER_SA}" --role="roles/artifactregistry.reader"
```

| 付けたロール | 付けた場所 | できること |
|---|---|---|
| Storage オブジェクト ユーザー | このバケットだけ | 動画の取得・結果の保存 |
| Cloud Run 起動元 | `recognition-api` だけ | API を呼ぶ |
| Artifact Registry 読み取り | `recognition` リポジトリだけ | イメージを取ってくる |

プロジェクト全体ではなく、使う場所にだけ権限を付けているのがポイントです。この VM からは、他のバケットのファイルを読んだり、Firestore に直接書き込んだりはできません。

### 6-2. VM で処理する動画を用意する

Step 4 でアップロードした `sample.mp4` を VM で処理すると、`output/sample/` と Firestore の `videos/sample` が上書きされ、ローカルの結果と区別できなくなります。VM 用に、名前を変えたコピーを作ります。

```bash
gcloud storage cp $BUCKET/input/sample.mp4 $BUCKET/input/vm-test.mp4
```

VM の結果は、`output/vm-test/` と Firestore の `videos/vm-test` に入ります（`video_id` はファイル名から作られます）。

## 7. VM で動かす

### 7-1. VM を作る

> **コンソールで確かめる（実行の前と後）**
> 画面：「Compute Engine」→「VM インスタンス」
> - **前**：VM が1つも無い（初めて開くときは、Compute Engine の準備に少し時間がかかることがある）
> - **後**：`recognition-cpu` が加わり、状態が緑のチェック（実行中）になっている。**この状態の間、料金がかかっている**
>   - `recognition-cpu` を開くと、マシンタイプ（`e2-standard-4`）、ゾーン、ブートディスク（Container-Optimized OS）、「API と ID の管理」のサービスアカウント（`recognition-worker@…`）が確かめられる
>   - 一覧の「接続」の列にある「SSH」を押すと、ブラウザの中で VM にログインすることもできる（7-3 の代わりに使える）

```bash
gcloud compute instances create recognition-cpu \
  --zone=${REGION}-b \
  --machine-type=e2-standard-4 \
  --image-family=cos-stable \
  --image-project=cos-cloud \
  --service-account=$WORKER_SA \
  --scopes=cloud-platform
```

| オプション | 意味 |
|---|---|
| `--zone=asia-northeast1-b` | 東京の b ゾーンに作る |
| `--machine-type=e2-standard-4` | CPU 4つ・メモリ 16GB |
| `--image-family=cos-stable` ・ `--image-project=cos-cloud` | OS は Container-Optimized OS（Docker 入り） |
| `--service-account=$WORKER_SA` | 6-1 で作った専用のアカウントを付ける。`$WORKER_SA` は `cloud-env.sh` から読み込まれる（実行の前に `echo $WORKER_SA` で、空でないことを確かめる） |
| `--scopes=cloud-platform` | 使える範囲は、アカウントに付けたロールで決める（ロールで絞っているので、ここは広くしてよい） |

### 7-2. API の URL をメモする

VM の中では `cloud-env.sh` も gcloud も使えないので、使う値を手元の WSL で表示して、メモしておきます。`API_URL` は Step 4 の 5-8 で、`IMAGE` は 5-2 で `cloud-env.sh` に保存したものです（表示されなければ、`cd ~` のあと `cd ~/dev/image-recognition-handson` でフォルダに入り直します）。

```bash
echo $API_URL
echo "${IMAGE}:cpu"
echo "${BUCKET}/input/vm-test.mp4"
```

表示された3つの値（API の URL・イメージの名前・動画の場所）を、メモ帳などにコピーしておきます。

### 7-3. VM にログインする

```bash
gcloud compute ssh recognition-cpu --zone=${REGION}-b
```

初めてのときは、SSH の鍵を作るかを聞かれます。Enter を押して進めます（パスフレーズは空のままで構いません）。行頭が `ユーザー名@recognition-cpu` に変われば、VM にログインできています。

### 7-4. VM の中でコンテナを動かす

ここからは **VM の中**で実行します。`<…>` の部分は、7-2 でメモした値に置き換えます。

> **コンソールで確かめる（実行の前と後）**
> コマンドは VM の中で実行しますが、結果は Google Cloud の各サービスに残ります。実行する前に、ブラウザで次の3つの画面を開いておきます。
>
> 画面1：「Cloud Storage」→「バケット」→ `プロジェクトID-recognition-data` →「オブジェクト」タブ →「output」
> - **前**：`sample/` だけがある
> - **後**：`vm-test/` が加わり、中に3つのファイルがある。作成日時が、VM で動かした時刻になっている
>
> 画面2：「Firestore」→「データベース」→ `(default)` →「Firestore Studio」→ `videos`
> - **前**：`sample` だけがある
> - **後**：`vm-test` が加わっている。`created_at` が VM で動かした時刻になっている
>
> 画面3：「Cloud Run」→「サービス」→ `recognition-api` →「ログ」タブ
> - **前**：Step 4 で送った `403`・`201`・`422` の行
> - **後**：VM からの `POST /summaries` が `201` として加わっている（VM のサービスアカウントの ID トークンで、認証を通った）

```bash
# Artifact Registry からイメージを取れるようにする（VM に付けたアカウントを使う）
docker-credential-gcr configure-docker --registries=asia-northeast1-docker.pkg.dev

# 動かす（1回目は、イメージのダウンロードに数分かかる）
time docker run --rm \
  -e API_URL=<API の URL> \
  <イメージの名前（…/worker:cpu）> \
  <動画の場所（gs://…/input/vm-test.mp4）>
```

次のように表示されれば成功です。

```text
動画を取得しました: gs://…/input/vm-test.mp4
認識が終わりました
結果を保存しました: gs://…/output/vm-test/
{'video_id': 'vm-test', 'tracks': 31}
```

最後に表示される `real` が、VM での処理時間です。**メモしておきます**（Step 7 で GPU と比べます）。ただし、1回目はイメージのダウンロードの時間も含まれます。処理だけの時間を測るには、同じコマンドをもう一度実行します。

終わったら、VM からログアウトします。

```bash
exit
```

### 7-5. 結果を確かめる

7-4 の「コンソールで確かめる」の3つの画面を再読み込みして、「後」のとおりに変わったことを確かめます。手元の WSL からも、コマンドで確かめられます。

```bash
gcloud storage ls $BUCKET/output/vm-test/
```

## 8. VM を削除する

処理時間をメモしたら、VM は**すぐに削除**します。Step 7 では、別の VM（GPU 付き）を作ります。

> **コンソールで確かめる（実行の前と後）**
> 画面1：「Compute Engine」→「VM インスタンス」
> - **前**：`recognition-cpu` が実行中
> - **後**：`recognition-cpu` が一覧から無くなっている（削除の途中は、状態が変わっていく様子が見える）
>
> 画面2：「Compute Engine」→「ディスク」
> - **前**：`recognition-cpu` のディスクがある
> - **後**：ディスクも無くなっている（VM と一緒に削除される）。残っていると、ディスクの料金がかかり続ける

```bash
gcloud compute instances delete recognition-cpu --zone=${REGION}-b
```

`Do you want to continue (Y/n)?` と聞かれたら `Y` を押します。VM を作り直すのは、7-1 のコマンドですぐにできます。イメージ・バケット・API は残しておきます（Step 7・8 で使う）。

## 9. ローカルとクラウドの比較

| 比較項目 | ローカル PC（WSL） | Compute Engine の VM |
|---|---|---|
| OS | Ubuntu 24.04 | Container-Optimized OS の上の、コンテナの中の Debian（`python:3.13-slim`） |
| 認識プログラム（`video.py`） | 同じ | 同じ |
| AI モデル | 同じ（`yolo11n.pt`） | 同じ（イメージに含める） |
| Python・ライブラリ | `uv.lock` どおり | 同じ `uv.lock` どおり |
| PyTorch | CPU 版 | CPU 版 |
| 画面表示 | `--show` で表示できる | なし（動画ファイルに書き出す） |
| 動画の置き場所 | 手元のファイル | Cloud Storage |
| 結果の保存先 | `out/`（必要なら手で送る） | Cloud Storage と、API 経由で Firestore |
| Google Cloud を使うときのアカウント | 自分のアカウント（ADC・ID トークン） | VM に付けたサービスアカウント |
| 費用 | 無料 | 動かしている時間で課金 |

## 10. うまくいかないとき

| 症状 | 原因と対処 |
|---|---|
| `docker build` で `yolo11n.pt: not found` | プロジェクトのフォルダに `yolo11n.pt` が無い。`uv run python main.py`（Step 1）を実行するとダウンロードされる |
| `gcloud builds submit` で `yolo11n.pt` が見つからない | `.gcloudignore` が無く、`.gitignore`（`*.pt`）が使われている。3-2 の `.gcloudignore` を作る |
| `gcloud builds submit` で `PERMISSION_DENIED` | Step 4 の 2-6（Cloud Build の権限）を確かめる |
| ビルドで `uv.lock` を読めない | Dockerfile の uv の版が、ローカルの `uv --version` より古い。同じ版にする |
| 4-3 で `Permission denied`（`/data/out` に書けない） | コンテナの中の利用者が、手元の `out_docker` に書き込めない。`chmod 777 out_docker` を実行してからやり直す |
| ビルドで `libglib2.0-0` が見つからない | Debian の新しい版で部品の名前が変わった可能性がある。`libglib2.0-0t64` に書き換えて試す |
| `gcloud compute ssh` がつながらない | 会社のネットワークや、プロジェクトのファイアウォールで SSH が止められている可能性がある。`--tunnel-through-iap` を付けて試す（IAP 用のファイアウォールの設定が必要な場合がある） |
| VM で `docker: permission denied` | `docker` の前に `sudo` を付ける。その場合は `docker-credential-gcr configure-docker ...` にも `sudo` を付けて、もう一度実行する |
| VM で `unauthorized` や `denied`（イメージを取れない） | `docker-credential-gcr configure-docker` を実行していない、または 6-1 の Artifact Registry 読み取りのロールが無い |
| `403`（`storage.objects.get` など） | 6-1 のバケットへのロールが無い、またはバケットの名前・動画の場所が違う |
| `cloud_client.py` で `403 Forbidden` | 6-1 の Cloud Run 起動元のロールが無い。付けてから1〜2分待つ |
| `KeyError: 'API_URL'` | `docker run` の `-e API_URL=...` を忘れている |
| `echo $IMAGE` や `echo $WORKER_SA` が空、または `--tag=:cpu` のようなエラー | `cloud-env.sh` が読み込まれていないか、5-2 の書き足しをしていない。`cd ~` のあと `cd ~/dev/image-recognition-handson` でフォルダに入り直し、`direnv: loading` が出るかを確かめる。出ても空なら、`cat cloud-env.sh` で `IMAGE` と `WORKER_SA` の行があるかを確かめる |
| VM に `recognition-worker` ではないサービスアカウント（`…-compute@developer.gserviceaccount.com`）が付いている | 7-1 を実行したときに `$WORKER_SA` が空だった。VM を削除し（第8章）、`echo $WORKER_SA` で名前が表示されることを確かめてから作り直す |
| VM での処理がとても遅い | `e2-standard-4` は CPU だけ。速さは Step 7 で GPU と比べる |

## 11. 完了条件

- [ ] ローカルの Docker で、イメージの中の `video.py` がインターネットなしで動いた
- [ ] Cloud Build でイメージを作り、Artifact Registry に保存した
- [ ] VM で処理した結果が、Cloud Storage の `output/vm-test/` と Firestore の `videos/vm-test` に入った
- [ ] VM での処理時間を記録した
- [ ] VM を削除した（コンソールの「VM インスタンス」と「ディスク」に残っていない）
- [ ] 6-1 の実行の前と後で、バケット・API・リポジトリの権限の画面だけが変わり、「IAM」の画面は変わらないことを確かめた

## 12. このあとの Step とのつながり

Step 6 が終わった時点で、プロジェクトのフォルダには次のファイルが増えています。

```text
~/dev/image-recognition-handson/
├── run_job.py          ← VM のコンテナの中で動くプログラム
├── Dockerfile          ← 認識処理のイメージの作り方
├── .dockerignore       ← イメージに入れないファイル（ローカル）
├── .gcloudignore       ← イメージに入れないファイル（Cloud Build）
├── out_docker/         ← ローカルのコンテナで試した結果（Git には入らない）
└── （Step 1〜5 のファイル）
```

区切りとして、Git に記録します。

```bash
git add run_job.py Dockerfile .dockerignore .gcloudignore cloud-env.sh
git commit -m "Step 6: 認識処理を Docker にして Compute Engine で動かす"
```

| Step 6 で用意したもの | 使う Step | 使い方 |
|---|---|---|
| `Dockerfile`・`.gcloudignore` | Step 7 | GPU 版の PyTorch を入れたイメージ（`worker:gpu`）を同じ方法で作る |
| VM 用のサービスアカウント | Step 7 | GPU 付きの VM にも同じアカウントを付ける |
| VM での処理時間 | Step 7 | GPU 付きの VM と比べる |
| Artifact Registry・VM 用のアカウント | Step 8 | 後片付けで削除する |

次は Step 7「GPU を使って性能を比べる（任意）」に進みます。GPU を使わない場合は、Step 8「後片付け」に進みます。
