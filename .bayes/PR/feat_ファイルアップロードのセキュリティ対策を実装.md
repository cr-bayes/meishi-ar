# feat: ファイルアップロードのセキュリティ対策を実装

## やったこと

ファイルアップロード機能のセキュリティを強化するため、以下の3つの対策を実装しました。

### 1. ファイルサイズ制限（10MB以下）
- `app/models/idol_check_job.rb`: `MAX_FILE_SIZE`定数、`file_size_within_limit`バリデーション追加
- `app/javascript/controllers/file_upload_controller.js`: フロントエンドでのサイズチェック追加
- `config/locales/models/idol_check_job/ja.yml`: エラーメッセージ追加
- `spec/models/idol_check_job_spec.rb`: テスト追加
- `spec/controllers/idol_check_jobs_controller_spec.rb`: テスト追加

### 2. ファイル拡張子のホワイトリスト（xlsxのみ）
- `app/models/idol_check_job.rb`: `ALLOWED_EXTENSIONS`定数、`file_extension_allowed`バリデーション追加
- `app/models/idol_check_job.rb`: `ALLOWED_CONTENT_TYPES`定数、`file_content_type_allowed`バリデーション追加
- `app/javascript/controllers/file_upload_controller.js`: フロントエンドでの拡張子チェック追加
- `app/views/idol_check_jobs/index.html.slim`: `accept: '.xlsx'`属性追加
- `config/locales/models/idol_check_job/ja.yml`: エラーメッセージ追加
- `spec/models/idol_check_job_spec.rb`: テスト追加

### 3. マジックバイト検証（バイナリレベルでXLSX形式を確認）
- `app/models/idol_check_job.rb`: `XLSX_MAGIC_BYTES`定数、`file_magic_bytes_valid`バリデーション追加
- `app/controllers/idol_check_jobs_controller.rb`: `valid_xlsx_magic_bytes?`メソッド追加
- `config/locales/models/idol_check_job/ja.yml`: エラーメッセージ追加
- `spec/models/idol_check_job_spec.rb`: テスト追加
- `spec/fixtures/files/fake_xlsx.txt`: 異常系テスト用ダミーファイル作成

## やらないこと

無し

## できるようになること（ユーザ目線）

無し（内部的なセキュリティ強化のため、ユーザー体験に変化はありません）

## できなくなること（ユーザ目線）

- 10MBを超えるファイルのアップロード
- xlsx形式以外のファイルのアップロード

## 動作確認

### 自動テスト
```bash
docker compose exec app bundle exec rspec spec/models/idol_check_job_spec.rb
```

**結果**: 18 examples, 0 failures

```
IdolCheckJob
  バリデーション
    ファイルサイズ制限
      10MB以下のファイルの場合
        バリデーションが通ること
      10MBを超えるファイルの場合
        バリデーションエラーになること
      ファイルが添付されていない場合
        ファイル存在のバリデーションエラーになること
    ファイル拡張子制限
      .xlsxファイルの場合
        バリデーションが通ること
      .xlsx以外のファイルの場合
        バリデーションエラーになること
      .txtファイルの場合
        バリデーションエラーになること
    Content-Type制限
      正しいContent-Typeの場合
        バリデーションが通ること
      不正なContent-Typeの場合
        バリデーションエラーになること
    マジックバイト検証
      正しいXLSXファイルの場合
        バリデーションが通ること
      マジックバイトが不正なファイルの場合
        バリデーションエラーになること
    定数
      MAX_FILE_SIZEが10MBであること
      ALLOWED_EXTENSIONSが.xlsxのみであること
      ALLOWED_CONTENT_TYPESが正しいこと
      XLSX_MAGIC_BYTESが正しいこと
```

### 手動確認
| ケース | 操作 | 期待結果 | 結果 |
|--------|------|----------|------|
| 正常系 | 10MB以下の正規xlsxファイルをアップロード | アップロード成功 | OK |
| サイズ超過 | 10MB超のファイルをアップロード | フロントエンドでアラート表示 | OK |
| 不正拡張子 | .xlsx以外のファイルをアップロード | フロントエンドでアラート表示 | OK |
| 偽装ファイル | 拡張子を.xlsxに偽装したファイルをアップロード | バックエンドでエラー | OK |

## その他

### セキュリティ対策の多層防御アプローチ

| レイヤー | 対策 |
|----------|------|
| ブラウザ | `accept`属性でファイル選択を制限 |
| フロントエンド | JavaScript で拡張子・サイズチェック |
| バックエンド | モデルで拡張子・Content-Type・サイズ・マジックバイトをバリデーション |

### マジックバイトについて
- XLSXファイルはZIPアーカイブ形式のため、マジックバイトは`\x50\x4B\x03\x04`（ASCII: "PK\x03\x04"）
- ファイルの先頭4バイトを読み取り、期待されるマジックバイトと比較することで、拡張子偽装攻撃を防止
