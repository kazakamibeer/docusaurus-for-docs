---
sidebar_position: 8
title: 【画像認識ハンズオン】Step 7
---

# Step 7 詳細手順：GPU を使って性能を比べる（任意）

[ハンズオン計画](./image-video-recognition-google-cloud-handson.md) の Step 7 を、普段 Python や Google Cloud を使わない人でも進められるように詳しく書いた手順書です。[Step 6 詳細手順](./image-video-recognition-step6-compute-engine.md)（Step 6）までが終わっていることが前提です。

このステップは**任意**です。GPU を使わない場合は、Step 8「後片付け」に進みます。

## 0. この手順書について

### このステップでやること

Step 6 の VM（CPU だけ）と同じ処理を、**GPU 付きの VM** で動かし、速さと料金を比べます。

```mermaid
flowchart LR
  subgraph PC["ローカル PC（WSL）"]
    B["gpu ブランチ<br>PyTorch を GPU 版に"]
  end
  B -- "gcloud builds submit" --> AR[("Artifact Registry<br>worker:gpu")]
  subgraph VM["GPU 付きの VM（NVIDIA T4）"]
    D["コンテナ<br>run_job.py<br>（--gpus all）"]
  end
  AR --> D
  GCS[("Cloud Storage")] --> D
  D --> GCS
  D --> API["Cloud Run API"]
```

`video.py`・`run_job.py`・`Dockerfile` は変えません。変えるのは、PyTorch を GPU 版にすることと、VM に GPU を付けることだけです。

### かかる時間

| 作業 | 目安 |
|---|---|
| GPU の割り当ての申請（第2章） | 申請は10分。**承認まで数時間〜数日かかることがある** |
| GPU 版のイメージを作る（第3章） | 30〜40分（イメージが大きいため） |
| GPU 付きの VM を作って動かす（第4〜5章） | 1時間 |
| 比べて表にまとめる（第6章） | 30分 |

GPU の割り当ての承認には時間がかかることがあるので、**第2章の申請は、Step 4〜5 を進めているうちに済ませておく**と待たずに済みます。

### 前提

- Step 6 が終わっていて、イメージ（`worker:cpu`）・VM 用のサービスアカウント（`recognition-worker`）・API があること
- Step 6 で、CPU の VM での処理時間を記録していること
- プロジェクトのフォルダが Git で記録されていて、Step 6 までの変更がコミットされていること（`git status` で確かめる）。コミットは、**新しいブランチを作らず、Step 1〜6 で使ってきたブランチ**（ふだん使うブランチ。`git branch --show-current` で表示される `master` や `main`）のまま行う。3-1 で、このブランチから GPU 用の `gpu` ブランチを作る

> **先にコミットしておく理由と、`gpu` ブランチの扱い**
> 先にコミットしておくと、3-1 で `gpu` ブランチを作ったときに、作業中の変更が `gpu` に一緒に持っていかれません。`gpu` とふだん使うブランチの違いが、「PyTorch を GPU 版にした `pyproject.toml` と `uv.lock`」だけになり、何を変えたブランチかがはっきりします。
>
> `gpu` ブランチは、GPU 版のイメージを作るためだけのものです。**ふだん使うブランチに取り込み（マージ）はしません。** 取り込むと `uv.lock` が GPU 版になり、WSL で次に `uv run` したときに、数GBの GPU 版の PyTorch が入ってしまいます。あとでプログラム（`video.py` など）を直して GPU 版のイメージも作り直したいときは、逆向きに、ふだん使うブランチの変更を `gpu` に取り込みます（`git switch gpu` のあと `git merge master`。`main` の場合は `git merge main`）。
- ターミナルを開いたら、`cd ~/dev/image-recognition-handson` でフォルダに入るだけで、direnv が `cloud-env.sh` を読み込むこと（Step 5 の 2-1。手で `source cloud-env.sh` はしない）。Step 6 の 5-2 で書き足した `IMAGE` も入る

### 費用について

GPU 付きの VM は、CPU だけの VM より**1時間あたりの料金がかなり高く**なります。動かしたままにしないよう、**測り終わったらすぐに削除します**（第7章）。料金は GPU の種類・リージョンで変わるので、公式の料金ページで確認してください。

GPU 付きの VM の料金がかかるのは、**第4章の 4-3 で VM を作ってから、第7章で削除するまで**の間だけです。第2章（割り当ての申請）と第3章（GPU 版のイメージを作る）では、VM の料金はかかりません。そこで、次のように進めます。

- **第4章・第5章・第7章は、同じ日に続けて行います。** 割り当ての承認と GPU 版のイメージ（第3章）を先に済ませておき、時間を取れる日に、VM を作る → 準備する → 動かして時間を測る → 削除する、までを一気に行います
- 第6章（比べて表にまとめる）は、VM を使いません。第5章で処理時間をメモしたら、先に第7章で VM を削除し、そのあとで第6章に取り組みます
- 途中で作業を中断するときは、VM を削除してから終えます（第7章のコマンド）。4-3 のコマンドで作り直せますが、4-5・4-6（Docker と NVIDIA Container Toolkit の準備）は、作り直した VM でもう一度行う必要があります
- その日の終わりに、コンソールの「Compute Engine」→「VM インスタンス」と「ディスク」に、何も残っていないことを確かめます

