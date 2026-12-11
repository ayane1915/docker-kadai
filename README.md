# ToDoアプリ

Goで作成したシンプルなToDo管理アプリです。タスクの一覧表示、追加、完了・未完了の切り替え、削除ができます。Docker ComposeでアプリとMySQLを起動し、タスク情報は名前付きボリュームに保存します。

## 必要なもの

- Docker Desktop（Docker Composeを含む）

## 環境構築・起動

1. リポジトリのルートディレクトリで、環境変数ファイルを作成します。

   ```powershell
   Copy-Item .env.example .env
   ```

2. `.env`を開き、次の値を設定して保存します。

   ```env
   MYSQL_ROOT_PASSWORD=root
   DB_USER=testuser
   DB_PASSWORD=root
   DB_NAME=todo_app_db
   ```

   `.env`にはローカル環境用の認証情報を設定してください。実運用では、推測されにくいパスワードを使用します。

3. アプリとデータベースをビルドして起動します。

   ```powershell
   docker compose up --build
   ```

   初回はMySQLの初期化に時間がかかることがあります。DBのヘルスチェックが成功してからアプリが起動します。

4. ブラウザーで <http://localhost:8080> を開きます。

## 停止

起動したターミナルで `Ctrl+C` を押して停止し、必要に応じてコンテナを停止・削除します。

```powershell
docker compose down
```

`db-data`ボリュームは通常の停止では削除されないため、再起動後もタスクは保持されます。DBを初期化して保存データを消す場合は、データが不要であることを確認したうえで、次を実行してください。

```powershell
docker compose down --volumes
```

## 構成

- `app/`: Go製Webアプリ。コンテナの8080番ポートでHTTPを待ち受けます。
- `db/`: MySQLの初期化SQL。初回のDB初期化時に`todos`テーブルを作成します。
- `docker-compose.yml`: アプリとMySQL、ヘルスチェック、永続化ボリュームの設定です。
- `.env`: DB接続情報を設定するローカル用ファイルです。.env.exampleをコピーして作成します。