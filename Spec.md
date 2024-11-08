# ユーザー登録

<details>
<summary>シーケンス図</summary>

```mermaid
sequenceDiagram
    actor User as ユーザー
    participant WebApp as Webアプリケーション
    participant API as APIサーバー
    
    User ->> WebApp: 1. メールアドレスを入力
    WebApp ->> API: 2. 確認メールを送信
    API ->> User: メール受信（確認リンク付き）
    User ->> WebApp: 3. メールから登録画面に遷移（リンクをクリック）
    User ->> WebApp: 4. ユーザー名とパスワードを入力して登録
    WebApp ->> User: 5. ログイン画面に遷移
    User ->> WebApp: 6. メールアドレスとパスワードでログイン
    WebApp ->> User: ログイン完了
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