GPU 版のイメージ（数GB）は、Artifact Registry に置いておくぶんの料金がかかります。CPU 版より大きいので、使い終わったら Step 8 で早めに削除します。

### このステップの作り方と、その理由

| 作り方 | 理由 |
|---|---|
| GPU 版の設定は、Git の**別のブランチ**（`gpu`）で行う | ローカルの WSL は CPU 版のまま保ちます。終わったら元のブランチに戻るだけで、CPU 版の設定に戻せます |
| GPU 版の設定にしたあと、ローカルで `uv sync`・`uv run` をしない | 実行すると、WSL にも GPU 版の PyTorch（数GB）が入ってしまいます。GPU は WSL では使いません |
| GPU は NVIDIA T4 を使う | 推論（学習済みモデルで検出すること）には十分で、GPU の中では安いほうです |
| VM の OS は、GPU のドライバ入りの Deep Learning VM のイメージにする | GPU のドライバを自分で入れる手間を減らすためです |
| VM には Step 6 と同じ専用のサービスアカウントを付ける | 新しい権限を足さずに済みます |

### 進め方

Step 4 と同じく、操作は CLI（コマンド）で行い、コンソール（ブラウザの画面）で変化を確かめます。コマンドの前にある **「コンソールで確かめる（実行の前と後）」** の囲みの画面を先に開いて今の状態を見ておき、コマンドを実行したら画面を再読み込みして、何が変わったかを見比べます。画面の上部で、ハンズオンのプロジェクトが選ばれていることを毎回確かめます（Step 4 の 0「進め方」）。GPU の割り当ての申請（2-2）だけは、コンソールで行います。

## 1. GPU を使うと何が変わるか

### 1-1. GPU とは

GPU（Graphics Processing Unit）は、同じ種類の計算を大量に同時に行うのが得意な部品です。YOLO などの AI の計算は、ほとんどが「たくさんの数の掛け算・足し算」なので、CPU より GPU のほうが何倍も速く計算できます。

### 1-2. GPU を使うために必要なもの

| 必要なもの | 用意する方法 |
|---|---|
| GPU 付きの VM | VM を作るときに GPU を付ける（4-2） |
| NVIDIA ドライバ（GPU を動かすソフト） | Deep Learning VM のイメージに入っている |
| NVIDIA Container Toolkit（コンテナから GPU を使うためのソフト） | 入っていなければ入れる（4-5） |
| GPU 版の PyTorch | GPU 版のイメージ（`worker:gpu`）に入れる（第3章）。GPU 版の PyTorch には、GPU 用の計算ライブラリ（CUDA）も含まれている |

`video.py` は書き換えません。Ultralytics は、GPU が使えるときは自動で GPU を使います。

### 1-3. GPU の候補

| GPU | マシンタイプ | 主な用途 |
|---|---|---|
| NVIDIA T4 | N1（`n1-standard-4` など）に GPU を付ける | 小規模な推論。安い。**このステップで使う** |
| NVIDIA L4 | G2（`g2-standard-4` など。GPU が最初から付いている） | 推論・動画処理。T4 より新しく速い |
| NVIDIA A100 など | A2 など | 大きなモデルの学習・推論。このハンズオンには過剰 |

使える GPU・ゾーン・料金・在庫は変わります。VM を作る時点で公式情報を確認します。

## 2. GPU の割り当てを申請する

新しいプロジェクトでは、GPU の**割り当て**（使える数の上限）が 0 になっていることが多く、そのままでは GPU 付きの VM を作れません。

### 2-1. 今の割り当てを確かめる

```bash
# 全リージョンの合計で使える GPU の数
gcloud compute project-info describe --flatten=quotas \
  --format="table(quotas.metric,quotas.limit,quotas.usage)" | grep -E "METRIC|GPUS_ALL_REGIONS"

# 東京リージョンで使える T4 の数
gcloud compute regions describe $REGION --flatten=quotas \
  --format="table(quotas.metric,quotas.limit,quotas.usage)" | grep -E "METRIC|NVIDIA_T4_GPUS"
```

`LIMIT` の列が使える数の上限、`USAGE` の列が今使っている数です。`1.0` や `0.0` の小数点は表示の形式で、「1つ」「0個」という意味です。**`GPUS_ALL_REGIONS` と `NVIDIA_T4_GPUS` の `LIMIT` がどちらも 1 以上なら、第3章に進めます。**

#### 結果の例

2026年12月に、新しいプロジェクトで試したときは、次のように表示されました。

