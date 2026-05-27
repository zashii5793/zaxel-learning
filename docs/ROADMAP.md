# ZAXEL-Learning ロードマップ

## v0.3 ─ 「買って後悔しない体験」化（最優先）

v0.2 のコンテンツレビューで「¥240 払う体験に到達していない」と判定された。
下記 5 機能を入れて初めて買い切りモデルが成立する。

### Issue #1: シナリオ問題化

**狙い**: 「事実を当てるトリビア」から「判断力を測る実戦問題」へ。試遊 3 問の質を引き上げて Paywall 突破率を上げる。

- [ ] `Question` 型に `format: "scenario"` を追加（既存 `multiple_choice` / `true_false` と並列）
- [ ] `scenarioBody: string` フィールド（200〜300字のケース）
- [ ] `QuizPlayer.tsx` のレンダリング分岐を追加（ケース文を上、選択肢を下）
- [ ] 既存 4 デッキそれぞれで最低 3 問をシナリオ問題に差し替え
  - **試遊 3 問のうち 2 問はシナリオに**（中学生でも当たる印象を即座に払拭）
- [ ] テスト: `Question` バリデーション、`QuizPlayer` のレンダリング分岐

### Issue #2: スペースド・リピティション

**狙い**: 「クイズで学ぶ」アプリの本丸である忘却対策を実装。買い切りデッキの再訪理由を作る。

- [ ] `lib/srs.ts` を新設（SuperMemo SM-2 簡易版で十分）
- [ ] `Question` 単位の `ReviewState` を localStorage に保存
  - `nextReviewAt: ISO 8601`
  - `interval: number`（日数）
  - `easeFactor: number`（2.5 初期、誤答で減少）
- [ ] 各デッキ詳細ページに「復習すべき N 問」セクション
- [ ] 復習モード `/decks/[id]/review` を追加（期限到来済みの問題のみ出題）
- [ ] テスト: SM-2 ロジックを純関数として TDD（最重要）
  - エッジケース: 連続正解、連続誤答、`interval` のオーバーフロー、日付境界

### Issue #3: 講師の顔出し

**狙い**: 「誰の教えか」「なぜこの 10 問か」を見えるようにして購入動機を作る。

- [ ] `Deck` 型に `instructor: { name, role, bio, avatarUrl? }` を追加
- [ ] `Deck` 型に `editorsNote: string`（200字、「なぜこの 10 問を選んだか」）を追加
- [ ] デッキ詳細ページに講師カード + editorsNote セクション
- [ ] 既存 4 デッキにメタデータを記入（講師は当面 1 名前提）
- [ ] （将来）30 秒の音声 / 動画フィールド `introMediaUrl`

### Issue #4: 修了バッジ + LinkedIn シェア

**狙い**: 学習体験の出口を作る。バッジを外部にシェアできれば外部価値が生まれる。

- [ ] `recordResult` のレスポンスに「バッジ獲得」フラグを追加（初回 90%+ で発行）
- [ ] バッジは `lib/badges.ts` で定義（デッキ × グレード）
- [ ] 結果画面で「バッジ獲得 🏆」演出（90%+のとき）
- [ ] OGP 画像を `app/og/[deckId]/[grade]/route.tsx` で動的生成（next/og）
- [ ] LinkedIn シェアボタン: `https://www.linkedin.com/sharing/share-offsite/?url=<og-page-url>`
- [ ] テスト: バッジ発行条件、OGP のレンダリング

### Issue #5: 行動コミット欄

**狙い**: 「学んだ感」で終わらせず、行動に落とす習慣を促す。リテンションに直結。

- [ ] 結果画面に「明日試す 1 アクション」テキスト入力欄
- [ ] `lib/commitments.ts` で localStorage に追記保存
  - `{ deckId, action: string, committedAt: ISO, completedAt?: ISO }`
- [ ] ホームに「アクション履歴」セクション（最新 5 件、チェック可能）
- [ ] テスト: 入力バリデーション、完了マーク

---

## v0.4 ─ コンテンツ拡充

- [ ] 新規 PRO デッキ 4 本（仕事の依頼 / 進捗報告 / 会議進行 / 生産性）
- [ ] 高単価デッキ（30 問 ¥480）の単発検証

## v1.0 ─ 本番化

- [ ] Stripe Checkout 連携（モック → 実決済）
- [ ] Firebase Auth / Firestore でクラウド同期
- [ ] Vercel 本番デプロイ
- [ ] App Store / Google Play ネイティブ化判断

---

## 後で考えるリスト

- [ ] ギフト購入（同僚に ¥240 で贈れる）
- [ ] 法人向けライセンス（チーム進捗ダッシュボード）
- [ ] 第三者講師のデッキ販売プラットフォーム化（レベニューシェア）
- [ ] App Store 30% 手数料を踏まえた価格戦略（¥340 等）
