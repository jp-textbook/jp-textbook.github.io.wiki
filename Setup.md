LODデータの配備、HTML/Turtleデータの生成のための開発環境を整備する際には、最初にスクリプト実行のためのライブラリ等のインストールが必要となる。
参考までに、以下に必要なライブラリ類を示す（Ubuntu上のパッケージを指定）。

```bash
sudo apt-get install ruby ruby-dev libxml2-dev raptor2-utils libz-dev gcc make
sudo gem install bundler
```

また、本リポジトリを取得後に、当該ディレクトリで下記コマンドを実行するとRuby関連ライブラリを準備することが可能です。

```bash
bundle update
```