```text
METRIC                                             LIMIT   USAGE
GPUS_ALL_REGIONS                                   0.0     0.0
```

```text
METRIC                                               LIMIT        USAGE
NVIDIA_T4_GPUS                                       1.0          0.0
PREEMPTIBLE_NVIDIA_T4_GPUS                           1.0          0.0
COMMITTED_NVIDIA_T4_GPUS                             0.0          0.0
```

| METRIC（割り当ての種類） | 意味 | この例では |
|---|---|---|
| `GPUS_ALL_REGIONS` | プロジェクト全体で使える GPU の合計（総枠） | **0**。どのリージョンでも GPU を1つも使えない |
| `NVIDIA_T4_GPUS` | 東京リージョンで、通常の VM に使える T4 の数 | 1。1つまでなら使える |
| `PREEMPTIBLE_NVIDIA_T4_GPUS` | 東京リージョンで、Spot VM（安いが、Google の都合でいつ止められてもよい VM）に使える T4 の数 | 1。このハンズオンでは使わない（測っている途中で止められると、時間を比べられないため） |
| `COMMITTED_NVIDIA_T4_GPUS` | 確約利用割引（1年・3年の利用を約束して安くする契約）に使える T4 の数 | このハンズオンでは関係ない |

GPU 付きの VM を作るには、**総枠（`GPUS_ALL_REGIONS`）と、リージョンごとの枠（`NVIDIA_T4_GPUS`）の両方**が、使う数（1）以上である必要があります。

```text
GPUS_ALL_REGIONS（全体の合計）  ≥ 1   … 0 ≥ 1 ✕
NVIDIA_T4_GPUS（東京の T4）     ≥ 1   … 1 ≥ 1 ○
```

この例では、東京の T4 の枠は 1 あるものの、総枠が 0 なので、GPU を使えません。このまま 4-3 で VM を作ると、`Quota 'GPUS_ALL_REGIONS' exceeded` のエラーになります。新しいプロジェクトでは、使いすぎや悪用を防ぐために、総枠が 0 になっていることがよくあります。

この場合は、2-2 で **`GPUS_ALL_REGIONS` だけ**を申請します。0 になっている割り当てだけを申請すればよく、すでに 1 ある `NVIDIA_T4_GPUS` の申請は要りません。

### 2-2. 引き上げを申請する（ブラウザで行う）

どちらかが 0 なら、Google Cloud Console で申請します。

1. 「IAM と管理」→「割り当てとシステム上限」を開く
2. フィルタで `GPUS_ALL_REGIONS` を探して選び、「割り当てを編集」から新しい上限を `1` にして申請する
3. 同じように、`NVIDIA_T4_GPUS`（リージョンが `asia-northeast1` のもの）を `1` にして申請する
4. 申請の理由には、「推論の性能を比べる検証のため、T4 を1つ使いたい」などと書く

申請の状況は、「IAM と管理」→「割り当てとシステム上限」の「増加リクエスト」（または「割り当て変更リクエスト」）のタブで見られます。承認されると、メールで知らせが届きます。承認後に 2-1 のコマンドをもう一度実行し、`LIMIT` が 1 になったことを確かめます。数分で承認されることもあれば、数日かかることもあります。課金の実績が少ない新しいプロジェクトでは、承認されないこともあります。その場合は、Step 6 までの結果と Step 5 の比較で、このハンズオンを終えても構いません。

## 3. GPU 版のイメージを作る

### 3-1. gpu ブランチを作る

```bash
git status            # 変更が残っていないことを確かめる（残っていればコミットする）
git switch -c gpu     # gpu ブランチを作って切り替える
```

### 3-2. PyTorch を GPU 版に戻す

Step 1 の 2-3 で `pyproject.toml` の末尾に書き足した、CPU 版の設定を消します。VS Code で `pyproject.toml` を開き、次の部分（`[[tool.uv.index]]` から `torchvision = ...` まで）を削除して保存します。

```toml
[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cpu" }]
torchvision = [{ index = "pytorch-cpu" }]
```

設定を消したら、`uv.lock` を作り直します。

```bash
uv lock
grep -A2 'name = "torch"' uv.lock | head -3
```

`uv lock` は `uv.lock` を書き換えるだけで、ライブラリは入れ直しません。`torch` の行に `+cpu` が付いていなければ、GPU 版に変わっています。

> **ここで `uv sync` や `uv run` を実行しない**
> 実行すると、WSL のプロジェクトにも GPU 版の PyTorch（数GB）が入ります。WSL では GPU を使わないので、無駄になります。3-4 で元のブランチに戻るまで、`uv` のコマンドは `uv lock` だけにします。

### 3-3. Cloud Build で GPU 版のイメージを作る

