## Headers
- `#` これはH1タグです
- `##` これはH2タグです
- `######` これはH6タグです

## Emphasis
- `_`か`*`で囲むとHTMLのemタグになります
- `__`か`**`で囲むとHTMLのstrongタグになります

## Strikethrough
- 打ち消し線を使うには`~~`で囲みます

## Code
- コードを挿入する際は`バッククオート3つ`で囲みます
#### 例
```php:hoge.php
<?php
 
echo "Hello world;
```

## Lists
#### Disc型
- 文頭に`*`、`+`、`-`のいずれかを入れるとDisc型リストになります
- リストを挿入する際は、リストの上下に空行がないと正しく表示されません
- `*`、`+`、`-`の後にはスペースが必要です

#### Decimal型
- 文頭に`数字.`を入れるとDecimal型リストになります
- 後から挿入/移動を考慮して、1.2.3と順番にするのではなく、1.1.1.と記載しておくと良い

## Checkbox型
- `- [ ] タスク1`と記載することでチェックボックスを生成できます
- 前後にスペースが必要です

## Blockquotes
- 文頭に`>`と置くことで引用になります

## Horizontal rulues
- `***`、`---`は全て水平千として表示されます

## Links
- `[リンクテキスト](URL)`とすることでリンクを生成できます

## Images
- `![代替テキスト](画像のURL)`とすることで画像を埋め込めます

## Tables
#### 例
```
| Left align | Right align | Center align |
|:-----------|------------:|:------------:|
| This       | This        | This         |
| column     | column      | column       |
| will       | will        | will         |
| be         | be          | be           |
| left       | right       | center       |
| aligned    | aligned     | aligned      |
```

#### 結果
| Left align | Right align | Center align |
|:-----------|------------:|:------------:|
| This       | This        | This         |
| column     | column      | column       |
| will       | will        | will         |
| be         | be          | be           |
| left       | right       | center       |
| aligned    | aligned     | aligned      |