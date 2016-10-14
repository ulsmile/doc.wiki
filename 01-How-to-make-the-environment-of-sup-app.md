開発環境の導入方法

0. docker、docker-composeを使えるようにしておく
1. githubから環境構築用ディレクトリをcloneしてくる
2. docker-compose up


##１docker、docker-composeを使えるようにしておく

##2 gitから環境構築用ディレクトリをcloneしてくる
ローカルホスト上に
wasepa_devディレクトリを作っておいてください。
作成したディレクトリに移動して

`git clone https://github.com/sivertigo/wasepa_dev.git`

を実行。

##3 docker-compose up
`docker-compose up`
を実行。

これで完了です。
ちなみに、wasepa_appというディレクトリが
docker上に作られるrailsサーバーの/usr/src/wasepa_app
にコピーされるので、中に置いておきたいファイルがあれば入れてからコンポーズしてください

#使い方
これで実行したあとのワーキングディレクトリは
/usr/src/wasepa_app/rails_sample
の上になります。

（編集中ですが、railsとmongoのサーバーを同時にたてるのはできます）