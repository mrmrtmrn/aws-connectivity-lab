# ディレクトリ構成案

## 目的

`aws-connectivity-lab` を、AWS ネットワーク学習用の小さなラボとして始めつつ、将来的には Go アプリの Docker 化や GitHub Actions による自動ビルド、ECR/ECS への発展にも耐えられる構成にする。

## 最小構成案

最初は学習コストを上げすぎないよう、アプリと Terraform の責務だけを明確に分ける。

```text
aws-connectivity-lab/
├─ README.md
├─ docs/
│  └─ directory-structure.md
├─ app/
│  ├─ go.mod
│  ├─ cmd/
│  │  └─ server/
│  │     └─ main.go
│  └─ Dockerfile
├─ terraform/
│  └─ envs/
│     └─ phase1/
│        ├─ main.tf
│        ├─ variables.tf
│        └─ outputs.tf
└─ .github/
   └─ workflows/
      └─ go-ci.yml
```

### 各ディレクトリの役割

- `app/`
  Go の疎通確認用アプリを置く。最初は `/healthz` を返すだけでよい
- `terraform/`
  AWS 環境を作るコードを置く。最初は `phase1` だけ作る
- `docs/`
  学習メモ、構成理由、確認手順を残す
- `.github/workflows/`
  将来の CI 用。最初は Go の build や test を回すだけで十分

### この構成の意図

- Go アプリと Terraform を同じリポジトリで管理しつつ、責務が混ざらない
- 学習用の小さなラボとして扱いやすい
- 後から Docker 化や AWS 側の構成拡張をしやすい

## 将来の完成形イメージ

学習が進んだら、段階的にディレクトリを広げる。

```text
aws-connectivity-lab/
├─ README.md
├─ docs/
│  ├─ architecture.md
│  ├─ exercises.md
│  └─ directory-structure.md
├─ app/
│  ├─ go.mod
│  ├─ go.sum
│  ├─ cmd/
│  │  └─ server/
│  │     └─ main.go
│  ├─ internal/
│  │  └─ health/
│  │     └─ handler.go
│  └─ Dockerfile
├─ terraform/
│  ├─ modules/
│  │  ├─ network/
│  │  ├─ ec2/
│  │  └─ alb/
│  ├─ envs/
│  │  ├─ phase1/
│  │  │  ├─ main.tf
│  │  │  ├─ variables.tf
│  │  │  └─ outputs.tf
│  │  ├─ phase2/
│  │  │  ├─ main.tf
│  │  │  ├─ variables.tf
│  │  │  └─ outputs.tf
│  │  └─ phase3/
│  │     ├─ main.tf
│  │     ├─ variables.tf
│  │     └─ outputs.tf
│  └─ scripts/
│     ├─ plan.sh
│     ├─ apply.sh
│     └─ destroy.sh
├─ scripts/
│  ├─ build-app.sh
│  └─ curl-health.sh
└─ .github/
   └─ workflows/
      ├─ go-ci.yml
      ├─ docker.yml
      └─ terraform.yml
```

## 将来の発展パス

### Step 1: EC2 上で Go バイナリを直接動かす

- Public / Private Subnet の違いを学ぶ
- `ping` と `curl` で疎通を確認する

### Step 2: Docker 化する

- `app/Dockerfile` でイメージを作る
- ローカルで `docker build` できるようにする
- GitHub Actions で build を自動化する

### Step 3: AWS にコンテナとして載せる

- ECR に push する
- ECS/Fargate や EC2 上の Docker で動かす
- Terraform 側も EC2 前提からコンテナ実行基盤へ拡張する

## なぜ同じリポジトリでよいか

このプロジェクトの Go アプリは業務アプリではなく、AWS の疎通確認や ALB の挙動確認のための学習用部品である。そのため、`app/` と `terraform/` を分けておけば、同じリポジトリに置いても不自然ではない。

一方で、将来アプリが本格化して独立したライフサイクルを持つようになったら、その時点でアプリ用リポジトリとインフラ用リポジトリに分ける判断をすればよい。
