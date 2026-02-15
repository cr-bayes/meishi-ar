# 機能仕様書: FNC-002 ARコンテンツ表示

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 機能ID | FNC-002 |
| 機能名 | ARコンテンツ表示 |
| 対応画面 | SCR-001 ARカメラ画面 |
| 優先度 | 必須 |
| 依存機能 | FNC-001（カメラ起動・マーカー認識） |

## 機能概要
マーカーが検出された際に、名刺の上にARコンテンツ（プロフィール写真、名前、肩書き、SNSリンクボタン）をA-Frameの3D空間内に表示する。コンテンツはマーカーの位置・回転に追従する。

## 表示コンテンツ一覧

| No | コンテンツ | 種類 | 内容例 | 必須/任意 |
| --- | --- | --- | --- | --- |
| 1 | プロフィール写真 | 画像 | 名刺の持ち主の顔写真 | 任意 |
| 2 | 名前 | テキスト | 「山田 太郎」 | 必須 |
| 3 | 肩書き | テキスト | 「エンジニア / 株式会社○○」 | 任意 |
| 4 | Webサイトリンク | ボタン | 「Web」→ https://example.com | 任意 |
| 5 | SNSリンク | ボタン | 「X」→ https://x.com/username | 任意 |
| 6 | メールリンク | ボタン | 「Mail」→ mailto:user@example.com | 任意 |

## A-Frame実装仕様

### プロフィール写真

```html
<a-image
  src="#profile-photo"
  width="0.04"
  height="0.04"
  position="0 0.12 0"
  rotation="-90 0 0"
></a-image>
```

| 属性 | 値 | 説明 |
| --- | --- | --- |
| src | #profile-photo | `<a-assets>`内で定義した画像のID |
| width / height | 0.04 / 0.04 | 4cm x 4cm |
| position | 0 0.12 0 | マーカー中心から12cm上方 |
| rotation | -90 0 0 | マーカー平面と平行に表示 |

### 名前テキスト

```html
<a-text
  value="山田 太郎"
  color="#333333"
  align="center"
  width="0.15"
  position="0 0.07 0"
  rotation="-90 0 0"
></a-text>
```

| 属性 | 値 | 説明 |
| --- | --- | --- |
| value | 設定値 | 名刺の持ち主の名前 |
| color | #333333 | 濃いグレー |
| align | center | 中央揃え |
| width | 0.15 | テキスト幅（15cm） |
| position | 0 0.07 0 | マーカー中心から7cm上方 |

### 肩書きテキスト

```html
<a-text
  value="エンジニア / 株式会社○○"
  color="#666666"
  align="center"
  width="0.15"
  position="0 0.05 0"
  rotation="-90 0 0"
></a-text>
```

### リンクボタン（共通構造）

```html
<a-entity
  position="-0.04 0.02 0"
  rotation="-90 0 0"
  class="clickable"
  data-url="https://example.com"
  data-link-type="website"
>
  <a-box
    width="0.025"
    height="0.025"
    depth="0.002"
    color="#007AFF"
    opacity="0.9"
  ></a-box>
  <a-text
    value="Web"
    color="#FFFFFF"
    align="center"
    width="0.08"
    position="0 0 0.002"
  ></a-text>
</a-entity>
```

### リンクボタン配置

| ボタン | position | data-url | data-link-type | ラベル | ボタン色 |
| --- | --- | --- | --- | --- | --- |
| Webサイト | -0.04 0.02 0 | https://example.com | website | Web | #007AFF |
| SNS(X) | 0 0.02 0 | https://x.com/username | sns | X | #000000 |
| メール | 0.04 0.02 0 | mailto:user@example.com | email | Mail | #34C759 |

## アセット定義

```html
<a-assets>
  <img id="profile-photo" src="assets/profile.jpg" />
</a-assets>
```

| アセットID | ファイルパス | 形式 | 推奨サイズ | 備考 |
| --- | --- | --- | --- | --- |
| profile-photo | assets/profile.jpg | JPEG/PNG | 256x256px | 正方形にクロップ |

## 表示・非表示制御

| 状態 | ARコンテンツ | ガイドテキスト |
| --- | --- | --- |
| マーカー未検出 | 非表示（A-Frameが自動制御） | 表示 |
| マーカー検出中 | 表示（マーカー位置に追従） | 非表示 |
| マーカーロスト | 非表示（A-Frameが自動制御） | 表示 |

※ AR.jsのマーカーベーストラッキングでは、`<a-marker>`の子要素は自動的にマーカーの検出/ロストに連動して表示/非表示が切り替わる。

## コンテンツ設定（データ構造）

初期バージョンではHTMLにハードコードする。将来的にはJSON設定ファイルから読み込む拡張を想定。

```javascript
// 将来の拡張を見据えた設定データ構造（参考）
const profileData = {
  name: "山田 太郎",
  title: "エンジニア / 株式会社○○",
  photo: "assets/profile.jpg",
  links: [
    { type: "website", label: "Web", url: "https://example.com", color: "#007AFF" },
    { type: "sns", label: "X", url: "https://x.com/username", color: "#000000" },
    { type: "email", label: "Mail", url: "mailto:user@example.com", color: "#34C759" }
  ]
};
```

## テスト観点

| No | テスト項目 | 期待結果 |
| --- | --- | --- |
| 1 | マーカー検出時にARコンテンツが表示される | プロフィール写真、名前、肩書き、リンクボタンが表示される |
| 2 | コンテンツがマーカー位置に追従する | マーカーを動かすとコンテンツも追従する |
| 3 | テキストが読める | 名前・肩書きテキストが判読可能なサイズで表示される |
| 4 | プロフィール写真が表示される | 指定した画像ファイルが正しく表示される |
| 5 | リンクボタンが3つ表示される | Web、X、Mailの3ボタンが並んで表示される |
| 6 | マーカーロスト時にコンテンツが非表示になる | マーカーをフレーム外に移動するとコンテンツが消える |