> **コンソールで確かめる（実行の前と後）**
> 画面1：「Artifact Registry」→「リポジトリ」→ `recognition` → `worker`
> - **前**：タグ `cpu` のイメージだけがある。大きさを覚えておく
> - **後**：タグ `gpu` のイメージが加わっている。大きさを比べると、`gpu` のほうが何倍も大きい（GPU 用の計算ライブラリが入っているため）
>
> 画面2：「Cloud Build」→「履歴」
> - **前**：Step 4・6 のビルドがある
> - **後**：`gpu` のビルドが加わり、「成功」になっている。開いて、`uv sync` の行にかかった時間を、Step 6 の `cpu` のビルドと比べる

```bash
echo $IMAGE   # Step 6 の 5-2 で cloud-env.sh に入れた名前。空なら、フォルダに入り直す
time gcloud builds submit --tag="${IMAGE}:gpu" --timeout=3600s .
```

- `Dockerfile` は Step 6 と同じです。`uv.lock` が GPU 版に変わったので、GPU 版の PyTorch が入ります
- GPU 版の PyTorch は大きいので、CPU 版より時間がかかります（30分ほど）。`--timeout=3600s` で、待ち時間の上限を1時間にしています
- 最後に `STATUS` が `SUCCESS` と表示されれば成功です

```bash
gcloud artifacts docker images list ${REGION}-docker.pkg.dev/${PROJECT_ID}/recognition --include-tags
```

`worker` に `cpu` と `gpu` の2つのタグがあることを確かめます。

### 3-4. 元のブランチに戻る

GPU 版の設定を `gpu` ブランチに記録してから、元のブランチに戻ります。

```bash
git add pyproject.toml uv.lock
git commit -m "Step 7: GPU 版の PyTorch でイメージを作る"
git switch -
grep -c "pytorch-cpu" pyproject.toml
```

最後のコマンドで `3` などの数字（0 以外）が表示されれば、CPU 版の設定に戻っています。

## 4. GPU 付きの VM を作る

### 4-1. T4 が使えるゾーンを確かめる

```bash
gcloud compute accelerator-types list --filter="zone~asia-northeast1 AND name~^nvidia-tesla-t4$"
```

2026年12月に試したときは、次のように表示されました。

```text
NAME             ZONE               DESCRIPTION
nvidia-tesla-t4  asia-northeast1-a  NVIDIA T4
nvidia-tesla-t4  asia-northeast1-c  NVIDIA T4
```

一覧に出たゾーン（この例では `asia-northeast1-a` か `asia-northeast1-c`）のどれかを使います。

使うゾーンは、このあとの VM を作る・ログインする・削除するコマンドで何度も使います。途中でゾーンを変えることもあるので（4-3 の「VM を作れないとき」）、`cloud-env.sh` に `GPU_ZONE` として書き足しておきます。まずは `a` ゾーンにします。

```bash
cd ~/dev/image-recognition-handson
cat >> cloud-env.sh <<'EOF'
# Step 7 で追加：GPU 付きの VM を作るゾーン（作れないときは、4-1 の一覧の別のゾーンに書き換える）
export GPU_ZONE="${REGION}-a"
EOF
direnv reload
echo $GPU_ZONE
```

`asia-northeast1-a` と表示されれば成功です。書き足すのは1回だけです。

`--filter` の書き方は、次のとおりです。

| 書き方 | 意味 |
|---|---|
| `zone~asia-northeast1` | ゾーンの名前に `asia-northeast1` を含む（`~` は正規表現での一致） |
| `name~^nvidia-tesla-t4$` | 名前が `nvidia-tesla-t4` と**ぴったり同じ**（`^` は先頭、`$` は末尾） |

> **`name=nvidia-tesla-t4` と書かない理由**
> `name=nvidia-tesla-t4` と書くと、結果は同じように表示されますが、`WARNING: --filter : operator evaluation is changing for consistency across Google APIs.` という警告が出ます。これは「gcloud の `=` の判定のしかたを、他の Google の API とそろえるために変えている途中で、この条件は今と将来で判定が変わる」という予告です。結果が変わるおそれがあるので、判定の変わらない `~`（正規表現）で書いています。
>
> また、`name:nvidia-tesla-t4`（`:` は「含む」）と書くと、仮想ワークステーション用の `nvidia-tesla-t4-vws` まで一覧に出てしまいます。

### 4-2. Deep Learning VM のイメージを選ぶ

Deep Learning VM のイメージは、GPU のドライバなどが入った VM 用の OS です。イメージの名前（ファミリー）は、新しい版が出ると変わります。作る時点のものを確かめます。

```bash
gcloud compute images list --project=deeplearning-platform-release \
  --filter="family~pytorch" --format="value(family)" | sort -u
```

2026年11月の時点では、`pytorch-2-9-cu129-ubuntu-2404-nvidia-580` を使いました。名前は、PyTorch 2.9・CUDA 12.9・Ubuntu 24.04・NVIDIA ドライバ 580 系の組み合わせを表しています。イメージに入っている PyTorch は使いません（コンテナの中の PyTorch を使います）。ドライバが入っていることが大事です。

#### 選ぶときの条件

