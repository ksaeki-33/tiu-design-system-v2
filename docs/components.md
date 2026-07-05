# Components

このドキュメントは、TIU プロジェクトで共通して使う基本コンポーネントの仕様です。

各プロジェクトは React や TypeScript など特定の実装方式に依存せず、この仕様をもとにそれぞれの技術スタックで実装します。

## Primary Button

最も重要な操作に使います。

- 背景: Primary Blue
- 文字: White
- 角丸: 12px
- 高さ: 44px 以上
- hover: Deep Navy
- transition: 200ms ease-in-out

例: ログイン、送信、保存、申請

## Secondary Button

Primary Button より優先度の低い操作に使います。

- 背景: White
- 文字: Primary Blue
- 枠線: Border
- hover: Background

例: キャンセル、戻る、詳細を見る

## Accent Button

特別な誘導や、ブランド上の強調に使います。通常の主要操作には Primary Button を優先します。

- 背景: Accent Gold
- 文字: Text
- hover: やや暗い Gold

例: 重要なお知らせ、特別プログラムへの誘導

## Card

関連情報をまとめるために使います。

- 背景: White
- 枠線: Border
- 角丸: 16px
- 内側余白: 24px
- 影: 控えめ

カードは、情報のまとまりを示すためのものです。ページ全体をカードだらけにせず、繰り返し項目や明確な情報ブロックに限定して使います。

## Navbar

画面上部の主要ナビゲーションです。

- 背景: White または Deep Navy
- 高さ: 64px 以上
- ロゴ、主要リンク、ユーザー操作を配置
- 現在位置を Primary Blue または Accent Gold で示す

公式サイトでは White を基調にし、管理画面やアプリでは Deep Navy を使うことで信頼感を強められます。

## Footer

ページ下部に、組織情報、補助リンク、著作権表記を配置します。

- 背景: Deep Navy
- 文字: White
- Accent Gold は細いラインや小さな強調に使う

## Input

単一行の入力欄です。

- 背景: White
- 枠線: Border
- 角丸: 12px
- 高さ: 44px 以上
- focus: Primary Blue の枠線

## TextField

複数行入力に使います。

- 最小高さ: 120px
- 角丸: 12px
- 枠線: Border
- focus: Primary Blue の枠線

## SearchBox

検索入力に使います。

- 左側に検索アイコンを配置
- placeholder は短く具体的にする
- 検索対象が明確になるラベルを付ける

例: 学生を検索、授業を検索、お知らせを検索

## Badge

状態や件数を短く表示します。

- 角丸: 12px
- 小さめの文字
- Success、Warning、Error などの Semantic Colors を使用

例: 公開中、未確認、承認済み

## Tag

分類や属性を表示します。

- 背景: Background
- 文字: Text
- 枠線: Border

例: International、Academic、PWA

## Avatar

ユーザーや組織を表す小さな要素です。

- 円形を基本にする
- 画像がない場合は initials を表示
- 背景は Primary Blue または Background

## Modal

重要な確認や短いフォームに使います。

- 背景: White
- 角丸: 16px
- 影: 控えめ
- 背景オーバーレイを使う
- Primary Button と Secondary Button を明確に分ける

モーダルはユーザーの作業を中断するため、確認が必要な操作や短い入力に限定して使います。

