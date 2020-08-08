Welcome to the n-isucon2019-practice wiki!

お役立ちコマンド

nginxのアクセスログを集計したもの。項目に(BODY)とあるものはファイルサイズを、それ以外は処理時間(ms)を表している
```bash
sudo ./alp  ltsv -r  --file=/var/log/nginx/access.log -m '/items/.*' > nbinx_statistics
```

mysqlのスロークエリログ

```bash
sudo pt-query-digest /var/log/mysql/mysql-slow.log > slow.log
```