| 条件 | 理由 |
|---|---|
| **NVIDIA ドライバが 580 系以上**（名前の最後が `nvidia-580` 以上。`nvidia-590` なども可） | 3-3 で作った GPU 版のイメージには、PyPI の PyTorch（2026年11月の時点で `torch 2.15.0`）が入っていて、これは **CUDA 13 系**を使います。CUDA 13 系を動かすには、VM のドライバが 580 系以上である必要があります。`nvidia-570` や `nvidia-550` のイメージでは、5-1 で `torch.cuda.is_available()` が `False` になるか、`CUDA driver version is insufficient` のエラーになります |
| OS が Ubuntu か Debian（名前に `ubuntu` か `debian` が入っている） | 4-5 の Docker と NVIDIA Container Toolkit の入れ方が、`apt` を使う Ubuntu・Debian 向けのためです |

名前の中の `pytorch-2-9`（イメージに入っている PyTorch の版）や `cu129`（その CUDA の版）は、コンテナの中の PyTorch とは関係ないので、気にしなくて構いません。

名前に `nvidia-…` が無いイメージを選んだ場合も、4-3 の `--metadata=install-nvidia-driver=True` で最初の起動のときにドライバが入ります。ただし、入るドライバの版はイメージによって決まるので、4-4 の `nvidia-smi` で `Driver Version` が 580 以上かを確かめます。

上の例と違うイメージを選んだときに書き換えるのは、**4-3 の `--image-family=…` の1か所だけ**です。ほかのコマンドは、そのまま使えます。

### 4-3. VM を作る

> **コンソールで確かめる（実行の前と後）**
> 画面1：「Compute Engine」→「VM インスタンス」
> - **前**：VM が1つも無い（Step 6 の `recognition-cpu` は削除済み）
> - **後**：`recognition-gpu` が加わり、実行中になっている。**この状態の間、GPU の料金がかかっている**
>   - 開くと、詳細の「GPU」の欄に `1 x NVIDIA T4`、マシンタイプに `n1-standard-4` と表示されている
>   - 「API と ID の管理」のサービスアカウントが、Step 6 と同じ `recognition-worker@…` になっている
>
> 画面2：「IAM と管理」→「割り当てとシステム上限」で `NVIDIA_T4_GPUS`（`asia-northeast1`）を探す
> - **前**：使用量が 0
> - **後**：使用量が 1 になっている

```bash
echo $GPU_ZONE   # 4-1 で cloud-env.sh に入れたゾーン。空なら、フォルダに入り直す
gcloud compute instances create recognition-gpu \
  --zone=$GPU_ZONE \
  --machine-type=n1-standard-4 \
  --accelerator=type=nvidia-tesla-t4,count=1 \
  --maintenance-policy=TERMINATE \
  --image-family=pytorch-2-9-cu129-ubuntu-2404-nvidia-580 \
  --image-project=deeplearning-platform-release \
  --metadata=install-nvidia-driver=True \
  --boot-disk-size=100GB \
  --service-account="recognition-worker@${PROJECT_ID}.iam.gserviceaccount.com" \
  --scopes=cloud-platform
```

| オプション | 意味 |
|---|---|
| `--zone=$GPU_ZONE` | 4-1 で T4 が使えたゾーン（`cloud-env.sh` の `GPU_ZONE`） |
| `--machine-type=n1-standard-4` | CPU 4つ・メモリ 15GB（T4 を付けられる N1 のマシン） |
| `--accelerator=type=nvidia-tesla-t4,count=1` | T4 を1つ付ける |
| `--maintenance-policy=TERMINATE` | GPU 付きの VM は、Google の保守のときに別のホストへ移せないので、保守のときは止める |
| `--image-family=...` ・ `--image-project=...` | 4-2 で選んだ Deep Learning VM のイメージ |
| `--metadata=install-nvidia-driver=True` | 最初の起動のときに、GPU のドライバを用意する |
| `--boot-disk-size=100GB` | GPU 版のイメージ（数GB）を置くため、ディスクを大きめにする |
| `--service-account=...` | Step 6 と同じ、VM 専用のアカウント |

#### VM を作れないとき（`ZONE_RESOURCE_POOL_EXHAUSTED`）

次のようなエラーで VM を作れないことがあります。

```text
ERROR: (gcloud.compute.instances.create) Could not fetch resource:
---
code: ZONE_RESOURCE_POOL_EXHAUSTED
…
    message: A n1-standard-4 VM instance with 1 nvidia-tesla-t4 accelerator(s) is
      currently unavailable in the asia-northeast1-a zone. …
…
message: The zone 'projects/プロジェクトID/zones/asia-northeast1-a' does not
  have enough resources available to fulfill the request.  Try a different zone, or
  try again later.
```

