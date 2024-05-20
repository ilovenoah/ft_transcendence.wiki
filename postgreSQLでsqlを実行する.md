sudo docker exec -it postgres4242 bash
で、postresのdocker imageにログイン

psql -h localhost -U myuser -d mydatabase
で、postgresに接続

あとは、sqlを実行すればいい
