提示されたソースコード（特に `lib/content.ts`, `lib/remark-custom-directives.ts`, `src/components/ContentArticlePage.tsx` および実際の記事ファイル `content/**/*.md`）を解析した結果、このHPで現在利用可能なMarkdown記法は以下の通りです。

特に\*\*独自拡張（ディレクティブ）\*\*が定義されており、これらは通常のMarkdownとは異なるため注意が必要です。

-----

### 1\. 独自拡張機能（Special Directives）

`remark-directive` を使用して実装された、このサイト専用の記法です。

#### コマンド表示（ブロック）

コマンドをコピーボタン付きのボックスで強調表示します。

```markdown
:::command
/command_name args
:::
```

  * **実装:** `lib/remark-custom-directives.ts`
  * **用途:** サーバーのコマンドを紹介する際などに使用。

#### コマンド表示（インライン）

文章の中に埋め込む形でコマンドを表示します。クリックでコピー可能です。

```markdown
:command[/command]
```

または

```markdown
:command[/sethome 名前]
```

  * **実装:** `lib/remark-custom-directives.ts` (textDirective)

#### 折りたたみ詳細（アコーディオン）

クリックすると開閉する詳細エリアを作成します。内部にMarkdown（コマンドブロックなど）を含めることができます。

```markdown
::::details{title="ここをクリックして開く"}
ここに詳細な内容を書きます。
Markdownも使えます。

:::command
/example command
:::
::::
```

  * **実装:** `lib/remark-custom-directives.ts`
  * **注意:** ネスト（入れ子）にする場合や、中に別のブロック要素（`:::`）を含む場合は、外側を `::::` (コロン4つ) にする必要があります。（実際の使用例 `content/life/land-protection.md` より）

-----

### 2\. GitHub Flavored Markdown (GFM)

`remark-gfm` が導入されているため、以下の拡張記法が使えます。

#### テーブル（表）

`lib/rehype-table-wrapper.ts` により、スマホ表示時には横スクロール可能なラッパー(`div.table-wrapper`)で自動的に囲まれます。

```markdown
| ヘッダー1 | ヘッダー2 |
| :--- | :--- |
| セル1 | セル2 |
```

#### 取消線

```markdown
~~取り消し線~~
```

#### タスクリスト

```markdown
- [ ] 未完了タスク
- [x] 完了タスク
```

#### 自動リンク

URLを書くだけでリンクになります。

```markdown
https://example.com
```

-----

### 3\. 基本機能と特殊な挙動

`src/components/ContentArticlePage.tsx` などの実装により、基本機能に特殊な挙動が付与されています。

#### コードブロック

シンタックスハイライトに加え、**コピーボタン**が自動的に付与されます。

````markdown
```javascript
console.log('Hello');
```
````

#### 画像

クリックすると拡大表示（モーダル表示）される機能が組み込まれています。

```markdown
![代替テキスト](画像のURL)
```

#### 見出し

自動的にIDが付与され（`rehype-slug`）、目次（TOC）の対象になります。

```markdown
# 見出し1
## 見出し2
```

-----

### 4\. HTMLの直接記述

`rehype-stringify` の設定で `allowDangerousHtml: true` となっているため、Markdownファイル内に直接HTMLタグを書くことが許可されています。これを利用して文字色を変更したり、レイアウトを調整したりしている箇所が見受けられます。

**使用例（文字色変更など）:**

```html
<span class="text-red">赤文字にする</span>
<span style="white-space: nowrap;">折り返さないテキスト</span>
```

※ `Tailwind CSS` のユーティリティクラス（`text-red` 等）が `globals.css` や `tailwind.config.js` で定義されている範囲で利用可能です。

-----

### まとめ（コピペ用チートシート）

```markdown
---
title: 記事タイトル
published: true
type: カテゴリ
number: 並び順
---

# 見出し1
## 見出し2

通常テキストです。<span class="text-red">赤文字</span>もHTMLで書けます。

**太字** と *イタリック* と ~~取消線~~。

## コマンド紹介
ブロック形式:
:::command
/spawn
:::

インライン形式: 文中で :command[/sethome] を使います。

## 折りたたみ
::::details{title="詳細を見る"}
隠されていたコンテンツです。
::::

## テーブル
| 項目 | 内容 |
| :--- | :--- |
| A | B |

## リスト
- リスト1
- リスト2

1. 番号付き1
2. 番号付き2
```