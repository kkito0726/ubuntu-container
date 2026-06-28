# dev-sandbox

Python / Go / Node.js を備えた Ubuntu 24.04 ベースの開発用サンドボックスコンテナ。
使い捨ての検証環境や、ホストを汚さずに各言語ツールチェーンを試したいときに使う。

## 同梱ツール

| ツール | バージョン | 備考 |
|--------|-----------|------|
| Ubuntu | 24.04 LTS | ベースイメージ |
| Python | 3.12.11 | ソースからビルド（`--enable-optimizations`）。`python` / `python3` / `pip` 利用可 |
| Go | 1.26.4 | 公式バイナリ＋SHA256検証付き |
| Node.js | 24.x | NodeSource 安定版 |
| npm | 11.17.0 | バージョン固定 |

その他: `build-essential` / `git` / `curl` / `wget` / `sudo`（passwordless）など。
作業ユーザは非rootの `dev`（UID 1000）、作業ディレクトリは `/workspace`。

## 前提

- Docker Engine / Docker Desktop（buildx, compose v2 同梱版を想定）

## クイックスタート（Docker Compose 推奨）

compose ファイルは `docker/` 配下にあるので `-f docker/docker-compose.yml` を付けて実行する
（毎回付けたくなければ `cd docker` してから `docker compose ...`、もしくは
`export COMPOSE_FILE=docker/docker-compose.yml` を設定してもよい）。

```bash
# ビルド（初回 / Dockerfile 変更時）
docker compose -f docker/docker-compose.yml build

# 使い捨てでコンテナに入る（exit で破棄、キャッシュは残る）
docker compose -f docker/docker-compose.yml run --rm dev
```

カレントディレクトリが `/workspace` にマウントされた状態で `dev` ユーザの bash が起動する。

### 常駐させて複数 shell で入る

```bash
docker compose -f docker/docker-compose.yml up -d          # バックグラウンド起動
docker compose -f docker/docker-compose.yml exec dev bash  # 何度でも入れる
docker compose -f docker/docker-compose.yml down           # 停止＆削除（名前付きボリュームは残る）
```

## Compose を使わない場合

```bash
# ビルド（コンテキストはリポジトリ直下、Dockerfile は docker/ 配下を指定）
docker build -t dev-sandbox -f docker/Dockerfile .

# 入る（カレントディレクトリを共有）
docker run -it --rm -v "$PWD":/workspace dev-sandbox

# 入らずにコマンドだけ実行
docker run --rm dev-sandbox bash -lc 'python --version && go version && node --version'
```

`-it` が対話 shell の必須オプション、`--rm` は終了時にコンテナを自動削除する。

## VS Code Dev Container として使う

`.devcontainer/` を同梱しているので、VS Code の **Dev Containers** 拡張から
そのまま開発環境として利用できる。

1. 拡張機能 **Dev Containers**（`ms-vscode-remote.remote-containers`）をインストール
2. このフォルダを VS Code で開く
3. コマンドパレット（`F1`）→ **Dev Containers: Reopen in Container**

`docker/docker-compose.yml` を再利用し、`.devcontainer/docker-compose.devcontainer.yml` で
コンテナを起動状態に保つ（`sleep infinity`）。`/workspace` がワークスペースとして開かれ、
非 root ユーザ `dev` で接続される。Python / Go / ESLint / Prettier 拡張も自動導入される。

```
.devcontainer/
├── devcontainer.json                  # Dev Container 定義
└── docker-compose.devcontainer.yml    # devcontainer 用の上書き（常駐コマンド）
```

> 通常の `docker compose run --rm dev` の動作には影響しない（上書きは devcontainer 利用時のみ適用）。

## バージョンの更新

`docker/Dockerfile` 冒頭の `ARG` を書き換える（または `docker/docker-compose.yml` の `build.args` で上書き）。

```dockerfile
ARG PYTHON_VERSION=3.12.11
ARG GO_VERSION=1.26.4
ARG NODE_MAJOR=24
ARG NPM_VERSION=11.17.0
```

> **重要**: `GO_VERSION` を変更したら、対応する `GO_SHA256_amd64` / `GO_SHA256_arm64` も
> 必ず差し替えること。公式値は <https://go.dev/dl/?mode=json> から取得できる。
> 不一致の場合、チェックサム検証でビルドが失敗する（意図した安全動作）。

更新後は再ビルド:

```bash
docker compose -f docker/docker-compose.yml build --no-cache   # 確実に作り直す場合
```

## ストレージを圧迫してきたときの対処

Docker はイメージ・ビルドキャッシュ・ボリュームを溜め込むため、定期的な掃除が必要。

### 1. まず使用量を確認

```bash
docker system df          # イメージ / コンテナ / ボリューム / ビルドキャッシュの合計
docker system df -v       # 内訳を詳細表示（どれが大きいか特定）
```

### 2. ビルドキャッシュを削除（最も溜まりやすい）

`--enable-optimizations` の Python ビルドなどで buildx キャッシュが肥大化しやすい。

```bash
docker builder prune              # 未使用のビルドキャッシュを削除
docker builder prune -a -f        # 全ビルドキャッシュを強制削除
```

### 3. 不要なイメージ・停止コンテナを削除

```bash
docker image prune          # dangling（タグなし）イメージのみ
docker image prune -a       # 未使用イメージすべて
docker container prune      # 停止中コンテナ
```

このイメージ自体を消す場合:

```bash
docker rmi dev-sandbox:latest
```

### 4. 名前付きキャッシュボリュームを削除

`go-cache` / `npm-cache` / `pip-cache` は再起動をまたいで保持される分、肥大化する。

```bash
docker volume ls                                                   # 一覧（プロジェクト名のプレフィックス付き）
docker compose -f docker/docker-compose.yml down -v                # このプロジェクトのボリュームをまとめて削除
# 個別に消す場合:
docker volume rm ubuntu-container_go-cache
```

> `down -v` を実行するとキャッシュが消えるため、次回ビルド・初回実行は遅くなる（正常）。

### 5. まとめて一掃（最終手段・注意）

```bash
docker system prune          # 停止コンテナ・未使用ネットワーク・dangling イメージ・ビルドキャッシュ
docker system prune -a --volumes   # 上記＋未使用イメージ＋未使用ボリュームまで全削除
```

⚠️ `-a --volumes` は**他プロジェクトの未使用リソースも消える**。実行前に `docker system df -v`
で対象を確認すること。Docker Desktop 利用時は、ディスクイメージ自体の上限（Settings →
Resources → Disk）も合わせて見直すとよい。

## ファイル構成

```
.
├── docker/
│   ├── Dockerfile            # イメージ定義（マルチアーキ対応: amd64 / arm64）
│   └── docker-compose.yml    # 開発用サービス定義（マウント・キャッシュ・対話設定）
├── .devcontainer/           # VS Code Dev Container 定義（直下固定。下記参照）
├── .dockerignore            # ビルドコンテキスト除外（.env など秘密情報含む。コンテキスト直下に置く）
├── src/
└── README.md
```

> `.dockerignore` は「ビルドコンテキストのルート」に置く決まりのため、`.gitignore` と同様にリポジトリ
> 直下に残す。`.devcontainer/` も VS Code がリポジトリ直下を探すため移動できない。Docker 本体の定義
> （`Dockerfile` / `docker-compose.yml`）のみ `docker/` に集約している。
