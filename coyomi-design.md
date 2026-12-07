# coyomi 基本設計書

## 1. プロジェクト概要

### コンセプト

個人サロン、カフェ、教室、フリーランスなどのスモールビジネスオーナー（特に女性オーナーを中心としたInstagram・Threadsユーザー）が、**スマホから1分で大人可愛い・オシャレな営業日カレンダー画像を作成・書き出しできる** Webアプリ。

### 解決する課題

* 毎月Canvaなどで日付や枠をチマチマ修正するのが面倒
* デザインに自信がなく、自由配置だと逆にバランスが崩れてしまう
* Instagramフィード・ストーリー・Threadsそれぞれに合う比率で作り直す手間がかかる

### MVP（Phase 1）のゴール

* **ログイン不要**でアクセスしてすぐ作成〜画像書き出しまで完結できる状態にする
* クラウド保存（DB）は持たず、設定はブラウザの `localStorage` で完結させる
* 将来の課金（ウォーターマーク解除）を見据え、**Google SSO（ステートレス認証）の下地**と、デザインを邪魔しないクレジット表記（`coyomi · @bagutori_mushi`）を組み込んだ状態で本番デプロイまでやり切る

---

## 2. 機能要件

### Phase 1（MVP：実装する機能）

1. **カレンダー設定・日付ステータス入力**
   * 年・月の切り替え（デフォルトは当月、月末20日以降は翌月を初期表示する等の配慮も可）
   * 日曜始まり / 月曜始まりの切り替え
   * 日本の祝日自動判定（祝日カラー反映）
   * スタンプ方式でのステータス塗り分け（ステータスを選んで日付をタップするだけ）
     * `定休日（Close）`
     * `予約満席（Full / ×）`
     * `残りわずか（Few / △）`
     * `空きあり（Open / ○）`（※任意表示）
     * `時間短縮・変則（Custom / ☆）`

2. **写真設定（任意）**
   * 端末から画像を1枚アップロード（未選択でもオシャレに成立する設計）
   * 枠に合わせた自動中央トリミング（`object-fit: cover` 相当のCanvas描画）
   * 写真の明るさ・暗さオーバーレイ調整（文字を重ねるレイアウト時の視認性確保）

3. **テキスト・アカウント情報設定**
   * SNSメンション（例：`@salon_name`）＋ アイコン種別選択（Instagram / Threads / なし）
   * タイトル（デフォルトは `2026.12` や `December 2026` など自動生成、編集可）
   * コメント・お知らせ欄（営業時間、予約方法、ひとことメモ。複数行対応）

4. **レイアウト選択（固定テンプレート方式）**
   * 自由配置は採用せず、バランス調整済みのテンプレートから選択

5. **カラーテーマ選択（プリセット方式）**
   * 季節感のある12カラー ＋ 定番ニュートラルカラー2種からワンタップ切り替え

6. **ウォーターマーク（クレジット表記）描画**
   * 無料利用時は、画像やカレンダーの視認性を邪魔しない控えめな位置に `coyomi · @bagutori_mushi` を自動描画

7. **Google SSO（任意ログイン・DB不要）**
   * ログインしなくても全機能が利用可能
   * ヘッダー右上に「Googleでログイン」ボタンを配置（ログイン後はアイコン＋ログアウトメニュー表示）
   * 将来の課金ユーザー判定の受け皿として実装（MVP時点では環境変数ホワイトリストで管理者アカウントのみ透かし非表示の動作確認が可能）

8. **書き出し（エクスポート）＆ ローカル保存**
   * SNS別のアスペクト比選択・高解像度PNG生成
   * スマホ向けに「長押し保存用モーダル」および「Web Share API」対応
   * `localStorage` にメンション・コメント・お気に入りテーマ等を自動保存（クラウド保存なし）

### Phase 2以降（MVPでは実装しない機能）

* Stripe決済連携（サブスクまたは買い切り）による課金機能
* 課金済みGoogle SSOアカウントでのウォーターマーク非表示（ON/OFFトグル解放）
* 課金ユーザー限定カラー・フォント・レイアウト追加
* 要素のドラッグ＆ドロップによる自由配置
* 写真からのスポイト色抽出・完全自由カラーピッカー

---

## 3. デザイン・クリエイティブ仕様

### 3.1 出力サイズ・アスペクト比

SNSの最新推奨サイズに合わせて高解像度（横幅1080px基準）でCanvas生成する。

