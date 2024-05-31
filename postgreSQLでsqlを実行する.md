sudo docker exec -it postgres4242 bash
で、postresのdocker imageにログイン

psql -h localhost -U pguser -p -d pgdatabase
で、postgresに接続
pgpassword でログイン

あとは、sqlを実行すればいい
