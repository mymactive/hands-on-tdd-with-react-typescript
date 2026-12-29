# React TypeScriptテスト駆動開発ハンズオン

React TypeScriptテスト駆動開発ハンズオンのためのレポジトリです
詳細は以下の記事を参照してください

https://zenn.dev/sum0/articles/07535a9cdd4a62

## ハンズオンの構成

当ハンズオンは以下のステップで構成されています

1. 仮実装
2. 三角測量
3. 明白な実装
4. リファクタリング

## ハンズオンの利用方法

当レポジトリをクローンまたはフォークしてください

```shell
git clone https://github.com/mymactive/hands-on-tdd-with-react-typescript.git
```

master ブランチでは Node.js 20.19 系以降の 20.x、22.12 系以降の 22.x、または 24 以降と、pnpm 10.34.10 を使用してください（実動確認済みの Node.js は 24.24.0 です）。

初回はロックファイルを変更せず、依存パッケージのインストールスクリプトを実行しない形で環境構築します。

```shell
node --version
pnpm --version
pnpm install --frozen-lockfile --ignore-scripts
pnpm exec tsc --noEmit
pnpm test --run
```

学習用の各ブランチには別の依存関係があるため、上記の手順は master ブランチを対象とします。

各ステップは以下のブランチに配置しております

1. 仮実装は`tdd-step-1-fake-it`が対応します
2. 三角測量は`tdd-step-2-triangulation`が対応します
3. 明白な実装は`tdd-step-3-obvious-implementation`が対応します
4. リファクタリングは`tdd-step-4-refactoring`が対応します

例えばステップ1「仮実装」のハンズオンに移る場合は、次のコマンドを実行してください

```shell
git switch tdd-step-1-fake-it
```

後はテスト駆動開発を楽しんでください！
