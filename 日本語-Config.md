## Configの設定
`s2s.config.js`をプロジェクトのルートに配置します。
基本的に必要となる項目は、`watch`と`plugins`と`templates`の3つです。

```js
module.exports = {
  watch: './**/*.js', // string
  plugins: [],
  templates: [],
}
```

### watch
対象となるファイルをGlobパターンで指定します。

### plugins
オブジェクトの配列を指定します。
必須項目は、`test`と`plugin`です。
`test`は、対象とするファイルを正規表現で指定します。
`plugin`は`.babelrc`の指定方法と同様にプラグイン名、オプションが必要な場合は、配列で渡すことが可能です。
`handler`については、後述します。     

```js
type EventType = 'add' | 'change' | 'unlink'
type Only = EventType[]
type PluginOpts = PluginName | [PluginName, Object]

export type Plugin = {|
  test: RegExp,
  plugin: PluginOpts,
  handler?: HanlderFunc,
  only?: Only,
  input?: string,
  output?: string,
|}
```

### templates
テンプレートからファイルをコピーします。
必要項目は、`test`と`input`です。
`test`は、pluginsと同様にファイルパスを正規表現で指定します。
inputは`templates`ディレクトリにあるファイルを指定します。

```js
type Template = {|
  test: RegExp,
  input: Path,
  output?: Path,
|}
```

### handler
ハンドラーとは何かというと、プラグインを処理するパーサを指定することが出来ます。
webpackのloaderを思い浮かべていただくとわかりやすいでしょう。
デフォルトでは、Babelで処理しますが、代わりにtypescriptを使うことが出来ます。        
詳しくは、Exampleを参照してください。
        
[Example typescript](https://github.com/akameco/s2s/tree/master/examples/typescript)

handlerはCodeを受け取ってCodeを返す`HandlerFunc`型を取ります。 

```js
type Code = string
type Path = string

type HandlerOpts = {
  eventPath: Path,
  filename: Path,
  plugin: Plugin,
}

type HanlderFunc = (code: Code, opts: HandlerOpts) => Code
```

 