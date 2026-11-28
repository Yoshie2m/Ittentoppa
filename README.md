# 一点突破 (Ittentoppa)

志望校の過去問傾向と日々の学習状況を分析し、合格に直結する「弱点単元」の類題をピンポイントで出題・攻略する中学受験対策アプリケーション。

## 🎯 コンセプト・コア機能

- **過去問傾向の自動分析 (`exam-analysis`)**: 志望校の過去問データから単元別の出題頻度・傾向を数値化。
- **AIによる類題生成 (`question-generation`)**: 過去問の出題形式・難易度を学習したAIが、オリジナルの類題を自動生成。
- **弱点のピンポイント突破 (`weakness-breakthrough`)**: 「出題頻度 × 誤答率 × 解答時間」から優先度スコアを算出し、今すぐ潰すべき1問を自動出題。

## 🎨 デザインコンセプト

- **テーマ**: 現代的・知的・シャープ（Modern & Precision）
- **カラーパレット**:
  - Primary: Deep Navy (`#0F172A` / `#1E293B`) - 集中力と信頼感
  - Accent: Neon Cyan (`#06B6D4`) - 弱点を射抜く鋭さとAIの分析力
  - Positive: Emerald Green (`#10B981`) - 弱点突破の達成感

> ※ 上記の値は Claude 側のデザインシステム（正本）から取り込んだものです。変更する場合は Claude 側で直してください。

## 🤝 Claude デザインシステム連携

UI のデザインは **Claude（claude.ai）のデザインシステムを正本** とし、Claude Code を通じてコードに取り込みます。同期は **Claude → コードの一方向** です。

### 取り込みの流れ

```text
① Claude でデザイン   ──▶  ② Claude Code で取り込み  ──▶  ③ 実装             ──▶  ④ 見比べ
   (デザインシステム)         design/claude/ に保存          src/design-system/      Storybook
```

1. **Claude でデザインする**: 色・タイポグラフィ・部品などを Claude 側のデザインシステムで作成・修正する。
2. **Claude Code で取り込む**: Claude Code のデザインシステム連携（claude.ai へのログインが必要）を使い、元データを `design/claude/` に保存してコミットする。変更点は git の差分で確認する。
3. **実装する**: 差分をもとに `src/design-system/`（トークン・部品）へ反映する。
4. **見比べる**: Storybook で Claude 側のデザインと実装を見比べ、ずれがないか確認する。

### 運用ルール

- `design/claude/` は **手で編集しない**。見た目を変えたいときは、Claude 側で直してから取り込み直す。
- `src/design-system/tokens/` の値もコード側で直接変えない。見た目の変更は必ず Claude 側で直し、取り込み → 変換し直す（コードから Claude 側への書き戻しはしない。正本を二重にしないため）。
- 単体の Claude Design は 2026-12-14 に終了し、デザインシステムは Claude 本体に移ります。取り込み元は Claude 本体のデザインシステムを使ってください。

## 🏗 アーキテクチャ設計（DDD × Design System）

本プロジェクトは、ビジネスロジックの独立性を保つための**ドメイン駆動設計（DDD）**と、UIの一貫性を保つ**デザインシステム**を組み合わせたレイヤードアーキテクチャを採用しています。

### ディレクトリ構成

```text
.
├── design/
│   └── claude/                  # 【デザイン正本の写し】Claude 側デザインシステムから取り込んだ元データ（手で編集しない）
└── src/
    ├── app/                     # Next.js App Router（ルーティングとAPIエンドポイントのみ）
    ├── design-system/           # 【デザイン基盤】業務知識を持たない純粋なUIコンポーネント・トークン
    │   ├── tokens/              # design/claude/ から変換したデザイントークン（色・タイポグラフィ・余白）
    │   ├── primitives/          # Button, Card, Badge, RingProgress 等の最小UI部品
    │   └── layouts/             # 汎用レイアウト枠
    ├── domain/                  # 【ドメイン層】中学受験のビジネスルール・エンティティ・純粋ロジック
    │   ├── exam-analysis/       # 過去問の単元分析・出題傾向ロジック
    │   ├── question-generation/ # 類題の構造定義・検算バリデーションルール
    │   └── weakness-breakthrough/ # 学習履歴の評価・弱点優先度スコア算出アルゴリズム
    ├── features/                # 【機能層】各ドメイン専用のUIコンポーネント・カスタムフック
    ├── application/             # 【ユースケース層】ドメインとインフラを協調させる処理フロー
    └── infrastructure/          # 【インフラ層】DB（Supabase/Prisma）・外部AI APIの具体実装
```

### 依存関係のルール（重要）

コードの保守性を保つため、以下の依存方向を厳守します。

1. **`design-system/` は何にも依存しない**: `domain/` や `features/` からの import は禁止。ドメイン用語（例: `Question`, `Exam`）をコンポーネント名や Props に含めない。
2. **`domain/` は外部技術に依存しない**: React, Next.js, DBクライアント, AI SDK などを `domain/` 内で直接 import しない。
3. **依存の方向**: `app` / `features` → `application` → `domain` ← `infrastructure`
4. **`src/` から `design/` を import しない**: `design/` は実装の参照元であり、ビルドには含めない。値は `src/design-system/tokens/` に変換してから使う。

## 🛠 技術スタック（予定）

- **Frontend**: Next.js (App Router), TypeScript, Tailwind CSS
- **Backend / DB**: Supabase (PostgreSQL) / Prisma
- **AI / OCR**: Gemini API (問題解析・類題生成)
- **UI Catalog**: Storybook（Claude 側デザインと `design-system` 実装の見比べ用）
- **Design**: Claude デザインシステム（UI デザインの正本。Claude Code 経由で `design/claude/` に取り込む）

## 🚀 環境構築（Getting Started）

### 1. リポジトリのクローンと依存関係のインストール

```bash
git clone <repository-url>
cd ittentoppa
npm install
```

### 2. 環境変数の設定

`.env.example` をコピーして `.env.local` を作成し、必要なAPIキーを設定してください。

```bash
cp .env.example .env.local
```

```env
# Database
DATABASE_URL="postgresql://..."

# AI API
GEMINI_API_KEY="your-api-key"
```

### 3. 開発サーバーの起動

```bash
npm run dev
```

ブラウザで `http://localhost:3000` にアクセスして動作確認を行います。

## 📝 開発ロードマップ

- [ ] **Phase 1 (MVP)**: 算数1科目に絞った過去問単元タグ付け＆類題生成フローの構築
- [ ] **Phase 2**: 学習履歴トラッキングと弱点優先度スコア（`priorityScore`）の実装
- [ ] **Phase 3**: 弱点レーダーチャートと「今日の突破問題」ダッシュボードのUI実装
- [ ] **Phase 4**: 国語・理科・社会への対応および手書きメモ機能の追加

