# Mac Configs

## SSHキーの登録
Mac買い替え時は、ssh-agentに秘密鍵を登録する。
```terminal
eval `ssh-agent`
ssh-add ~/.ssh/id_rsa
```
[参考サイト](https://qiita.com/virtual_techX/items/5f36bce7808e4f33e879)