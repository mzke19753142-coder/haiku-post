# haiku-post

## 概要

haiku-postは、俳句投稿サービスです。

<figure>
  <figcaption>サーバ構成図</figcaption>
  <img src="images/architecture.png" width="400" />
</figure>

<figure>
  <figcaption>ホーム画面</figcaption>
  <img src="images/home.png" width="400" />
</figure>

<figure>
  <figcaption>アップロード画面</figcaption>
  <img src="images/upload.png" width="400" />
</figure>

## 機能一覧

- ユーザ登録
- 認証(サインアップ/ログイン/パスワード再送信)
- 俳句投稿
- 画像アップロード
- マイページ

## 開発環境

<table>
  <tr>
    <td>言語</td>
    <td>TypeScript</td>
  </tr>
  <tr>
    <td>フロントエンド</td>
    <td>React / Vite / React Router / Material UI</td>
  </tr>
  <tr>
    <td>バックエンド・API</td>
    <td>PostgreSQL（Neon：クラウドDB）/ Hasura（GraphQL API）</td>
  </tr>
  <tr>
    <td>インフラ・サービス</td>
    <td>Firebase（認証 & ストレージ）</td>
  </tr>
   <tr>
    <td>状態管理・ツール</td>
    <td>Apollo Client / GraphQL Code Generator</td>
  </tr>
</table>
