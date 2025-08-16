# AngularアプリでHTMLバリデーターを使いたい

## 自己紹介

- 長島雅人
- 韮崎市在住のフロントエンドエンジニア
  - 甲府より車で20分ぐらい北西の方

## お品書き

- なぜValid(妥当)なHTMLを書く必要があるのか
- なぜ妥当なHTMLを書くためにHTMLバリデーターを使いたいか
- AngularアプリでHTMLバリデーターを使うと困ること
- 困りごとの解決方法

## なぜValid(妥当)なHTMLを書く必要があるのか

- **品質向上**: 意図しないバグや表示崩れの防止
- **アクセシビリティ**: スクリーンリーダーなどによる適切な解釈
- **標準仕様への準拠**: ブラウザ間の互換性
  - 妥当でないマークアップのエラー処理がブラウザによって異なる

## なぜ妥当なHTMLを書くためにHTMLバリデーターを使いたいか

- HTML(とARIAなどの関連技術)の仕様は難しい
- 人間が全てのケースを把握して完璧にチェックするのは無理

例: [ノアの箱舟ルール(Noah's Ark clause)](https://html.spec.whatwg.org/#the-list-of-active-formatting-elements)

## AngularにおけるHTMLバリデーションの課題

- Angularのテンプレートの構文をバリデーターで解析できない

### Angularの構文をバリデーターで解析できない

人間の目で見るとIDが重複しないのは自明だが、Angularの構文を知らないHTMLバリデーターからすると重複しているように見える

```html
@if(flag){
<p id="hi">flagが立っているぞ</p>
} @else {
<p id="hi">flagが寝ているぞ</p>
}
```

Angulrの構文と文字列を区別できない。ulの直下にテキストを配置するのは妥当ではない

```html
<ul>
  @for(user of users; track user.id){
  <li>{{user.name}}</li>
  }
</ul>
```

AngularのDirectiveセレクターやinputとHTML属性が区別できない

```html
<button appButton niceFeatureFlag="on">hi</button>
```

```typescript
@Directive({ selector: "[appButton]" })
export class NiceButtonDirective {
  protected niceFeatureFlag: "on" | "off" | "notAllowed" = "off";
}
```

コンポーネントのプロパティまで見ないと妥当かどうか判定できない。例えば`aria-hidden`は文字列の`"true"`か`"false"`を指定する必要があるが、HTMLだけを見ても以下のテンプレートが正しいかは分からない。

```html
<button [attr.aria-hidden]="status">hi</button>
```

```typescript
@Component()
export class ButtonComponent {
  protected status: "true" | "false" = "false";
}
```

## 解決アプローチ

- **コンセプト**: 「Angularテンプレートを、バリデーターが理解できる**純粋で静的なHTML**に変換する」
- **3つのnpmパッケージによる段階的な解決**
  1.  `ngx-html-bridge`
  2.  `ngx-html-bridge-markuplint`
  3.  `ngx-markuplint-vscode`

### ① `ngx-html-bridge`: 静的HTMLへの架け橋

- **役割**: Angularテンプレートを解析し、考えられる**静的HTMLの全バリエーションを配列として出力**するパーサー。
- **アーキテクチャ**:
  1.  **Parse**: `@angular/compiler`でテンプレートをAST（抽象構文木）に変換。コンポーネントのTSファイルも解析し、プロパティの初期値を取得。
  2.  **Transform**: ASTを走査し、`@if`や`@for`のロジックに基づき、[JSDOM](https://github.com/jsdom/jsdom)で複数のDOMツリーの組み合わせを生成。
  3.  **Generate**: 生成されたDOMツリーを静的なHTML文字列の配列として出力。


#### もうちょっと親切な説明

変換の基本ルール:Angular ASTの各ノードを2次元配列のDOMに変える。2次元配列の外側が各条件分岐の枝、内側が各枝のASTをDOMにした結果

こんなテンプレートを考えてみる。

```html
<p id="first">こんにちは</p>
@if(sunny){
<p id="second">今日は晴れです。</p><img src="emoji.png" alt/>
}@else{
<p id="third">今日は晴れじゃありません。</p>
}
```

![""](./変換1.png)
![""](./変換2.png)
![""](./変換3.png)
![""](./変換4.png)

### ② `ngx-html-bridge-markuplint`: Markuplintとの連携

- **役割**: `ngx-html-bridge`と`Markuplint`を繋ぐライブラリ。
- **主な機能**:
  - `ngx-html-bridge`で生成した静的HTML群に対して`Markuplint`を実行。
  - 違反箇所の位置情報を、生成後のHTML上から**元のAngularテンプレート上の位置へ正確に再マッピング**。

### ③ `ngx-markuplint-vscode`: 開発体験の向上

- **役割**: ここまでの仕組みをVS Codeに統合する拡張機能。
- **目的**:
  - Angularテンプレート編集中に、リアルタイムでHTMLバリデーションを実行。
  - 問題箇所をエディタ上で直接ハイライトし、スムーズな開発体験を提供。
  - LSPサーバーとそのクライアントとして実装しているので、他のエディタでも利用可能(なはず。まだ試してない)

## 作ってみて感じたこと

### 個別のツール・フレームワークよりも標準的な形式

- `ngx-html-bridge`の前身である`markuplint-angular-control-flow-visitor`はMarkuplintのプラグインとして実装していた
- 設計がMarkuplintのインターフェースに制約される
  - Parserが返せるのは1つのHTMLだけ、とか
- より標準的な形式であるHTMLをターゲットにすると、以前と比べれば単純な実装にできた

### パフォーマンスは大抵プログラミング言語ではなくアルゴリズムの問題

- ちょっと上とは違うロジックにしていた
- 条件分岐の数だけASTをクローン => クローン結果をDOMに変換
  - 同じASTのノードを何度もDOMに変換することになる

![""](./変換1.png)
![""](./古い方の変換結果.png)

### AIにできないエンジニアの仕事ってなんだろう

- 半分ぐらいはGemini CLIに作ってもらった。
  - ３次元配列を扱うような難しい箇所はほぼすべて
- ここまでAIが発展したいま、エンジニアに残された仕事は何か改めて考えさせられる
- 上記2点のような、今のプロジェクトがどういう関連にあるか、他の人にとってどのような意味を持つかといった経験に基づいたメタ認知だったりwill/wantを持つこと?
