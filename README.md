# AWS 疎通確認ラボ企画書

## 目的

Terraform で最小限の AWS 構成を作り、`ping` と HTTP 疎通確認を通して VPC、Subnet、Route Table、Security Group、ALB の役割を体感しながら学ぶ。

## 背景

AWS や Terraform の学習では、設定ファイルの読み書きだけだと「なぜこの設定が必要なのか」が腹落ちしにくい。実際に疎通確認を行うと、ネットワークの流れを自分の手で確かめられるため理解が進みやすい。

特に次の点を実感として学べる構成を目指す。

- Public Subnet と Private Subnet の違い
- Route Table が通信経路を決めていること
- Security Group が通信可否を制御していること
- ALB は HTTP を振り分けるが、`ping` とは役割が違うこと
- Terraform は AWS の部品定義と部品同士の接続を書く道具であること

## このラボで学べること

- `resource "種類" "名前"` という Terraform の基本構造
- `aws_vpc.main.id` のようなリソース参照
- VPC 内の EC2 同士の疎通確認
- Go の小さな HTTP サーバーを使ったアプリ疎通確認
- ALB 経由のリクエスト分散とヘルスチェックの基本
- `terraform destroy` を使った後片付け

## 構成案

最初は最小構成から始め、段階的に学習範囲を広げる。

### Phase 1: ネットワーク確認用の最小構成

- VPC 1つ
- Public Subnet 1つ
- Private Subnet 1つ
- Internet Gateway 1つ
- Route Table 2つ
- EC2 2台
  - 踏み台兼テスト用 EC2 1台を Public Subnet に配置
  - 応答確認用 EC2 1台を Private Subnet に配置

### Phase 2: アプリ疎通確認構成

- Go 製の小さな HTTP サーバーを Private Subnet 側 EC2 で起動
- `/healthz` にアクセスするとホスト名やIPを返す
- Public 側 EC2 から `curl` で確認

### Phase 3: ALB を追加した構成

- ALB を Public Subnet に配置
- Private 側 EC2 を Target Group に登録
- ALB の DNS 名に対して `curl`
- ヘルスチェックの成否を確認

## 学習の流れ

### 1. Terraform で最小構成を作る

まずは次のリソースだけで開始する。

- `aws_vpc`
- `aws_subnet`
- `aws_internet_gateway`
- `aws_route_table`
- `aws_route_table_association`
- `aws_security_group`
- `aws_instance`

### 2. EC2 同士で `ping` を試す

確認したいこと:

- 同一 VPC 内なら Private IP 宛に到達できるか
- Security Group で ICMP を閉じると失敗するか
- Route Table の設定を変えるとどう影響するか

注意:

- `ping` は ICMP であり、HTTP 疎通とは別物
- ALB は `ping` の確認対象としては向かない
- ローカル PC から Private Subnet 上の EC2 へ直接 `ping` する構成にはしない

### 3. Go の小さな HTTP サーバーで `curl` を試す

確認したいこと:

- ポート `8080` を Security Group で開けると HTTP が通るか
- `ping` は失敗しても HTTP は通ることがあるか
- 応答本文にホスト名を入れると、どの EC2 が返したか判別できるか

想定するアプリの役割:

- `/healthz` で `200 OK`
- レスポンス本文にホスト名を返す
- 必要ならプライベートIPや時刻も返す

### 4. ALB を追加して経路を比べる

比較したい経路:

- Public EC2 -> Private EC2 に直接 `curl`
- Public EC2 -> ALB -> Private EC2 に `curl`

ここで学べること:

- ALB は L4 の疎通確認より L7 の HTTP 配送に向いている
- Target Group と Health Check の役割
- Security Group の許可元を ALB に絞る考え方

## 最小 Go アプリ案

```go
package main

import (
	"fmt"
	"net/http"
	"os"
)

func main() {
	host, _ := os.Hostname()

	http.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "ok from %s\n", host)
	})

	http.ListenAndServe(":8080", nil)
}
```

## Terraform 側の実装方針

### まずは固定値でよいもの

- リージョン
- CIDR
- EC2 台数
- 利用ポート

### あとで変数化するとよいもの

- AMI ID
- インスタンスタイプ
- SSH の許可元
- ALB の有無

### 学習中は割り切るもの

- Auto Scaling は入れない
- RDS は最初は入れない
- NAT Gateway は後回しにする
- まずは「なぜ疎通する/しないか」を追える構成に絞る

## 成功条件

- Terraform で構成を作成できる
- Public EC2 から Private EC2 に `ping` が通る
- Public EC2 から Private EC2 の Go アプリに `curl` が通る
- ALB 経由でも `curl` が通る
- Security Group や Route Table を変えたときに、疎通の変化を説明できる
- `terraform destroy` で環境を削除できる

## コストと運用上の注意

- 学習後は必ず `terraform destroy` を実行する
- ALB は起動しているだけでも課金されるため、放置しない
- EC2 の台数やサイズは最小にする
- SSH を使うなら許可元 IP を広げすぎない
- RDS や NAT Gateway はコスト理解後に追加する

## 実装の進め方

1. 企画書を固める
2. Terraform で Phase 1 を実装する
3. Go アプリを載せて Phase 2 を確認する
4. ALB を追加して Phase 3 を確認する
5. 手順と学びを README に整理する

## 補足

このラボは「本番構成を作る」ことが目的ではなく、「AWS の通信経路を自分で確かめながら理解する」ことを目的にする。そのため、最初から高可用構成や本番向けの複雑さを持ち込まず、理解しやすさを優先する。
