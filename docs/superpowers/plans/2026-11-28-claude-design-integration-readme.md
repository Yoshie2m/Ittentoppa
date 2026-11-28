# README Claude デザインシステム連携 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** README.md に「Claude で作ったデザインを Claude Code 経由でコードに取り込む」一方向の運用を明記し、フォルダ構成案に `design/claude/` を加える。

**Architecture:** 変更は README.md の記述だけ。正本は Claude 側のデザインシステム。取り込んだ元データは `design/claude/` に保存し、`src/design-system/` で実装する。

**Tech Stack:** Markdown のみ。

**Spec:** `docs/superpowers/specs/2026-11-28-claude-design-integration-readme-design.md`

## Global Constraints

- 同期は一方向（Claude → コード）。双方向同期を示す記述を書かない。
- `claude.ai/design` の URL を README に書かない（単体の Claude Design は 2026-12-14 に終了する）。
- `src/` 以下のファイルやディレクトリは作らない。README の記述だけを変える。
- 既存のカラーパレットの値（`#0F172A` / `#1E293B` / `#06B6D4` / `#10B981`）は変えない。

## Review Focus

- 「正本が2つある」と読める箇所がないこと（例：tokens を「定義する」と書き残していないか）→ Task 2 Step 3 の grep で確認する。
- 新しい節と、ディレクトリ図・依存ルール・技術スタックで書いていることが食い違っていないこと → Task 2 Step 3 で読み合わせる。
- 見出しの絵文字や書き方が既存の節と揃っていること。

---

### Task 1: 元の README をコミットする

**Files:**
- Commit: `README.md`（未追跡のまま。中身は変えない）

- [ ] **Step 1:** `git add README.md && git commit -m "docs: 初期READMEを追加"`（attribution 行を付ける）
- [ ] **Step 2:** `git status --short` を実行し、README.md が一覧に出ないことを確認する。

### Task 2: README を設計どおりに更新する

**Files:**
- Modify: `README.md`

- [ ] **Step 1: 変更前の確認（失敗するはずのチェック）**
  `grep -c "design/claude" README.md` → `0` になること。

- [ ] **Step 2: 編集**（設計メモの「README の変更内容」1〜5 をそのまま反映する）
  1. 「🏗 アーキテクチャ設計」の直前に新しい節 `## 🤝 Claude デザインシステム連携` を置く。中身は次の4点。
     - 正本は Claude 側のデザインシステムで、コードはそれに従う（一方向）
     - 流れ：Claude でデザイン → Claude Code で `design/claude/` に取り込む → `src/design-system/` に実装 → Storybook で見比べる（番号付きリストか text 図で書く）
     - `design/claude/` は手で編集しない。変更は Claude 側で直して取り込み直す
     - 取り込みには Claude Code のデザインシステム連携（claude.ai へのログインが必要）を使う。単体の Claude Design は 2026-12-14 に終了し、デザインシステムは Claude 本体に移る
  2. 「🎨 デザインコンセプト」の末尾に「※ 値は Claude 側デザインシステム（正本）から取り込んだもの」の注記を足す。
  3. ディレクトリ構成：図のルートを `src/` から `.` に変える。`design/claude/` と、その下に `src/` を並べる。`tokens/` のコメントは「`design/claude/` から変換したデザイントークン」にする。
  4. 依存関係のルールに4つ目として「`src/` から `design/` を import しない（`design/` は実装の参照元で、ビルドに含めない）」を足す。
  5. 技術スタックの UI Catalog 行を「Storybook（Claude 側デザインと `design-system` 実装の見比べ用）」に書き換える。

- [ ] **Step 3: 確認**
  - `grep -c "design/claude" README.md` → `3` 以上
  - `grep -n "claude.ai/design" README.md` → 出力なし
  - `grep -nE "#0F172A|#1E293B|#06B6D4|#10B981" README.md` → 4つの値がすべて出る
  - 全体を通読し、Review Focus の3点に当てはまる箇所がないことを確かめる

- [ ] **Step 4: コミット**
  `git add README.md && git commit -m "docs: READMEにClaudeデザインシステム連携とフォルダ構成を追記"`（attribution 行を付ける）
