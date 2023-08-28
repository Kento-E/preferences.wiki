# Mac Configs

## SSHキーの登録
Mac買い替え時は、ssh-agentに秘密鍵を登録する。
```terminal
eval `ssh-agent`
ssh-add ~/.ssh/id_rsa
```
[参考サイト](https://qiita.com/virtual_techX/items/5f36bce7808e4f33e879)

## [PHP Setting](https://akamist.com/blog/archives/3830)

```bash
brew update
brew insstall php
brew link php
sudo mkdir /usr/local/sbin
sudo chown -R $(whoami):wheel /usr/local/sbin
brew install composer
composer install
```