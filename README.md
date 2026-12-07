# coyomi

個人サロン、カフェ、教室、フリーランスなどのスモールビジネスオーナーが、**スマホから1分で大人可愛い・オシャレな営業日カレンダー画像を作成・書き出しできる** Web アプリケーションです。

## 特徴・コンセプト

- **ログイン不要・DB不要ですぐ使える**: アクセスしてすぐ作成〜画像書き出しまで完結。入力内容はブラウザの `localStorage` に自動保存されます。
- **スマホファーストの1画面完結 UI**: 上部で完成イメージをリアルタイムプレビューしながら、下部のタブ（日付 / デザイン / 写真・文字）で片手操作できます（PCでは2カラム表示）。
- **失敗しない固定テンプレート設計**: 自由配置ではなくバランス調整済みのテンプレートと季節感あるカラーパレットから選ぶだけで整ったデザインに仕上がります。

## 主な機能（Phase 1 / MVP）

- **カレンダー設定・スタンプ入力**
  - 年・月の切り替え、日曜始まり / 月曜始まりの切り替え
  - 日本の祝日自動判定（`@holiday-jp/holiday_jp`）
  - スタンプ方式でのステータス塗り分け（定休日 / 予約満席 / 残りわずか / 空きあり / 時間短縮・変則）
- **写真・テキスト設定**
  - 画像アップロード（枠に合わせた自動中央トリミング、オーバーレイの明暗調整）
  - SNS メンション（Instagram / Threads / なし）、タイトル、複数行コメント入力
- **レイアウトテンプレート（4パターン）**
  - `Split Top`（上写真・下カレンダー）
  - `Photo Card`（全面写真＋透過カード）
  - `Editorial`（タイポグラフィ重視・余白広め）
  - `Simple Minimal`（シンプル・情報優先）
- **カラーテーマ（全14種）**
  - 季節感のある12ヶ月カラー ＋ 定番ニュートラルカラー2種（ミニマルホワイト / サロン・グレージュ）
- **SNS 最適化の高解像度 PNG 書き出し**
  - Instagram フィード（`4:5` / `1080 × 1350`）
  - Instagram 正方形（`1:1` / `1080 × 1080`）
  - Instagram ストーリーズ（`9:16` / `1080 × 1920`）
  - Threads 推奨縦長（`3:4` / `1080 × 1440`）
  - iOS Safari 向けの長押し保存用モーダル・Web Share API 対応
- **クレジット表記・Google SSO 下地**
  - 無料利用時は `coyomi · @bagutori_mushi` のクレジット表記を控えめに描画
  - Better Auth（ステートレスモード）による Google SSO の下地（MVP では環境変数 `PRO_EMAIL_ALLOWLIST` による透かし非表示確認に対応）

## 技術スタック

- **Framework**: Next.js 16（App Router / React 19 / TypeScript）
- **Styling**: Tailwind CSS v4 / `lucide-react`
- **Date / Holiday**: `date-fns` / `@holiday-jp/holiday_jp`
- **Image Rendering**: HTML5 Canvas API（ネイティブ描画）
- **Auth（設計）**: Better Auth（ステートレスモード・Google OAuth）
- **Hosting（予定）**: Vercel

## ローカル開発の始め方

### 1. 開発サーバーの起動

```bash
npm run dev
# または yarn dev / pnpm dev / bun dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開いて確認できます。

### 2. その他のスクリプト

```bash
npm run build   # 本番ビルド
npm run start   # 本番サーバー起動
npm run lint    # ESLint 実行
```

## 環境変数

Google SSO や開発者向けの透かし非表示機能を利用する場合は、`.env.local` 等に以下を設定します。

```env
BETTER_AUTH_SECRET="ランダムな32文字以上の文字列"
BETTER_AUTH_URL="http://localhost:3000"
GOOGLE_CLIENT_ID="Google Cloud Consoleで取得したクライアントID"
GOOGLE_CLIENT_SECRET="Google Cloud Consoleで取得したシークレット"

# MVP時点のテスト・開発者用（カンマ区切りで指定したメールのみPro扱い＝透かし解除可能）
PRO_EMAIL_ALLOWLIST="your-email@gmail.com"
```

## ドキュメント

- [coyomi 基本設計書](./coyomi-design.md)
