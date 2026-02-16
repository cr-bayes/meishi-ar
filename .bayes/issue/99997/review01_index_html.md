# review01 - index.html

参照元: `.bayes/issue/99997/カスタムパターンマーカーでAR再構築とデプロイ.md`

## 関連コードPathの確認

### id=1: index.html - メインHTMLファイル

index.html
1 <!DOCTYPE html>
2 <html lang="ja">
...省略
274     <a-marker
275       id="ar-marker"
276       preset="hiro"
277       smooth="true"
278       smoothCount="5"
279       smoothTolerance="0.01"
280       emitevents="true"
281     >

**確認結果**: 現在 `preset="hiro"` が使用されている。カスタムパターンに変更するには `type="pattern" url="assets/k.patt.pat"` に変更が必要。

### id=2: assets/k.patt.pat - カスタムARパターンファイル

ファイル存在確認済み。AR.jsの.pattフォーマット（196行、16x16ピクセルのパターンデータ x 4方向 + 特徴量データ）。

### id=3: assets/k.png - カスタムマーカー画像

ファイル存在確認済み。テストパターン画像（カラーバー＋QRコード）が黒枠で囲まれたARマーカー画像。

### id=4: assets/profile.svg - プロフィール画像

既存ファイル。変更不要。

### ランディング画面の説明テキスト

index.html
228       <div class="step">
229         <div class="step-number">2</div>
230         <div class="step-text">名刺（Hiroマーカー）にスマホをかざす</div>
231       </div>

**確認結果**: ステップ2の説明テキストに「Hiroマーカー」と記載されている。カスタムマーカーへの変更に合わせて更新が必要。

## 修正の提案

| 箇所 | 現状 | 提案 |
| --- | --- | --- |
| L276 | `preset="hiro"` | `type="pattern" url="assets/k.patt.pat"` に変更（presetを削除） |
| L230 | `名刺（Hiroマーカー）にスマホをかざす` | `名刺にスマホをかざす` に変更 |
