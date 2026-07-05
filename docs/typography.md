# Typography

TIU の Typography は、日本語と英語が混在しても自然に読めることを重視します。

## Font Families

日本語:

```text
Noto Sans JP
```

英語:

```text
Inter
```

CSS では、英数字に Inter、日本語に Noto Sans JP が使われるようにします。

```css
font-family: Inter, "Noto Sans JP", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
```

## 基本方針

見出しは短く明確にし、本文は読みやすい行間を確保します。大学の公式情報、学生向け情報、管理画面の情報が同じ印象で読めるよう、極端に装飾的な書体や強すぎる文字組みは避けます。

## 推奨サイズ

| Token | Size | Use |
| --- | --- | --- |
| Display | 40px | トップページなどの大きな見出し |
| H1 | 32px | ページタイトル |
| H2 | 24px | セクション見出し |
| H3 | 20px | 小セクション、カード見出し |
| Body | 16px | 基本文 |
| Small | 14px | 補助情報、フォーム説明 |
| Caption | 12px | ラベル、注釈 |

## 行間

本文は `1.7` を基準にします。UI ラベルやボタンは `1.4` から `1.5` を基準にし、縦方向の収まりを優先します。

## Weight

- Regular: 400
- Medium: 500
- SemiBold: 600
- Bold: 700

本文は Regular、UI ラベルは Medium、見出しは SemiBold 以上を基本とします。

