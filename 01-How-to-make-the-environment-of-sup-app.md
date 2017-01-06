
# 1.ローカルにdocker-compose用のディレクトリを持ってくる。
`git clone https://github.com/ulsmile/docker_compose_files.git`

ディレクトリ構成はこんな感じ

.<br>
├── Dockerfile（今回はイメージをすでに作ってあるため、Dockerfileは不要だが一応残してある。）<br>
├── Gemfile<br>
├── Gemfile.lock<br>
├── docker-compose.yml<br>
└── wasepa_app<br>



   
#2. ローカルにrails用のdockerイメージを持ってくる。
`docker pull sivertigo/wasepa_web`
これを使ってwebコンテナを作ります。
このイメージの中身がどうなってるかはDockerfileの中に書いてあります。割愛。


#3. dbコンテナとwebコンテナを立てる

`docker-compose up`を入力。
mongoコンテナを27017:27017でポートを開けて、webコンテナを3000:3000に開けている。
rails sコマンドで-b 0.0.0.0を指定しているので、localhost以外のipアドレスからもアクセスできるようにしているみたいです。

この時使用しているdocker-compose.ymlの中身は以下。

```
version: '2'
services:
    db:
        image: mongo
        ports:
            - "27017:27017"
    web:
        image: sivertigo/wasepa_web #use image from dockerhub by 'docker pull sivertigo/wasepa_web'
        #build: . #use docker-compose build command 
        command: ["rails","server","-p","3000","-b","0.0.0.0"]
        volumes:
            - .:/myapp
        ports:
            - "3000:3000"
        links:
            - db

```
##webサーバーが立ち上がらなかった場合の対処法
railsディレクトリの中のpidファイルを取りのぞきます。
`rm wasepa_app/tmp/pids/server.pid`

システムはこのpidファイルによってサーバーが立っているか識別しているようですが、dockerを使っていると、サーバーは稼働していなくてもこのpidファイルが消えていないことがよくあるそうです。これを消せばサーバーが立たない問題は解決します。

[参考記事](http://qiita.com/Shunsuke-Komuta/items/89c31d647bf42bf2300c)

#4. railsのサーバーが起動しているかの確認
ブラウザを使ってhttp://0.0.0.0:3000/
にアクセスしてみてyay!とか出たら成功です。

![スクリーンショット 2016-11-25 16.21.00.png](https://qiita-image-store.s3.amazonaws.com/0/117369/4e80f85c-26be-4ebb-a7bf-59507e7c048d.png "スクリーンショット 2016-11-25 16.21.00.png")

#後の開発手順
ローカルのwasepa_app内のファイルを書き換えたり、`docker-compose run --rm web なんちゃら`でrailsの機能を使ったりして進めます。

#docker-composeコマンドまとめ

http://docs.docker.jp/compose/reference/docker-compose.html
これにコマンドはのっています。

よく使うのは以下。画像ではエイリアスでdocker-composeをdcと省略してます。
* docker-compose up #サービスをまとめて作成する
> ![スクリーンショット 2016-11-25 16.26.12.png](https://qiita-image-store.s3.amazonaws.com/0/117369/f6d992bc-323e-e8ba-78fa-b71eaf00494d.png "スクリーンショット 2016-11-25 16.26.12.png")

* docker-compose down #立ち上げたコンテナたちをまとめて削除
コンテナを削除するときにはこれを使うとpidファイルも残らずすっきり。

* docker-compose run --rm [service_name] [command] #指定した名前のサービスのコンテナに対し、コマンドを試す
<br>例：`docker-compose run　--rm web ping db`
> ![スクリーンショット 2016-11-25 16.25.19.png](https://qiita-image-store.s3.amazonaws.com/0/117369/2a399e7b-e78e-3400-3367-1ec718717477.png "スクリーンショット 2016-11-25 16.25.19.png")

<br>例２：`docker-compose run --rm web rails g scaffold master`
とか。