| 用途 | 比率 | 出力解像度 (px) | 備考 |
| :--- | :--- | :--- | :--- |
| Instagram フィード（縦長） | `4:5` | `1080 × 1350` | デフォルト推奨 |
| Instagram 正方形 | `1:1` | `1080 × 1080` | グリッド統一用 |
| Instagram ストーリーズ | `9:16` | `1080 × 1920` | 上下にUI被り回避のセーフエリア確保 |
| Threads 推奨縦長 | `3:4` | `1080 × 1440` | タイムラインで大きく綺麗に見える比率 |

### 3.2 レイアウトテンプレート（4パターン）

※写真が未選択の場合は、自動的に写真エリアを省略してカレンダーと余白を美しく再配置する。

1. **Split Top（上写真・下カレンダー）**
   * 上部35〜40%に写真（角丸 or フルブリード）、下部にカレンダーとコメント・メンションを配置。一番使いやすい王道構成。
2. **Photo Card（全面写真＋透過カード）**
   * 背景全面に写真（薄いオーバーレイ付き）、中央に角丸の半透明カードを置いてカレンダーとコメントを表示。雰囲気重視のサロン・カフェ向け。
3. **Editorial（タイポグラフィ重視・余白広め）**
   * 大きな月表示（`12 / DEC`）を左上に配置し、写真を小窓（ポラロイド風や角丸サムネ）で添える雑誌風デザイン。写真なしでも最も映える。
4. **Simple Minimal（シンプル・情報優先）**
   * 装飾を極力削ぎ落とし、カレンダーの視認性とコメントの読みやすさに全振りした構成。

### 3.3 ウォーターマーク（クレジット表記）デザイン仕様

「広告っぽい邪魔な透かし」ではなく、**雑誌やポスターの奥付（フッタークレジット）のようにデザインに溶け込む佇まい**を目指す。

* **表記フォーマット:** `coyomi · @bagutori_mushi`
* **配置ルール:**
  * `1:1` / `4:5` / `3:4`：画像最下部の中央または右下（下端から `28px〜36px` の余白エリア内。カレンダーやコメント領域とは絶対に被らない位置）
  * `9:16`（ストーリー）：Instagram下部の返信バー・上部アカウント表示と被らないセーフエリア内（メインカード直下の余白に小さく配置）
* **タイポグラフィ:**
  * フォントサイズ：`18px〜20px`（1080px幅に対して極小・上品なサイズ感）
  * 字間（letter-spacing）：やや広め（スタイリッシュに見せるため）
  * カラー・透明度：テーマの `textMuted`（背景が暗い写真やダークテーマ時は白 `#FFFFFF`）をベースに `globalAlpha = 0.5` 程度で馴染ませる
* **表示制御:**
  * 未ログイン / 無料ユーザー：常時表示（編集不可）
  * 課金済みGoogle SSOユーザー（Phase 2）：非表示（またはエディタ上で表示ON/OFFトグルを解放）

### 3.4 カラーパレット（季節感12色 ＋ 定番2色）

各テーマは「背景色 (`bg`)」「カード/サブ背景 (`surface`)」「メイン文字色 (`text`)」「補助文字色 (`textMuted`)」「定休日アクセント (`closed`)」「満席アクセント (`full`)」「空き/強調 (`accent`)」の7トークンで管理する。

