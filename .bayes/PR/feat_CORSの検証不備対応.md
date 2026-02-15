# feat: CORSの検証不備対応

## やったこと

WebAPIが異なるオリジンからのXMLHttpRequest/Fetch APIリクエストを受け付けないことを保証するため、以下の対応を実施しました。

### CORSオリジン確認テストの作成

- `spec/requests/cors_spec.rb`: 全WebAPIエンドポイントに対するCORSオリジン確認テスト（60テストケース）を新規作成

## やらないこと

- `rack-cors` gemの導入
  - 本アプリケーションは同一オリジンからのアクセスのみを想定しているため、Railsのデフォルト機能（CSRF保護、認証必須）で十分なセキュリティを確保できる

## できるようになること（ユーザ目線）

無し（内部的なセキュリティ確認のため、ユーザー体験に変化はありません）

## できなくなること（ユーザ目線）

無し（元々できなかったことの確認）

## 動作確認

### 自動テスト
```bash
docker compose exec app bundle exec rspec spec/requests/cors_spec.rb --format documentation
```

**結果**: 60 examples, 0 failures

```
CORS
  異なるOriginからのリクエストにCORSヘッダーが付与されないことを確認
    認証API
      GET /users/sign_in
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      POST /users/sign_in
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      DELETE /users/sign_out（認証済み）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      GET /users/password/new
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      POST /users/password
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
    ユーザー管理API
      GET /users（管理者）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      GET /users/:id/edit（管理者）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      PATCH /users/:id（管理者）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      DELETE /users/:id（管理者）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      POST /users/:id/reset_password（管理者）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      GET /users/edit（自分の情報編集）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      PUT /users（自分の情報更新）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
    アイドルチェックAPI
      GET /idol_check_jobs（認証済み）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      POST /idol_check_jobs（認証済み）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      GET /idol_check_jobs/:id（認証済み）
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
    プリフライトリクエスト（OPTIONS）
      OPTIONS /idol_check_jobs
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
      OPTIONS /users
        Access-Control-Allow-Originヘッダーが付与されない
        Access-Control-Allow-Credentialsヘッダーが付与されない
        Access-Control-Allow-Methodsヘッダーが付与されない
    複数の悪意あるOriginからのリクエスト
      Origin: https://malicious-site.com
        https://malicious-site.comからのリクエストにCORSヘッダーが付与されない
      Origin: https://attacker.example.com
        https://attacker.example.comからのリクエストにCORSヘッダーが付与されない
      Origin: http://localhost:8080
        http://localhost:8080からのリクエストにCORSヘッダーが付与されない
      Origin: https://fake-hantei.contents-rdb.com.evil.com
        https://fake-hantei.contents-rdb.com.evil.comからのリクエストにCORSヘッダーが付与されない
  未認証リクエストの挙動確認
    認証が必要なエンドポイントへの未認証リクエスト
      GET /idol_check_jobs はアクセスが拒否される（リダイレクトまたは403）
      GET /users はアクセスが拒否される（リダイレクトまたは403）
      POST /idol_check_jobs はアクセスが拒否される（リダイレクトまたは403）
  権限不足リクエストの挙動確認
    管理者権限が必要なエンドポイントへの一般ユーザーリクエスト
      GET /users は403 Forbiddenを返す
      DELETE /users/:id は403 Forbiddenを返す
```

## その他

### セキュリティ対策の多層防御アプローチ

| 防御層 | 説明 |
|--------|------|
| 同一オリジンポリシー | ブラウザがCORSヘッダーのないレスポンスをブロック |
| CSRF保護 | Rails標準の`protect_from_forgery`により、有効なCSRFトークンがないリクエストを拒否 |
| 認証必須 | `authenticate_user!`により、セッションCookieがないリクエストはログイン画面にリダイレクト |

### テストカバレッジ

| カテゴリ | テスト対象 | テスト数 |
|----------|-----------|----------|
| 認証API | GET /users/sign_in, POST /users/sign_in, DELETE /users/sign_out, GET /users/password/new, POST /users/password | 15 |
| ユーザー管理API | GET /users, GET /users/:id/edit, PATCH /users/:id, DELETE /users/:id, POST /users/:id/reset_password, GET /users/edit, PUT /users | 21 |
| アイドルチェックAPI | GET /idol_check_jobs, POST /idol_check_jobs, GET /idol_check_jobs/:id | 9 |
| プリフライトリクエスト | OPTIONS /idol_check_jobs, OPTIONS /users | 6 |
| 複数Origin確認 | malicious-site.com, attacker.example.com, localhost:8080, fake-hantei... | 4 |
| 未認証リクエスト | GET /idol_check_jobs, GET /users, POST /idol_check_jobs | 3 |
| 権限不足リクエスト | GET /users, DELETE /users/:id | 2 |

### 関連Issue

- #244 CORSの検証不備 > WebAPIはXMLHttpRequestなどCORS準拠の特定の機能のみから呼び出せるようにする
