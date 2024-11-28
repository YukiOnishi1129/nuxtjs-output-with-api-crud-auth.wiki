# 概要
このリポジトリのバックエンドAPIのコードを使って、フロントエンドのアウトプットをしていく準備方法を説明します。

## 準備方法
既存アプリからフロントエンドのディレクトリを削除します。

```
// 削除するディレクトリ
web-front
```

またdocker-compose.ymlファイルの3行目から16行目をコメントアウト

```

version: "3.9"
// コメントアウト開始
//services:
//  frontend:
//    container_name: nuxt_output_with_crud_auth_frontend
//    build: ./web-front
//    tty: true
//    ports:
//      - 80:3000
//    volumes:
//      - ./web-front:/frontend
//      - /etc/localtime:/etc/localtime:ro # タイムゾーンを日本時刻に設定
//    environment:
//      TZ: Asia/Tokyo # タイムゾーンを日本時刻に設定
//    security_opt:
//      - seccomp:unconfined
//    command: sh -c 'npm install && npm run dev'
// コメントアウト終了

```

これで、docker-compose up -dでバックエンドとDBのコンテナだけが立ち上がるようになります。

APIのurlがhttp://localhost:8080/ なので、そのurlを指定してフロントエンドを実装していってください。

## API仕様

### 認証
※ `accessToken`: 認証したjwtトークン 

|   | メソッド | URI | 権限 | リクエスト | レスポンス |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| ログイン  | POST  | /api/auth/sign_in  | なし  | { email: string, password: string } | { user: User, accessToken: string } |
| 会員登録  | POST  | /api/auth/sign_up  | なし  | { name: string, email: string, password: string } | { user: User, accessToken: string } |
| 認証チェック  | POST  | /api/auth/authentication  | あり  | なし  | { user: User, accessToken: string }  |

### Todo
|   | メソッド | URI | 権限 | リクエスト | レスポンス |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Todo一覧取得  | GET  | /api/todo  | あり  | なし  | Todo[]  |
| Todo詳細取得  | GET  | /api/todo/:id  | あり  | なし  | Todo  |
| Todo新規登録  | POST  | /api/todo  | あり  | { title: string, content: string }  | Todo  |
| Todo更新  | PATCH  | /api/todo/:id  | あり  | { title: string, content: string }    | Todo  |
| Todo削除  | DELETE  | /api/todo/:id  | あり  | なし  | Todo  |


## スキーマ

### User

```
{
  id: number,
  name: string,
  email: string,
  createdAt: Date,
  updatedAt: Date,
}

```

### Todo

```
{
  id: number,
  title: string,
  content: string,
  userId: string,
  createdAt: Date,
  updatedAt: Date,
}

```

