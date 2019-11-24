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
\x auto
\set COMP_KEYWORD_CASE upper
```