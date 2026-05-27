# セッション記録

## 2026-05-27 ─ trust-car-platform からの切り出し

### 完了

- `trust-car-platform/learning-game/` から独立リポ `zaxel-learning` として分離
- 履歴はクリーンスタート（過去 3 コミット分は v0.2 状態を 1 コミットに集約）
- v0.2 時点の状態:
  - ZAXEL-Learning ブランド統一
  - 買い切りモデル（¥240/デッキ、¥600 バンドル）
  - Noto Sans JP セルフホスト
  - 4 デッキ × 10 問 = 40 問
  - localStorage で進捗 + アンロック管理（決済モック）

### 重要な判断事項

- **サブスクではなく買い切りモデル**: ユーザー要望「デッキ単買い切り」を受けて v0.1 (¥480/月) → v0.2 (¥240/デッキ買い切り) へ転換
- **ブランド名**: ユーザー指定「ZAXEL-Learning」（ハイフン付き 1 語）
- **Next.js ビルドは Webpack**: Turbopack だと環境制約で Google Fonts fetch が失敗するため、`next dev` / `next build` を非 Turbopack で運用

### 次のセッションで継続

`docs/ROADMAP.md` の v0.3 「Issue #1〜#5」を実装する。

優先順位:
1. **Issue #1 シナリオ問題化** ─ 既存 4 デッキを底上げするので体感価値が一番上がる
2. **Issue #2 スペースド・リピティション** ─ 純関数で TDD しやすい。先に SM-2 ロジックだけ書くのも可
3. **Issue #3 講師の顔出し** ─ メタデータ追加だけなので軽量
4. **Issue #4 修了バッジ** ─ OGP 生成は next/og の知識が要る
5. **Issue #5 行動コミット欄** ─ シンプルだが UI 設計が要る

最初に GitHub Issue として #1〜#5 を起票し、Project カンバンに並べると進捗管理がしやすい。
