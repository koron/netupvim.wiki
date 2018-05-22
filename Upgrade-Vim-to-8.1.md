## 日本語 - Japanese

Netupvim 1.3 (及び 1.4) には Vim 8.1 へのアップグレードに失敗する問題がありました。
アップグレードをすると `gvim.exe` や `vim.exe` などが消えてしまい
`*.pdb` というファイルだけが残ります。

そのような状況に遭遇したら、以下の手順に従って復旧してください。

1. まず `UPDATE.bat` をダブルクリックして実行 - netupvim が 1.4.1 (修正版)に更新されます
2. 次に `RESTORE.bat` をダブルクリックして実行 - Vim が 8.1 かそれ以降に更新されます

## English - 英語

Netupvim 1.3 (and 1.4) had a problem to upgrade Vim to 8.1.
It removes `gvim.exe`, `vim.exe` or so and download `*.pdb` files.

If you met the situation, please follow below procedure.

1. double click `UPDATE.bat` - This upgrade netupvim to 1.4.1 (fixed version)
2. double click `RESTORE.bat` - This upgrade Vim to 8.1 or later

## Related issues and PRs

* https://github.com/koron/netupvim/issues/39
* https://github.com/koron/netupvim/issues/40