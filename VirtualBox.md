# エラー
```
仮想マシン"PostgreSQL_learning"のセッションを開けませんでした。

The virtual machine 'PostgreSQL_learning' has terminated unexpectedly during startup with exit code 1 (0x1).

終了コード : NS_ERROR_FAILURE (0x80004005)
コンポーネント: MachineWrap
インターフェース: IMachine {5047460a-265d-4538-b23e-ddba5fb84976}
```
[ダウンロードページ](https://www.virtualbox.org/wiki/Downloads)より.dmgファイルをDLし、アンインストール&再インストール。

# 設定
## /etc/inputrc
```bash
set bell-style none
set completion-ignore-case on
```

## ~/.psqlrc
```sql
\set COMP_KEYWORD_CASE upper
```

# エラー解消
## psql の機能の中で、動作しないものがあるかもしれません。
`psql` のクライアント側のバージョンが、サーバ側より古いために起こる警告。
クライアント側をアップデートすると解決する。
1. `psql` コマンドのパスを確認
```bash
which psql
```
2.コマンドのパスを更新
```bash
rm /usr/bin/psql
ln -s /usr/psql-10/bin/psql /usr/bin/psql
```

### 参考サイト
[【2019年7月】CentOS6に最新版postgresqlをインストールする【備忘録】](https://gametech.vatchlog.com/2019/07/04/centos6-postgresql-install/#toc6)