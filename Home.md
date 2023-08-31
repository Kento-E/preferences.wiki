# Mac Configs

## SSHキーの登録
Mac買い替え時は、ssh-agentに秘密鍵を登録する。
```terminal
eval `ssh-agent`
ssh-add ~/.ssh/id_rsa
```

## [PHP Setting](https://akamist.com/blog/archives/3830)

```bash
brew update
brew insstall php
brew link php
sudo mkdir /usr/local/sbin
sudo chown -R $(whoami):wheel /usr/local/sbin
brew install composer
composer install
# Composerのバージョンアップ
composer self-update
```

## [Node Update](https://qiita.com/uto-usui/items/b6ef83cb800473dc76b2)

```bash
# nodebrewをアップグレード
brew upgrade nodebrew
# インストール可能なバージョン一覧を表示
nodebrew ls-remote
# 特定のバージョンをインストール
nodebrew install-binary {インストールしたいバージョン}
# インストールしたバージョン一覧を表示
nodebrew list
# 指定バージョンに切り替え
nodebrew use {切り替えたいバージョン}
# 不要になったバージョンをアンインストール
nodebrew uninstall {削除したいバージョン}
# npmのアップデート
npm install -g npm
```

### React環境構築

```bash
# yarnのアップデート
npm uninstall -g yarn
npm install -g yarn
yarn global add create-react-app
# プロジェクト作成環境に移動
cd ~/workspace
# helloworldアプリを作成
yarn create react-app helloworld
```