| ID | テーマ名 | イメージ | 背景 (`bg`) | 文字 (`text`) | 定休日 (`closed`) | 満席 (`full`) | アクセント (`accent`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `jan` | 1月：雪白と椿 | 凛とした冬・和モダン | `#F7F6F2` | `#2B2B2B` | `#B85050` | `#8C8C8C` | `#C7A252` |
| `feb` | 2月：カカオ＆クリーム | 温かみのあるラテ | `#F3ECE6` | `#4A3728` | `#A66A53` | `#9E8B7E` | `#C99E7A` |
| `mar` | 3月：桜かすみ | くすみピンク・春先 | `#FAF2F2` | `#4A3B3D` | `#D48A94` | `#A39295` | `#8FA68E` |
| `apr` | 4月：若葉とリネン | 爽やかな新緑・ナチュラル | `#F4F6F0` | `#333D32` | `#7A9A78` | `#949C93` | `#C4A46C` |
| `may` | 5月：ミモザの陽だまり | 柔らかなイエロー | `#FCF9EE` | `#423B2B` | `#D9B24C` | `#9E9685` | `#7E9680` |
| `jun` | 6月：紫陽花の雨 | くすみブルー・静けさ | `#F0F4F8` | `#2E3A47` | `#6E8CA8` | `#8E9BA8` | `#9B86A8` |
| `jul` | 7月：海辺のソーダ | 透明感のある夏ブルー | `#EEF7F8` | `#254147` | `#4FA3B0` | `#88A3A8` | `#E09F67` |
| `aug` | 8月：サンセットサンド | 砂浜・テラコッタ | `#F9F2EA` | `#453226` | `#CC6B49` | `#A38E80` | `#E0A458` |
| `sep` | 9月：いちじくと月夜 | 落ち着いたモーブ | `#F5F0F3` | `#3D3038` | `#945C73` | `#998A93` | `#BFA065` |
| `oct` | 10月：金木犀と琥珀 | 秋のキャメル・オレンジ | `#FAF3E8` | `#453322` | `#C97A34` | `#9C8A78` | `#6E7D5B` |
| `nov` | 11月：モカと落ち葉 | 深いブラウン・大人シック | `#EFEAE4` | `#382D26` | `#8C5843` | `#94887F` | `#A88B67` |
| `dec` | 12月：モミの木と聖夜 | ダークグリーン×ゴールド | `#1F2D27` | `#F2EFE9` | `#C95B5B` | `#7D8C84` | `#D4B46A` |
| `classic_white` | 定番：ミニマルホワイト | 迷ったらこれ・洗練モノトーン | `#FFFFFF` | `#222222` | `#D96B6B` | `#A0A0A0` | `#222222` |
| `classic_greige` | 定番：サロン・グレージュ | 美容・ネイル系王道 | `#F2EFEA` | `#46403B` | `#B88A7D` | `#9E9790` | `#85786E` |

---

## 4. 画面・UI設計（スマホファースト）

ターゲットの8〜9割はスマートフォンからの利用を想定し、**「画面上部で完成イメージを見ながら、下部で片手操作できる」** 1画面完結型UIとする。

### レイアウト構成（モバイル）

1. **ヘッダー（コンパクト固定）**
   * 左：`coyomi` ロゴ
   * 右：Googleログインボタン（ログイン済みの場合は丸アイコン＋メニュー）＆「画像を保存」ボタン
2. **プレビューエリア（画面上部 40〜45%）**
   * 選択中のアスペクト比に合わせて自動フィット表示
   * 設定変更・ウォーターマーク表示がリアルタイムに反映される
3. **エディタエリア（画面下部 55〜60%・タブ切り替え）**
   * **Tab 1：日付**
     * 年月切り替え（`< 2026年12月 >`）＋ 週始まり切替
     * ステータス選択パレット（`[定休日] [満席] [残りわずか] [消しゴム]`）
     * タップ用の操作ミニカレンダー（スタンプ感覚でポンポン押せる）
   * **Tab 2：デザイン**
     * SNSサイズ選択チップ（`IGフィード` `正方形` `ストーリー` `Threads`）
     * レイアウト選択カード（4種）
     * カラーテーマ選択（丸いスウォッチをグリッド表示）
     * ※課金ユーザーログイン時のみ「クレジット表記（ウォーターマーク）を非表示にする」トグルを表示
   * **Tab 3：写真・文字**
     * 写真アップロード（＋削除ボタン、明度調整スライダー）
     * メンション入力（`@xxxx`）＋ SNSアイコン選択
     * タイトル・コメント入力エリア

※PC表示時は「左：プレビュー固定」「右：エディタパネル」の2カラム構成に自動切り替え。

---

## 5. 技術アーキテクチャ

### 構成方針

* **Next.js 16（App Router）一本で完結**させる（1リポジトリ・Vercel単体デプロイ）。
* **別立てのNode.jsバックエンドサーバー（Express / Fastify等）は構築しない。** Google SSOや将来の課金判定などサーバー側が必要な処理は、Next.jsの **Route Handlers（`src/app/api/...`）** と **Server Components** 内で完結させる。

### 技術スタック

* **Framework:** Next.js 16（App Router / React / TypeScript）
* **Styling:** Tailwind CSS ＋ `lucide-react`（アイコン）
* **Auth（Google SSO・DB不要）:** **Better Auth（ステートレスモード）**
  * *選定理由:* DBアダプタを渡さず署名・暗号化Cookieのみでセッションを保持できるため、クラウドDB維持コストゼロでGoogle SSOを完結できる。将来Stripe課金＋DB（Neon / PostgreSQL等）を導入する際もそのままシームレスに拡張可能。
* **Date / Holiday:** `date-fns` ＋ `@holiday-jp/holiday_jp`
* **Image Rendering:** **HTML5 Canvas API（ネイティブ描画）**
  * *選定理由:* iOS SafariでのWebフォント欠落・画像CORSエラー・レイアウト崩れを防ぎ、どの端末でも100%同一の高解像度PNGを安定出力するため。
* **Hosting:** Vercel（フロントエンド＋Route Handlersのサーバーレス実行）

### 認証・課金判定フロー（Phase 1 → Phase 2 の拡張性）

* **Phase 1（MVP・DBなし）:**
  * Better Auth でGoogleログインを実装。ユーザー入力データ（カレンダーや店舗名）はサーバーに一切送らず `localStorage` に保存。
  * Server Component（またはAPI）側でログイン中のメールアドレスを参照し、環境変数 `PRO_EMAIL_ALLOWLIST`（開発者やテスト協力者のGmail）に含まれる場合のみ `isPro: true` を返す。
* **Phase 2（課金導入後）:**
  * `isPro` の判定元を環境変数から「Stripe Customerステータス（またはNeon PostgreSQLの `subscriptions` テーブル）」に差し替えるだけで、フロントエンドやCanvas描画ロジックを変更せずに課金によるウォーターマーク解除がそのまま稼働する。

### ディレクトリ構成案（Next.js 16 App Router）

```text
src/
├── app/
│   ├── api/
│   │   └── auth/
│   │       └── [...all]/route.ts  # Better Auth APIハンドラ（Route Handler）
│   ├── layout.tsx                 # Google Fonts読み込み（Noto Sans JP, Cormorant Garamond等）
│   ├── page.tsx                   # メインエディタ画面（セッション・isPro状態を渡す）
│   └── globals.css
├── components/
│   ├── Header.tsx                 # coyomiロゴ・Google SSOボタン・保存ボタン
│   ├── PreviewCanvas.tsx          # Canvasリアルタイムプレビューコンポーネント
│   ├── ExportModal.tsx            # 画像生成・スマホ長押し保存/ダウンロード用モーダル
│   └── editor/
│       ├── DateTab.tsx            # カレンダー入力・スタンプパレット
│       ├── DesignTab.tsx          # サイズ・レイアウト・カラー選択（＋Pro透かし切替）
│       └── ContentTab.tsx         # 写真・メンション・コメント入力
├── constants/
│   ├── app.ts                     # アプリ名("coyomi")・ウォーターマーク文言("coyomi · @bagutori_mushi")
│   ├── themes.ts                  # 14種類のカラーパレット定義
│   ├── layouts.ts                 # レイアウト定義・サイズ定義
│   └── statuses.ts                # 日付ステータス（定休日・満席等）のラベル・記号定義
├── lib/
│   ├── auth.ts                    # Better Auth サーバー設定（Google OAuth・ステートレス）
│   ├── auth-client.ts             # Better Auth クライアントフック
│   ├── entitlement.ts             # isPro判定ロジック（MVPはAllowlist、Phase 2でStripe/DB化）
│   ├── calendar.ts                # 月の日付配列生成・祝日判定ロジック
│   ├── canvasRenderer.ts          # Canvas描画コアロジック（各レイアウト＋ウォーターマーク描画）
│   └── storage.ts                 # localStorage 保存・復元ヘルパー
└── types/
    └── calendar.ts                # 型定義
```

---

## 6. データ構造（TypeScript型定義）

```typescript
export type AspectRatioId = 'ig_feed' | 'ig_square' | 'ig_story' | 'threads';

export type LayoutId = 'split_top' | 'photo_card' | 'editorial' | 'minimal';

export type DayStatus = 'none' | 'closed' | 'full' | 'few' | 'open' | 'custom';

export type SnsType = 'instagram' | 'threads' | 'none';

export interface ColorTheme {
  id: string;
  name: string;
  seasonMonth?: number; // 1〜12（現在の月に合わせておすすめ表示可能）
  colors: {
    bg: string;
    surface: string;
    text: string;
    textMuted: string;
    closed: string;
    full: string;
    accent: string;
  };
}

export interface CalendarConfig {
  // カレンダー設定
  year: number;
  month: number; // 1 - 12
  startDay: 'sun' | 'mon';
  dayStatuses: Record<number, DayStatus>; // key: 日(1~31)
  showLegend: boolean; // 下部に「● 定休日 / × 満席」の凡例を出すか

  // デザイン設定
  aspectRatio: AspectRatioId;
  layoutId: LayoutId;
  themeId: string;

  // コンテンツ設定
  imageDataUrl: string | null; // Base64 or ObjectURL（localStorageには保存しない）
  imageOverlayOpacity: number; // 0.0 - 0.6（Photo Card用）
  snsType: SnsType;
  mention: string; // 例: "@salon_name"
  customTitle: string; // 空の場合は自動で "2026.12" 等を描画
  comment: string;

  // 出力オプション
  hideWatermark: boolean; // isPro === true のユーザーのみ有効化可能
}

export interface RenderOptions {
  /** 最終的にウォーターマークを描画するかどうか（!isPro || !config.hideWatermark） */
  showWatermark: boolean;
  watermarkText: string; // "coyomi · @bagutori_mushi"
}
```

---

## 7. Canvas描画・実装上の重要ポイント

1. **Webフォントの読み込み待機**
   * Canvas描画時にフォントが未ロードだとOS標準フォントにフォールバックしてしまうため、描画前に `await document.fonts.ready` を実行する。
   * 英字（月名・数字・ウォーターマーク）に上品なセリフ体またはクリーンなサンセリフ体（例：`Cormorant Garamond` / `Plus Jakarta Sans`）、日本語に可読性の高い `Zen Kaku Gothic New` や `Noto Sans JP` を組み合わせる。
2. **画像の `object-fit: cover` 再現**
   * Canvasの `drawImage` には `cover` 機能がないため、元画像と描画先矩形のアスペクト比を比較して中央クロップ座標を計算するユーティリティ関数を用意する。
3. **複数行コメントの自動折り返し**
   * Canvasの `fillText` は自動改行されないため、改行コード（`\n`）での分割＋指定幅を超えた場合の文字折り返し処理を共通関数化する。
4. **ウォーターマークの視認性と控えめさの両立**
   * 全面写真レイアウト（`Photo Card`）など背景が写真になるケースでは、ウォーターマークの可読性を保ちつつ主張しすぎないよう、薄いドロップシャドウ（`shadowBlur: 4, shadowColor: 'rgba(0,0,0,0.25)'`）を添えるか、カード内最下部の余白に収める。
5. **iOS Safariでの画像保存UX**
   * iOS Safariでは `<a download>` が意図通り写真アプリに保存されにくいケースがある。
   * 「書き出し」ボタンを押したら **プレビューモーダルに生成した `<img>`（DataURL）を表示** し、「画像をダウンロード」ボタン＋「スマホの方は画像を長押しして『写真に保存』もできます」のガイド、さらに `navigator.share`（対応端末のみ）を併設する。
6. **`localStorage` の容量対策**
   * アップロードされた写真データ（Base64）はサイズが大きく `localStorage` の上限（約5MB）を圧迫するため、保存対象はテキスト・テーマ・レイアウト設定のみに絞る。

---

## 8. 環境変数（Vercel設定予定）

```env
BETTER_AUTH_SECRET="ランダムな32文字以上の文字列"
BETTER_AUTH_URL="https://coyomi.vercel.app"
GOOGLE_CLIENT_ID="Google Cloud Consoleで取得したクライアントID"
GOOGLE_CLIENT_SECRET="Google Cloud Consoleで取得したシークレット"

# MVP時点のテスト・開発者用（カンマ区切りで指定したメールのみPro扱い＝透かし解除可能）
PRO_EMAIL_ALLOWLIST="your-email@gmail.com"
```

---

## 9. 開発マイルストーン（目安：7〜10日）

| Step | 内容 | 目安 |
| :--- | :--- | :--- |
| **Step 1** | プロジェクト初期化（Next.js 16 + Tailwind + date-fns + holiday_jp）、型定義・定数作成 | 1日 |
| **Step 2** | カレンダーロジック実装 ＋ 基本レイアウト（`minimal` / `split_top`）＋ `coyomi · @bagutori_mushi` ウォーターマーク描画実装 | 2日 |
| **Step 3** | スマホ向けUI実装（プレビュー ＋ 3タブのエディタ ＋ スタンプ入力） | 2日 |
| **Step 4** | 残りレイアウト（`photo_card` / `editorial`）＋ 季節カラー14種 ＋ 画像アップロード対応 | 2日 |
| **Step 5** | Google SSO（Better Authステートレス）実装 ＋ `PRO_EMAIL_ALLOWLIST` による透かし切替確認 | 1日 |
| **Step 6** | エクスポートモーダル（iOS Safari実機検証）、`localStorage` 自動保存、OGP設定、Vercelデプロイ・SNS公開 | 1〜2日 |