これは、**そのゾーンのデータセンターで、T4 の空きが今ちょうど無い**という意味です。割り当て（第2章）や権限の問題ではなく、Google 側の在庫の問題なので、設定を直しても解決しません。GPU は人気があり、時間帯によって空きが変わります。エラーの中の `zonesAvailable: ''` は、「今すぐ使えると案内できる別のゾーンが無い」という意味です。

VM は作られていないので、料金はかかっていません。次の順に試します。

**① 同じリージョンの別のゾーンで作る**

4-1 の一覧に出た別のゾーン（例：`asia-northeast1-c`）に、`cloud-env.sh` の `GPU_ZONE` を書き換えます。VS Code などで `cloud-env.sh` を開き、`GPU_ZONE` の行の `-a` を `-c` に変えて保存します。

```bash
direnv reload
echo $GPU_ZONE
```

`asia-northeast1-c` と表示されたら、4-3 の `gcloud compute instances create` のコマンドを、もう一度実行します。`GPU_ZONE` を使っているので、コマンドそのものは書き換えなくて構いません。このあとのログイン（4-4・4-6）や削除（第7章）のコマンドも、同じ `GPU_ZONE` を使います。

**② 時間をおいて試す**

どのゾーンでも作れないときは、数十分〜数時間おいてから、もう一度試します。朝早くや夜など、使う人が少ない時間帯のほうが、空いていることがあります。短い間隔で何度も繰り返しても、空きは増えません。

**③ 別の GPU（L4）にする**

東京で L4 が使えるゾーンもあります。L4 は T4 より新しく、料金も少し高くなります。

```bash
gcloud compute accelerator-types list --filter="zone~asia-northeast1 AND name~^nvidia-l4$"
```

L4 を使う場合は、次の点が T4 と違います。

| 違い | 内容 |
|---|---|
| 割り当て | `NVIDIA_L4_GPUS`（東京）の上限も 1 以上が必要。0 なら、第2章と同じ方法で申請する（`GPUS_ALL_REGIONS` は T4 と共通） |
| VM の作り方 | L4 は G2 のマシンに最初から付いているので、`--machine-type=g2-standard-4` にし、`--accelerator=…` の行は消す |
| 比べ方 | 第6章の表の「VM（GPU）」の列に、T4 ではなく L4 と書いておく |

**④ 別のリージョンで作る**

東京で作れない状態が続くときは、別のリージョン（例：大阪の `asia-northeast2`）で作る方法もあります。その場合は、そのリージョンの割り当て（`NVIDIA_T4_GPUS`）を確かめ、`GPU_ZONE` をそのリージョンのゾーンに書き換えます。VM と東京のバケットの間でデータを送るぶんの料金が少しかかります。サンプル動画は公開のものなので、国外や別のリージョンで処理しても問題ありません。

> **`WARNING: You have selected a disk size of under [200GB]. This may result in poor I/O performance.` と表示されても問題ありません**
> ディスクの種類を指定しないと、通常は標準永続ディスク（HDD を使った安いディスク）になります。このディスクは大きいほど読み書きが速くなる作りなので、200GB より小さいと、gcloud が一律でこの警告を出します。
>
> このステップへの影響は、1回目の `docker run` で GPU 版のイメージ（数GB）を取ってくるときに少し遅くなる程度です。YOLO の処理の速さは GPU と CPU で決まり、読み書きするのは小さな動画と結果のファイルだけなので、ほとんど影響しません。また、5-2 で記録するのは、イメージのダウンロードを含まない2回目の時間です。ディスクを 200GB 以上にすると、警告は消えますが、ディスクの料金が倍以上になるので、100GB のままにしています。
>
> 気になる場合は、4-3 のコマンドに `--boot-disk-type=pd-balanced` を足すと、SSD を使ったディスク（小さくても標準永続ディスクより速い。料金は少し高い）になります。Step 6 の CPU の VM で同じ警告が出ていた場合も、同じ理由で問題ありません。

### 4-4. VM にログインして、GPU が見えるかを確かめる

```bash
gcloud compute ssh recognition-gpu --zone=$GPU_ZONE
```

ここからは **VM の中**で実行します。

```bash
nvidia-smi
```

`Tesla T4` と書かれた表が表示されれば、GPU とドライバが使えています。あわせて、表の上の `Driver Version:` が **580 以上**であることを確かめます（4-2 の「選ぶときの条件」）。`command not found` や `NVIDIA-SMI has failed` の場合は、最初の起動のドライバの準備が終わっていません。数分待ってから、もう一度実行します。

### 4-5. コンテナから GPU を使えるようにする

まず、Docker と NVIDIA Container Toolkit が入っているかを確かめます。

```bash
docker --version
nvidia-ctk --version
```

**どちらも版が表示された場合**は、4-6 に進みます。

**`docker` が見つからない場合**は、Docker を入れます。

```bash
sudo apt-get update
sudo apt-get install -y docker.io
```

**`nvidia-ctk` が見つからない場合**は、NVIDIA の公式手順で NVIDIA Container Toolkit を入れます。

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### 4-6. Docker を使う準備をする

