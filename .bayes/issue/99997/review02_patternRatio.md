# review02 - patternRatio設定

参照元: `.bayes/issue/99997/カスタムパターンマーカーでAR再構築とデプロイ.md`

## 関連コードPathの確認

### id=1: index.html - a-sceneのarjs属性

index.html
1 <!DOCTYPE html>
2 <html lang="ja">
...省略
261   <a-scene
262     id="ar-scene"
263     class="a-scene-hidden"
264     embedded
265     arjs="sourceType: webcam; debugUIEnabled: false;"
266     vr-mode-ui="enabled: false"
267     renderer="logarithmicDepthBuffer: true; antialias: true"
268     cursor="rayOrigin: mouse; fuse: false;"
269   >

**確認結果**: L265の`arjs`属性に`patternRatio`が未設定。デフォルト値は0.5。

### id=2: assets/k.patt.pat

パターンファイルは既にpatternRatio=0.9で生成されたものと想定。
arjs属性のpatternRatioをパターンファイル生成時と一致させる必要がある。

## 修正の提案

| 箇所 | 現状 | 提案 |
| --- | --- | --- |
| L265 | `arjs="sourceType: webcam; debugUIEnabled: false;"` | `arjs="sourceType: webcam; debugUIEnabled: false; patternRatio: 0.9;"` に変更 |
