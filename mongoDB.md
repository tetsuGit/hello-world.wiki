## TLS/SSL接続の設定

### 1.秘密鍵/証明書の作成
opensslコマンドで証明書と秘密鍵を作成する。

```
# openssl req -newkey rsa:2048 -new -x509 -days 365 -nodes -out mongodb-cert.crt -keyout mongodb-cert.key
```

作成した証明書と秘密鍵を結合してpemファイルを作成する。
```
# cat mongodb-cert.key mongodb-cert.crt > mongodb.pem
```

### 2.mongoDBの設定
mongod.confのnetセクションに下記の設定をする。

**mongod.conf**
``` 
 :
# network interfaces
net:
  port: 27027 
  bindIp: {{ ansible_default_ipv4.address }}
  ssl:
    mode: requireSSL
    PEMKeyFile: /etc/ssl/mongodb.pem
 :
```
#### 設定説明
SSL接続を必須とし、TLS/SSLの証明書・秘密鍵を含むpemファイルの格納場所を指定する。

### 3.クラアインとからの接続
クライアントからmongoコマンドで接続する。  
TLS/SSLを使う場合には"--ssl"オプションを指定する。  
また、自己署名証明書を使う場合は証明書の検証エラーとならないよう"--sslAllowInvalidCertificates"をつけて接続する。

```
mongo --ssl --host mongoDBのホスト名 or IPアドレス:ポート番号 --sslAllowInvalidCertificates
```

## レプリカセットに対するアクセス制御（ユーザ認証）の有効化
### 概要
レプリカセットに対するアクセス制御を有効化するためには内部認証（レプリカセットメンバー間の認証）を有効化する必要がある。  
内部認証の方法は以下の2通りである。

* キーファイル (チャレンジレスポンス認証、SCRAM-SHA-1)
* x.509（公開鍵認証、TLS/SSL）  

この説明ではお手軽に実現できる「キーファイル」を用いた内部認証の有効化およびアクセス制御の有効化を行う。

### 管理ユーザの追加
アクセス制御を有効化する前に管理ユーザーを作っておく。

#### 1.アクセス制御無効化状態でMongoDBのすべてのレプリカセットメンバーを起動
＊＊起動**
```
ToDo：起動コマンドを書く。
```

#### 2.ライマリサーバーに接続
＊＊接続**
```
ToDo：接続コマンドを書く。
```

#### 3.管理ユーザーを追加
adminデータベースへスイッチし管理ユーザーを作成する。  
レプリカセットコマンドである rs.xxxx を利用できるのは clusterMonitor というロールのようだが、ここでは clusterAdmin ロールを追加する。

```
PRIMARY> use admin
PRIMARY> db.createUser({
  user: "admin",
  pwd: "password",
  roles: [
    "userAdminAnyDatabase",
    "dbAdminAnyDatabase",
    "clusterAdmin"
  ]
})
```

### MongoDBの設定変更（アクセス制御有効化）

#### 1.キーファイルの作成
キーファイル は Base64セットの文字列 （[a-zA-Z0-9/+] の64種類） を使った 6～1024文字 のファイルとなる。  
openssl を使った以下のコマンドでランダム文字列を生成できる。

```
$ openssl rand -base64 756 > keyfile
```
(※）1024ではなく756の指定で1024文字のファイルが作成できる。理由は要調査。

キーファイルは以下のようなBase64文字列で構成される内容になる。 

**keyfile**
```
rMvhlWEIzktbhXN+rcTV43z2YKPGsd8YHNNuOVpZLW9bIPx1MaAeGTVullFVY4A5
B0zRpKLXcB347T/m278LK3BNBynB3mVpoe1pPmSYVjpBmo3LhsDKXywb8dU7UrBl
9bgh4NZfNaBcYykuoQsiloWNP5QtMquBymF2bh+1s+aJpvkq1FzAhsJvwcGeILBc
gnBOwZAsDXlE0M1hr0zvsulkyvFDgE2UcS+2tm4yZPKNDygA2HCcXqJypa9L2f1J
dC83SLNxbN4MkeE+NeY3ZE+LFUqTyvb827VhXfCX+S+TpD5h/otiS1GiQnTcBiSB
fYrMhLsOFPU9UYc705XDw48m
```
#### 2.キーファイルをレプリカセットメンバーへ配布
レプリカセットメンバーに作成したキーファイルを配置する。

#### 3.すべてのレプリカセットメンバー設定に認証設定を追加
MongoDB設定ファイル（mongod.conf）に対して security.authorization を有効化し、 security.keyFile 設定を追加する。

**mongod.config**

```
 :
security:
  authorization: enabled
  keyFile: /opt/mongoDB/conf/keyfile
 :
```

#### 4.すべてのレプリカセットメンバーを再起動
各サーバーでmongoコマンドを実行して以下のコマンドを実行してサーバーを停止させる。  
サーバーを停止させる際、ロールバックを避けるため、プライマリサーバーが最後になるよう停止していく。

**停止**
```
SECONDARY> use admin
SECONDARY> db.shutdownServer()
```
（※）shutdownServerコマンドを実行するとmongoコマンドをローカルから接続するようメッセージが出てサーバを停止することができない。どうすれば良いかは要調査。

**開始**
```
ToDo：起動コマンドを書く。
```

### 通常ユーザーの追加

#### 1.プライマリサーバーに管理ユーザーで接続
mongoコマンドでプライマリサーバーに管理ユーザーで接続する。  
接続方法は「接続時にユーザー名とパスワードを指定する方法」と「接続語にユーザー名とパスワードを指定する方法」の2通りある。

##### MongoDB へ接続と同時に認証する

```
# mongo --host 127.0.0.1:8001 -u admin -p Passw0rd --authenticationDatabase admin
```

##### MongoDB へ接続、接続後に認証する

```
# mongo --host 127.0.0.1:8001
PRIMARY> use admin
PRIMARY> db.auth('admin', 'Passw0rd')
```
#### 2.通常ユーザーを追加
データベースを指定して通常ユーザーを追加する。

```
PRIMARY> use test
PRIMARY> db.createUser({
  user: "test",
  pwd: "test",
  roles: [{
    role: "readWrite",
    db: "test"
  }]
})
```

### ユーザー名とパスワードを指定してデータベースへ接続

#### 1.プライマリサーバーに通常ユーザーで接続
mongoシェルでプライマリサーバーに通常ユーザーで接続する。

接続方法は管理ユーザーで接続するのと同じで、 「接続時にユーザー名とパスワードを指定する方法」と「接続語にユーザー名とパスワードを指定する方法」の2通りある。

MongoDB へ接続と同時に認証する

```
# mongo --host 127.0.0.1:8001 -u test -p test --authenticationDatabase test
```
MongoDB へ接続、接続後に認証する

```
# mongo --host 127.0.0.1:8001
PRIMARY> use test
PRIMARY> db.auth(test, test)
```