自分のアカウントで `docker` を使えるようにし、Artifact Registry からイメージを取れるようにします。

```bash
sudo usermod -aG docker $USER
exit
```

`docker` のグループに入ったことを反映するため、いったんログアウトしました。手元の WSL から、もう一度ログインします。

```bash
gcloud compute ssh recognition-gpu --zone=$GPU_ZONE
```

VM の中で、Artifact Registry の設定をします。Deep Learning VM のイメージには gcloud が入っているので、それを使います。

```bash
gcloud auth configure-docker asia-northeast1-docker.pkg.dev --quiet
```

## 5. GPU 付きの VM で動かす

### 5-1. コンテナから GPU が見えるかを確かめる

VM の中で実行します。`<イメージの名前>` は、手元の WSL で `echo ${IMAGE}:gpu` を実行して確かめた値に置き換えます（Step 6 の 7-2 と同じ要領）。

```bash
docker run --rm --gpus all --entrypoint python <イメージの名前（…/worker:gpu）> \
  -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

1回目はイメージのダウンロードに数分かかります。最後に `True Tesla T4` と表示されれば、コンテナの中から GPU が使えています。`False` の場合は、`--gpus all` を付け忘れているか、4-5 の NVIDIA Container Toolkit の設定ができていません。

### 5-2. 処理して、時間を測る

Step 6 と同じ動画（`vm-test.mp4`）を処理します。`<…>` の部分は、Step 6 の 7-2 でメモした値（イメージは `:gpu` のほう）に置き換えます。

> **コンソールで確かめる（実行の前と後）**
> 同じ動画なので、Step 6 の結果が**上書き**されます。何が新しくなったかを、時刻で見比べます。
>
> 画面1：「Firestore」→「データベース」→ `(default)` →「Firestore Studio」→ `videos` → `vm-test`
> - **前**：`created_at` が Step 6 で動かした時刻
> - **後**：`created_at` が、いま GPU の VM で動かした時刻に変わっている。`person_count` は同じ（同じ動画・同じモデルなので、結果はほぼ同じ）
>
> 画面2：「Cloud Run」→「サービス」→ `recognition-api` →「ログ」タブ
> - **前**：Step 6 の VM からの `201` の行が最後
> - **後**：GPU の VM からの `POST /summaries` が `201` として加わっている

```bash
time docker run --rm --gpus all \
  -e API_URL=<API の URL> \
  <イメージの名前（…/worker:gpu）> \
  <動画の場所（gs://…/input/vm-test.mp4）>
