[![s2s](https://github.com/akameco/logos/blob/master/s2s/s2s-logo.png?raw=true)](https://github.com/akameco/s2s)

<hr>

[![Build Status](https://travis-ci.org/akameco/s2s.svg?branch=master)](https://travis-ci.org/akameco/s2s)
[![Coverage Status](https://coveralls.io/repos/github/akameco/s2s/badge.svg?branch=master)](https://coveralls.io/github/akameco/s2s?branch=master)
[![tested with jest](https://img.shields.io/badge/tested_with-jest-99424f.svg)](https://github.com/facebook/jest)
[![styled with prettier](https://img.shields.io/badge/styled_with-prettier-ff69b4.svg)](https://github.com/prettier/prettier)
[![lerna](https://img.shields.io/badge/maintained%20with-lerna-cc00ff.svg)](https://lernajs.io/)

## A tool for fast coding with AST analysis

<img src="https://raw.githubusercontent.com/akameco/s2s-examples/master/media/demo.gif" />

For advanced usage, there are [examples](https://github.com/akameco/s2s/tree/master/examples).

## Concept
- s2s generates the new source codes from your source code in real time.
- s2s watches your editor and makes snippets.
- s2s runs a BabelPlugin to apply the results into the source codes, when it matched the name of changed file.

<img src="https://github.com/akameco/logos/blob/master/s2s/s2s-concept.png?raw=true" height=600 />

## Pros
- You can use any editors. They are Atom and VSCode and more.
- You can write any features. s2s just runs BabelPlugins.

## Articles
### 日本語

- [さよならボイラープレート。s2sによる高速reduxアプリケーション構築](https://qiita.com/akameco/items/e1489c6bbf3439ec6ca4)
- [s2s: reduxにおけるreducerのテスト。あなたがテストを書く必要はないかも知れない](https://qiita.com/akameco/items/66a2232df0e95e5bfe31)

## Users
[SSconnect/ssconnect]( https://github.com/SSconnect/ssconnect)

> もし、あなたの会社やプロジェクトでs2sを使っている場合は、プルリクエストを送ってリストに追加してくださると嬉しいです。(アルファベット順でお願いします)

## 貢献
どのような貢献でもウェルカムです。

また、このレポジトリは、[all-contributors](https://github.com/kentcdodds/all-contributors)Specに従って運用しています。

あたながコードとテストを書いて貢献した場合、以下のコマンドを打ってください。

```
$ yarn run all-contributors GitHubのアカウント名 code,test
```

また、ドキュメントの追加や修正を行った場合は以下のコマンドです。

```
$ yarn run all-contributors GitHubのアカウント名 doc
```

詳しくは、[all-contributors](https://github.com/kentcdodds/all-contributors)を参照してください。

どのような貢献でも待っています。
