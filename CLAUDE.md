# ZAXEL-Learning

**現場で鍛えたビジネススキルを、スマホで遊べる一問一答クイズに。**

Next.js 15 + TypeScript + Tailwind v4 製の Web アプリ（PWA）。サブスクではなく**1デッキ単位の買い切り** （¥240〜）モデル。

## 基本方針

- 必ず日本語で応対してください
- 調査は **サブエージェント** を活用してコンテキストを節約
- 重要な決定事項は `docs/SESSION_NOTES.md` に記録
- いきなりコードを書かず、**計画→テスト→実装** の順序
- このリポジトリは ZAXEL-Learning 専用。他事業（Trust Car Platform 等）のソースは持ち込まない

## 提供価値（v0.2 — 買い切りモデル）

- FREEデッキ: 全問・無制限プレイ無料
- PROデッキ: 最初の3問お試し → ¥240 買い切りで全問アンロック（永続）
- バンドル: 公開中の全PROデッキを ¥600 一括アンロック

## 現状の課題（次のセッションで実装する 5 つの打ち手）

ビジネス価値検証の結果、現コンテンツは「¥240 払う体験」に到達していない。下記 5 機能の実装が買い切りモデル成立の前提条件。

1. **シナリオ問題化** ─ 200〜300字のケース → 4択 判断問題を各デッキで最低 3 問
2. **スペースド・リピティション** ─ 間違えた問題を 1日後 / 3日後 / 1週間後に自動再出題
3. **講師の顔出し** ─ 各デッキ冒頭にプロフィール + 「なぜこの 10 問か」の 200 字（将来音声 / 動画）
4. **修了バッジ** ─ 90%以上で発行、LinkedIn シェア可能な OGP 画像生成
5. **行動コミット欄** ─ 結果画面で「明日試す 1 アクション」を 1 行入力 → 履歴記録

詳細とトラッキングは `docs/ROADMAP.md`。設計判断は `docs/BUSINESS_MODEL.md`。

## アーキテクチャ方針

```
app/                  # Next.js App Router（page.tsx は Server Component が原則）
├── page.tsx          # ホーム（デッキ一覧）
├── decks/[id]/       # デッキ詳細・プレイ
└── pro/              # PROデッキ購入一覧

components/           # クライアント Component（"use client" 明示）
├── QuizPlayer.tsx    # クイズ本体（試遊 → Paywall → 結果）
├── DeckPurchaseCTA.tsx
├── ProDeckPurchaseList.tsx
└── ...

lib/
├── types.ts          # Deck / Question / Progress
├── decks/            # デッキ TS データ（priceJpy 含む）
└── progress.ts       # localStorage: 進捗 / 購入アンロック / ストリーク
```

- **データ永続化は当面 localStorage**。Stripe Checkout / クラウド同期は v1 で実装
- **クライアント状態は Hooks のみ**。状態管理ライブラリは入れない
- **コードは英語**、UIテキストとドキュメントは日本語

## コーディング規約

- **TypeScript strict 維持**: `npx tsc --noEmit` でエラーなし
- **ESLint クリーン**: `npm run lint` でエラー / 警告なし
- **next/font**: 日本語フォントは Noto Sans JP（next/font/google でセルフホスト）
- **コメントは最小**: 命名で意図を表現。WHY が非自明な場合のみ短く

## TDD ルール

### RED → GREEN → REFACTOR サイクル

1. **RED** — 失敗するテストを先に書く
2. **GREEN** — テストが通る最小限の実装
3. **REFACTOR** — テスト維持しながら整理

> 現状テスト基盤は未整備。最初に Vitest + Testing Library を導入してから新機能を実装すること（特に progress.ts のスペースド・リピティション ロジックは数式ロジックなのでテスト必須）。

### エッジケーステスト

| カテゴリ | テスト例 |
|---------|---------|
| 空値・null | 空文字、空リスト、未定義キー |
| 境界値 | スコア 0%, 100%, 負数 |
| 矛盾状態 | 過去のタイムスタンプ、未来日付 |
| 権限違反 | 未購入デッキへの直接アクセス、localStorage 改竄 |

## Gitコミットルール

- **改修前にコミット**: 新しい改修を始める前に現在の変更をコミット
- **小さな単位でコミット**: 1つの機能・修正ごと
- **コミットメッセージ形式**:
  ```
  <type>: <short description>

  [optional body]

  Co-Authored-By: Claude <noreply@anthropic.com>
  ```
- **type**: feat, fix, test, docs, refactor, perf, ci
- **プッシュ**: コミット後は必ず `git push origin <branch>`

## 開発ワークフロー

1. **ブレインストーミング** — 要件を対話で深掘り
2. **設計・計画** — Plan エージェントまたは EnterPlanMode で設計を固める
3. **テスト作成** — TDD: 先にテスト
4. **実装** — テストが通るように実装
5. **レビュー・検証** — `npm run lint` + `npx tsc --noEmit` + `npm run build`

## 効率化ルール

| エージェント | 用途 |
|-------------|------|
| **Explore** | コードベース探索（ファイル検索、キーワード検索） |
| **Plan** | 実装計画（設計方針、トレードオフ分析） |
| **Bash** | コマンド実行（git、ビルド、テスト） |

## 品質チェック（PR時）

- [ ] `npm run lint` クリーン
- [ ] `npx tsc --noEmit` エラーなし
- [ ] `npm run build` 成功
- [ ] 主要シナリオを Playwright スクショで確認（任意）
- [ ] 関連 Issue が close される

## ライセンス

未定（ローンチ時に確定）。
