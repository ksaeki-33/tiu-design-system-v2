# TIU Design System v2

Toshofu International University (TIU) の公式 Design System です。

このリポジトリはコードライブラリではありません。TIU のブランド、UI、余白、色、文字、コンポーネント、運用ルールを定義し、すべての TIU プロジェクトで一貫した体験を作るための基準です。

## Design System とは

Design System は、見た目だけをまとめた資料ではありません。

ブランドの考え方、色、書体、余白、角丸、影、アニメーション、コンポーネントの使い方を共通化し、誰が作っても TIU らしい画面になるようにするための設計ルールです。

TIU Design System v2 は、次の価値を守ります。

- Trust: 信頼できる情報設計と落ち着いた表現
- Global: 日本語と英語の両方で自然に使える設計
- Innovation: 新しいサービスにも展開しやすい構造
- Academic: 大学らしい品位と明快さ
- Future: 将来のシステム追加に耐える拡張性
- Simplicity: 迷わず使える簡潔な UI

## TIU プロジェクト全体との関係

この Design System は、以下のすべての TIU プロジェクトの共通ルールです。

- 公式ホームページ
- 学生ポータル Web
- TIU Campus App PWA
- 教職員システム
- 管理画面
- 将来追加するすべての TIU システム

各プロジェクトは、このリポジトリを直接 import しません。

`tokens/` 配下の CSS 変数や `docs/` のルールを確認し、必要なトークンを各プロジェクトへコピーして利用します。相対パスで `@import ../tiu-design-system` のように参照する運用は禁止です。

## 利用方法

1. `docs/brand.md` で TIU のブランド方針を確認します。
2. `docs/colors.md`、`docs/typography.md`、`docs/spacing.md`、`docs/animation.md` を確認します。
3. `tokens/` 配下の CSS 変数から、必要な値を対象プロジェクトへコピーします。
4. `docs/components.md` を見ながら、各プロジェクトの技術スタックに合わせて UI コンポーネントを実装します。
5. `examples/` の HTML で、Button と Card の基本的な見え方を確認します。

## 今後の運用方法

Design System の変更は、すべての TIU プロジェクトへ影響します。

色、書体、余白、コンポーネント仕様を変更する場合は、変更理由、影響範囲、移行方法を明確にしてから反映します。特定プロジェクトだけに必要な表現は、まず各プロジェクト側で検討し、複数プロジェクトで共通化できる場合のみ Design System へ追加します。

## ディレクトリ構成

```text
assets/
  logo/
  icons/
  illustrations/
docs/
  brand.md
  colors.md
  typography.md
  spacing.md
  animation.md
  components.md
  logo.md
tokens/
  colors.css
  theme.css
  spacing.css
  typography.css
examples/
  button.html
  card.html
```

## ブランドメッセージ

Global Knowledge,
Trusted Innovation.

