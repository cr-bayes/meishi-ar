# 画面仕様書: SCR-001 ARカメラ画面

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 画面ID | SCR-001 |
| 画面名 | ARカメラ画面 |
| URL | /index.html（AR起動後の状態） |
| 対応機能 | FNC-001, FNC-002, FNC-003, FNC-004, FNC-005 |
| ワイヤーフレーム | [SCR-001_ARカメラ画面](../ワイヤーフレーム/SCR-001_ARカメラ画面.md) |

## 画面概要
スマートフォンのカメラ映像を全画面表示し、AR.jsによるマーカー認識を行う。
名刺上のARマーカーを検出すると、マーカー位置に追従してARコンテンツ（プロフィール情報、SNSリンクボタン等）を表示する。

## 画面表示仕様

### A-Frameシーン構成

| 要素 | A-Frame/HTML | 属性 | 備考 |
| --- | --- | --- | --- |
| シーン | `<a-scene>` | `embedded`, `arjs="sourceType: webcam; debugUIEnabled: false;"`, `vr-mode-ui="enabled: false"` | AR.jsのメインシーン |
| マーカー | `<a-marker>` | `type="pattern"`, `url="marker.patt"`, `smooth="true"`, `smoothCount=5`, `smoothTolerance=0.01` | カスタムパターンマーカー |
| カメラ | `<a-entity camera>` | - | AR.jsが自動管理 |

### ARコンテンツ仕様（マーカー子要素）

| No | コンテンツ | A-Frame要素 | position | scale | 詳細 |
| --- | --- | --- | --- | --- | --- |
| 1 | プロフィール写真 | `<a-image>` | 0 0.12 0 | 0.06 0.06 0.06 | src: プロフィール画像ファイル。回転: rotation="-90 0 0" |
| 2 | 名前テキスト | `<a-text>` | 0 0.07 0 | - | value: 名前文字列, color: #333333, align: center |
| 3 | 肩書きテキスト | `<a-text>` | 0 0.05 0 | - | value: 肩書き文字列, color: #666666, align: center, font-size: small |
| 4 | Webサイトボタン | `<a-entity>` | -0.04 0.02 0 | - | box(0.025x0.025x0.002) + text。class="clickable" |
| 5 | SNSボタン | `<a-entity>` | 0 0.02 0 | - | box(0.025x0.025x0.002) + text。class="clickable" |
| 6 | メールボタン | `<a-entity>` | 0.04 0.02 0 | - | box(0.025x0.025x0.002) + text。class="clickable" |

※ positionの単位はAR.jsのメートルスケール。名刺サイズ（91mm x 55mm）に対する相対配置。
※ rotation="-90 0 0" はマーカー平面に対して水平に表示するための回転。

### HTMLオーバーレイ要素

| No | 要素名 | HTML | 表示条件 | スタイル |
| --- | --- | --- | --- | --- |
| 1 | ガイドテキスト | `<div id="guide-text">` | マーカー未検出時 | 画面中央下部、半透明背景、白文字 |
| 2 | 戻るボタン | `<button id="back-btn">` | 常時 | 画面左下固定、半透明背景 |

## イベント仕様

### マーカー検出イベント

| イベント名 | 発火タイミング | 処理内容 |
| --- | --- | --- |
| markerFound | マーカーが検出された時 | ガイドテキストを非表示にする |
| markerLost | マーカーがフレームから外れた時 | ガイドテキストを再表示する |

### タップイベント

| 対象要素 | イベント | 処理内容 | 遷移先 |
| --- | --- | --- | --- |
| Webサイトボタン | click | `window.open(url, '_blank', 'noopener,noreferrer')` | 設定されたWebサイトURL |
| SNSボタン | click | `window.open(url, '_blank', 'noopener,noreferrer')` | 設定されたSNS URL |
| メールボタン | click | `window.location.href = 'mailto:...'` | メーラー起動 |
| 戻るボタン | click | カメラストリームを停止し、ランディング画面を表示 | SCR-002 |

### タップ検出の実装

AR.js/A-Frame上の3Dオブジェクトのタップ検出には以下の実装が必要：

```
<a-scene cursor="rayOrigin: mouse; fuse: false;">
```

- `rayOrigin: mouse` : マウス/タッチ位置からレイキャストを発射
- `fuse: false` : 注視（gaze）ベースのクリックを無効化
- 各クリック可能要素に `class="clickable"` を付与

## エラーハンドリング

| エラー条件 | 表示内容 | 動作 |
| --- | --- | --- |
| カメラアクセス拒否 | 「カメラへのアクセスが許可されていません」 | SCR-002に戻る |
| カメラ起動失敗 | 「カメラの起動に失敗しました」 | SCR-002に戻る |

## パフォーマンス考慮事項

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| カメラ解像度 | 640x480（デフォルト） | マーカー検出精度とパフォーマンスのバランス |
| smooth | true | 3Dコンテンツのジッターを軽減 |
| smoothCount | 5 | 過去5フレームの平均で位置を安定化 |
| smoothTolerance | 0.01 | 微小な位置変化を無視 |
| debugUIEnabled | false | デバッグUIを非表示にしてパフォーマンス向上 |
