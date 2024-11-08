# ユーザー登録

- ログインはメールアドレスとパスワードを利用する
- 登録前に送付したメールから登録画面にアクセスすることにより、メールアドレスの本人確認を行う
- 登録画面へのリンクの有効期限は5分とする
- ログイン状態を保持する認証トークンの有効期限は30分とする

<details>
<summary>シーケンス図</summary>

```mermaid
sequenceDiagram
    actor User as ユーザー
    participant WebApp as Webアプリケーション
    participant API as APIサーバー
    participant DB as DB
    
    User ->> WebApp: メールアドレスを入力
    WebApp ->>+API: 確認メールの送信をリクエスト
    API ->> DB: トークンと有効期限を保存
    API -) User: 確認メールを送信
    API -->>- WebApp: レスポンスを返却
    WebApp -->> User: メールの送信完了を通知 
    User ->> WebApp: メールから登録画面に遷移（リンクをクリック）
    User ->> WebApp: ユーザー名とパスワードを入力して登録
    WebApp ->>+ API: 登録処理をリクエスト
    API ->> DB: トークン、有効期限を取得
    DB -->> API: トークン、有効期限を返却
    Note over API: トークン, 有効期限を検証
    API ->> DB: ユーザー情報を登録
    API ->> DB: トークンを削除
    API -->>- WebApp: レスポンスを返却
    WebApp ->> User: 登録完了を通知してログイン画面に遷移
    User ->> WebApp: メールアドレスとパスワードでログイン
    WebApp ->> API: ログイン処理をリクエスト
    API ->> DB: 認証情報を取得
    DB -->> API: 認証情報を返却
    Note over API: 認証情報を検証
    API -->> WebApp: 認証トークンをcookieにセットしてレスポンスを返却
    WebApp ->> User: トップページに遷移
```
</details>

## タスクの作成
タスクを作成する。

## タスク一覧の取得
タスクの一覧を取得する。
削除されたタスクは表示しない。

## タスクの編集
IDで指定したタスク内容の変更を行う。

## タスクの削除
IDで指定したタスクの削除を行う。
削除は論理削除とする。