```

Step 6 と同じく、最後に `{'video_id': 'vm-test', 'tracks': …}` が表示されれば成功です。同じコマンドを**もう一度**実行し、2回目の `real` を記録します（1回目は GPU の準備の時間が多く含まれるため）。

`--gpus all` を外して実行すると、同じ VM・同じイメージで CPU だけを使ったときの時間も測れます。

測り終わったら、VM からログアウトします。

```bash
exit
```

## 6. 比べる

### 6-1. 処理時間と料金の表

ここまでの記録を、1つの表にまとめます。

| 指標 | ローカル PC（WSL） | VM（CPU、Step 6） | VM（GPU、このステップ） | Vision API（Step 5） |
|---|---|---|---|---|
| 80秒のサンプル動画の処理時間（`real`） | （Step 2 の 6-3） | （Step 6 の 7-4） | （5-2） | ―（参考：10枚の画像で Step 5 の 4-1） |
| 処理 FPS（795フレーム ÷ 処理時間） | | | | ―（参考：10 ÷ Step 5 の 4-1 の秒数） |
| 1時間あたりの料金 | 無料 | （公式の料金ページ） | （公式の料金ページ） | ― |
| 1分の動画を処理する料金 | 無料 | | | （公式の料金ページ。1分・10 FPS なら600枚分） |

Vision API は画像1枚ずつの料金なので、動画を処理する料金は「フレームの枚数 × 1枚の料金」になります。10 FPS の動画を全フレーム処理すると、1分で600枚です。また、Vision API では追跡（ID）はできません。

「1分の動画を処理する料金」は、次のように計算します。

```text
1分の動画を処理する料金 ＝ 1時間あたりの料金 × （1分の動画の処理時間〔秒〕 ÷ 3600）
1分の動画の処理時間     ＝ 80秒の動画の処理時間 × （60 ÷ 80）
```

GPU 付きの VM は1時間あたりの料金が高くても、速く終わるぶん、1本あたりの料金は安くなる場合があります。

> **コンソールで確かめる（翌日以降）**
> 計算した料金は見込みです。実際にかかった料金は、翌日以降に確かめます。
>
> 画面：「お支払い」→「レポート」
> - 期間をハンズオンを進めた日に、「グループ化」を「SKU」にすると、VM の CPU・メモリ・GPU・ディスクなどに分けて金額が見られる
> - GPU（`Nvidia Tesla T4 GPU` など）の行の金額と使った時間を、6-1 の計算と比べる

### 6-2. 考えること

表を見ながら、次を自分の言葉でまとめます。

- このサンプル動画（80秒・10 FPS・小さめの解像度）では、GPU でどのくらい速くなったか。短い動画では、モデルの読み込みや GPU の準備の時間が大きく、差が出にくいことにも注意する
- 30 FPS・フル HD のカメラの動画を、1日に何時間分も処理するなら、どれを選ぶか
- リアルタイム（映像を遅れずに処理）が必要な用途なら、どれを選ぶか

## 7. GPU 付きの VM を削除する

測り終わったら、**すぐに削除**します。

> **コンソールで確かめる（実行の前と後）**
> 画面1：「Compute Engine」→「VM インスタンス」
> - **前**：`recognition-gpu` が実行中
> - **後**：`recognition-gpu` が一覧から無くなっている
>
> 画面2：「Compute Engine」→「ディスク」
> - **前**：`recognition-gpu` の 100GB のディスクがある
> - **後**：ディスクも無くなっている（残っていると、ディスクの料金がかかり続ける）
>
> 画面3：「IAM と管理」→「割り当てとシステム上限」の `NVIDIA_T4_GPUS`
> - **前**：使用量が 1
> - **後**：使用量が 0 に戻っている

```bash
gcloud compute instances delete recognition-gpu --zone=$GPU_ZONE
```

`Do you want to continue (Y/n)?` と聞かれたら `Y` を押します。

## 8. うまくいかないとき

| 症状 | 原因と対処 |
|---|---|
| VM の作成で `Quota 'GPUS_ALL_REGIONS' exceeded` や `NVIDIA_T4_GPUS` | GPU の割り当てが 0。第2章の申請をして、承認を待つ |
| VM の作成で `ZONE_RESOURCE_POOL_EXHAUSTED` | そのゾーンの GPU が一時的に足りない（Google 側の在庫の問題）。`cloud-env.sh` の `GPU_ZONE` を別のゾーンに変える、時間をおく、L4 にする、別のリージョンにする、の順に試す（4-3 の「VM を作れないとき」） |
| VM の作成で `image family ... was not found` | Deep Learning VM のイメージの名前が変わった。4-2 で今の名前を確かめる |
| `nvidia-smi` が `command not found` | 最初の起動のドライバの準備が終わっていない。数分待つ。10分以上たっても同じなら、VM を作り直す |
| `docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]]` | NVIDIA Container Toolkit が入っていない、または設定されていない。4-5 を行う |
| `docker: permission denied` | 4-6 で `docker` のグループに入れたあと、ログインし直していない |
| イメージを取れない（`unauthorized` など） | 4-6 の `gcloud auth configure-docker` をしていない |
| `torch.cuda.is_available()` が `False` | `--gpus all` を付けていない、または、イメージが `:cpu` のほうになっている。3-2 で `+cpu` が消えたかを確かめる |
| `CUDA driver version is insufficient` | VM のドライバが、コンテナの中の PyTorch の CUDA（13 系）より古い。`nvidia-smi` の `Driver Version` を確かめ、580 未満なら、名前が `nvidia-580` 以上の Deep Learning VM のイメージで VM を作り直す（4-2 の「選ぶときの条件」） |
| Cloud Build で時間切れ（`TIMEOUT`） | GPU 版のイメージは大きい。`--timeout` を長くする |
| 元のブランチに戻ったのに、`pyproject.toml` が GPU 版のまま | `gpu` ブランチでコミットせずに戻った。`git switch gpu` で戻り、3-4 のコミットをしてから、もう一度 `git switch -` する |

## 9. 完了条件

- [ ] GPU 版のイメージ（`worker:gpu`）を作った
- [ ] GPU 付きの VM で、コンテナの中から GPU が見えた（`True Tesla T4`）
- [ ] GPU 付きの VM で処理した結果が、Cloud Storage と Firestore に入った
- [ ] 6-1 の表を埋め、「この用途に GPU は必要か」を数字で説明できる
- [ ] GPU 付きの VM を削除した（コンソールの「VM インスタンス」と「ディスク」に残っていない）
- [ ] ローカルの WSL が、CPU 版の設定のブランチに戻っている
- [ ] 翌日以降に、コンソールの「レポート」で、GPU にかかった実際の料金を確かめた

## 10. このあとの Step とのつながり

| Step 7 で用意したもの | 使う Step | 使い方 |
|---|---|---|
| GPU 版のイメージ（`worker:gpu`） | Step 8 | Artifact Registry ごと削除する |
| `gpu` ブランチ | ― | GPU 版のイメージを作り直したいときに使う。要らなければ `git branch -D gpu` で消す |
| 6-1 の表 | 計画の第2章 | Cloud Run の GPU や Cloud Run Jobs など、他の動かし方を選ぶときの判断の材料にする |

次は Step 8「後片付け」に進みます。
