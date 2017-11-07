## クイックスタート
では、本当に小さいサンプルから始めましょう。
しかし、s2sの力を知るには十分です。

はじめに取り組むのは、以下のように、Flowの型情報を利用して、変数の初期化を自動で行うサンプルです。

[![https://gyazo.com/c6de73c7c9044520fbbca95881c2a927](https://i.gyazo.com/c6de73c7c9044520fbbca95881c2a927.gif)](https://gyazo.com/c6de73c7c9044520fbbca95881c2a927)

### 準備

レポジトリをクローンし、依存をインストールしてください。

```
$ git clone --depth=1 git@github.com:akameco/s2s.git
$ cd examples/getting-started
$ yarn
// or npm install
```

### 使い方

ルートにある`s2s.config.js`を確認してください。
これが、s2sの設定ファイルです。
watchで監視するディレクトリを指定し、pluginsは配列を指定します。
もし、webpackに馴染みがあれば似たように書けるでしょう。
詳しい設定については、[Config](https://github.com/akameco/s2s/tree/master/docs/ja/config.md)を確認してください。

```js
module.exports = {
  watch: './**/*.js',
  plugins: [
    {
      test: /.*.js$/,
      plugin: ['s2s-variable-initializing'],
    },
  ],
}
```

### Run

s2sの前にflowを実行しておく必要があります。

```
$ yarn run flow
```

そして、s2sを起動します。

```
$ yarn run s2s
```

`src/index.js`をエディタで開いて、`var user: User`と入力し保存してください。
初期値が自動生成されましたか？

これで、クリックスタートを終わります。
ご苦労様でした。
