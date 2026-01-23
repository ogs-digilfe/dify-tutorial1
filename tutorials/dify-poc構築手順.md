# 構築手順

- [構築手順](#構築手順)
  - [前提](#前提)
  - [packageのインストール](#packageのインストール)
  - [コンテナの導入](#コンテナの導入)
    - [workspaceにコンテナを導入](#workspaceにコンテナを導入)
  - [postgreSQLの構築](#postgresqlの構築)
  - [Dify webへのアクセスと、管理者登録](#dify-webへのアクセスと管理者登録)


## 前提

- 4vCPU/8GB/60GB on proxmox
- ubuntu22.04
- dockerのaptリポジトリを作成済

## packageのインストール

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER
newgrp docker
docker --version
docker compose version
```

## コンテナの導入

### workspaceにコンテナを導入

```bash
mkdir ~/workspace-dify
cd ~/workspace-dify
git clone https://github.com/langgenius/dify.git

cd ~/workspace-dify/dify/docker
docker compose up -d
```

作成されるオブジェクト(リソース)は、以下。

```text
 ✔ Network docker_ssrf_proxy_network               
 ✔ Network docker_default                           
 ✔ Container docker-plugin_daemon-1                 
 ✔ Container docker-sandbox-1                        
 ✔ Container docker-redis-1                         
 ✔ Container docker-ssrf_proxy-1                   
 ✔ Container docker-web-1                          
 ✔ Container docker-api-1                          
 ✔ Container docker-worker_beat-1                  
 ✔ Container docker-worker-1                       
 ✔ Container docker-nginx-1                        Created 
```

ネットワーク

|ネットワーク|レンジ|役割
|--|--|--
|docker0|172.17.0.0/16|・dockerが自動で作成するnw。<br>・nwを指定せずにコンテナを起動すると、自動的にこのnwに接続される。<br>・difyシステムでは使われないので、docker0　bridgeはdownしている。
|docker_default|172.18.0.0/16|・docker-compose.yml に定義された通常の内部ネットワーク<br>・すべてのコンテナが接続されるNW<br>・ssrf_proxyコンテナは、docker_defaultとdocker_ssrf_proxy_networkの両NWに接続される
|docker_ssrf_proxy_network|172.19.0.0/16|・forwarding http proxyである、ssrf-proxyのみが接続される<br>・SSRF対策専用の隔離ネットワーク<br>・内→外通信を制御するための セキュリティ用途

補足：  
docker_defaultとdocker_ssrf_proxy_network間のnwは、linux bridge間でルーティングされない。

コンテナ

|コンテナ|役割
|--|--
|docker-nginx-1|外部からの入口（80番で受ける）
|docker-web-1|ブラウザUI（React系フロント）
|docker-api-1|Difyの中核API（FastAPI）
|docker-worker-1|LLM実行・非同期処理
|docker-worker_beat-1|定期ジョブ（Celery Beat）
|docker-redis-1|キュー・キャッシュ
|docker-plugin_daemon-1|プラグイン実行基盤
|docker-sandbox-1|安全にコードを実行する隔離環境
|docker-ssrf_proxy-1|・docker_defaultとdocker_ssrf_proxy_networkの両ネットワークに接続される<br>・docker_defaultに接続されたapiサーバから外部LLM等へのhttp(s)通信のforward proxyとして動作し、docker_ssrf_proxy_networkからhttpリクエストを外部へ転送<br>・proxyする際、セキュリティチェックをする（SSRF防止）

## postgreSQLの構築

本来は、dbは別建てで作成する設計思想であるが、ここでは、POC用にdbも一緒にコンテナで作成することとする。

一旦、起動したコンテナを落とす

```bash
cd ~/workspace-dify/dify/docker
docker compose down
```

db設定ファイルをコピーして再度コンテナを起動する

```bash
cd ~/workspace-dify/dify/docker
cp .env.example .env
docker compose up -d
```

postgres dbが起動したかどうか確認

```bash
docker ps
```

データベース設定は、```~/workspace-dify/dify/docker/.env```で確認のこと。
このファイルでは、postgresで作成する前提になっているが、mysqlやmariadbなどにも対応するようだ。

```DB_HOST=db_postgres```となっている。DB_HOSTがこの設定の場合、docker-compose.ymlで、内部にpostgresサーバのコンテナを```~/workspace-dify/dify/docker/.env```の設定で作成してくれるので、そのままpostgresを利用できる。

```bash
$ docker ps
CONTAINER ID   IMAGE                                       COMMAND                  CREATED        STATUS                  PORTS                                                                          NAMES
8e31d53bdfc9   nginx:latest                                "sh -c 'cp /docker-e…"   17 hours ago   Up 17 hours             0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp   docker-nginx-1
f3942604d72e   langgenius/dify-api:1.11.3                  "/bin/bash /entrypoi…"   17 hours ago   Up 17 hours             5001/tcp                                                                       docker-api-1
6ef56ba36227   langgenius/dify-api:1.11.3                  "/bin/bash /entrypoi…"   17 hours ago   Up 17 hours             5001/tcp                                                                       docker-worker_beat-1
cf864c6ee495   langgenius/dify-api:1.11.3                  "/bin/bash /entrypoi…"   17 hours ago   Up 17 hours             5001/tcp                                                                       docker-worker-1
e7197abf5dc5   langgenius/dify-plugin-daemon:0.5.2-local   "/bin/bash -c /app/e…"   17 hours ago   Up 17 hours             0.0.0.0:5003->5003/tcp, [::]:5003->5003/tcp                                    docker-plugin_daemon-1
c01fe2f9942d   postgres:15-alpine                          "docker-entrypoint.s…"   17 hours ago   Up 17 hours (healthy)   5432/tcp                                                                       docker-db_postgres-1
c96c374a2d3e   redis:6-alpine                              "docker-entrypoint.s…"   17 hours ago   Up 17 hours (healthy)   6379/tcp                                                                       docker-redis-1
0b8f9416f35f   langgenius/dify-web:1.11.3                  "/bin/sh ./entrypoin…"   17 hours ago   Up 17 hours             3000/tcp                                                                       docker-web-1
6dd4ea539cbd   semitechnologies/weaviate:1.27.0            "/bin/weaviate --hos…"   17 hours ago   Up 17 hours                                                                                            docker-weaviate-1
a95fdf397bd7   langgenius/dify-sandbox:0.2.12              "/main"                  17 hours ago   Up 17 hours (healthy)                                                                                  docker-sandbox-1
07a053b87679   ubuntu/squid:latest                         "sh -c 'cp /docker-e…"   17 hours ago   Up 17 hours             3128/tcp  
```

## Dify webへのアクセスと、管理者登録

システムのデプロイが完了したら、```dify-web```にアクセスする。  
なお、```nginx```が```dify-web```のリバースプロキシとなっているので、アクセスする際は、port80(httpのデフォルトportなので、指定不要)でアクセス。

```text
http://<docker hostのipアドレス>

例
http://192.168.0.168
```

管理者アカウントの設定画面が表示される。
メールアドレス、ユーザ名、パスワードを設定する。
