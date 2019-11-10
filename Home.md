# Mac Configs

## SSHキーの登録
Mac買い替え時は、ssh-agentに秘密鍵を登録する。
```terminal
eval `ssh-agent`
ssh-add ~/.ssh/id_rsa
```
[参考サイト](https://qiita.com/virtual_techX/items/5f36bce7808e4f33e879)

## [iTerm2](https://iterm2.com/)
### Tabキー補完 + 大文字小文字を区別しない
1. ホームディレクトリに.inputrcを作成
2. 下記を記入して保存
```.inputrc
set completion-ignore-case on
TAB: menu-complete
```
[参考サイト](https://qiita.com/fantm21/items/7e9b23ddd8a958a93679)