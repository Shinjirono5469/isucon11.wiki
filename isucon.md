# ISUCON 設定まとめ
## WEB
`● log format の変更`

``` 
log_format json escape=json '{"time":"$time_iso8601",'
                                 '"host":"$remote_addr",'
                                 '"port":"$remote_port",'
                                 '"method":$request_method",'
                                 '"uri":"$request_uri",'
                                 '"status":"$status",'
                                 '"body_bytes":$body_bytes_sent,'
                                 '"referer":"$http_referer",'
                                 '"ua":"$http_user_agent",'
                                 '"request_time":"$request_time",'
                                 '"response_time":"$upstream_response_time"}';

    access_log  /var/log/nginx/access.log json;
```

● alp のインストール

  `$ wget https://github.com/tkuchiki/alp/releases/download/v1.0.9/alp_linux_amd64.tar.gz`

  `$ echo $PATH`

  `$ cp alp <path の通ったディレクトリ>`

  `$ sudo cat /var/log/nginx/access.log | alp json --sort=avg -r > nginx.log`

● nginx の統計情報エンドポイントの設定
 nginx.conf または設定ファイル内
```
  server {
    listen 443 ssl http2;
    listen 80;

    ssl_certificate /etc/nginx/certificates/tls-cert.pem;
    ssl_certificate_key /etc/nginx/certificates/tls-key.pem;

    location / {
        proxy_set_header Host $http_host;
        proxy_pass http://127.0.0.1:3000;
    }
    location /stub_status {
        stub_status on;
        allow 127.0.0.1;
        deny all;
    }
   }
```

  $curl curl http://127.0.0.1/stub_status

## AP
● Go のビルド
`go build -o isucondition main.go`

● golang pprof の設定
参考

https://github.com/Nagarei/isucon11-qualify-test/commit/0153056b705a7b6c265244e45840c8c3a1a134f6


1. mainファイル内で pprof のインポートの追加

`
_ "net/http/pprof" 
`

2. エンドポイントの設定追加

`
	go func() {
		log.Fatal(http.ListenAndServe(":6060", nil))
	}()
`

3. プロファイルスナップショットの取得

`
go tool pprof -http=0.0.0.0:8080 /home/isucon/webapp/go/isucondition http://127.0.0.1:6060/debug/pprof
`

4. ブラウザアクセス

`
http://192.168.56.1:8080/ui/
`
5. 下記の方法でプロファイルスナップショットを指定してブラウザ表示も可能

`
go tool pprof -http=0.0.0.0:8080 /home/isucon/webapp/go/isucondition pprof.isucondition.samples.cpu.004.pb.gz
`

## DB
● mariadb へのログイン
`$ sudo mysql`

● スロークエリログの設定
 1. 設定内容の確認
  $ show variables like 'slow_query%';
 
 2. 設定内容の修正
  /etc/mysql/my.cnt に次の内容を追加
  
  ###
   [mysqld]
   slow_query_log=1
   slow_query_log_file=/tmp/slow.log
   long_query_time=1
  ###
 3. 権限の変更
  $ chown root /tmp/slow.log 

 4. mariadb の再起動
  $ sudo systemctl restart mariadb.service

● 実行計画の取得
  EXPLAIN (sql 文);
   type: ALL ・・テーブルフルスキャン

● index の付与
  create index idx_sample on table_name(column_name)
