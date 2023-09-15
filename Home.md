docker-mirakurun-epgstationでNVENCを使えるようにするリポジトリ。

# 初めに
**kazuki0824**さんのリポジトリ（`https://github.com/kazuki0824/EPGStation-nvenc-docker`）を参考に、諸々最新化したものになります。

# インストール
`リポジトリを持ってきます。
Mirakuruの設定ファイルを確認します。特にTunerの設定は環境に合わせてください。
epgstationの設定を確認します。私の環境では、録画ファイルの格納先を触った程度です。
setup.shを実行します。
コンテナを起動します。`



# 動作環境
今のところ、amd86でしかテストしていません。
私の手持ちカードは、1660suoerです。



# Special Thanks for
* **i3-tun様**　　　 docker-mirakrun-epgstationの作者さま
* **kazuki0824様**　NVENCリポジトリの作者さま
* **やまだ様**　　　  ffmpegのNVENC対応で非常に参考にさせていただきました。（`https://qiita.com/yamakenjp/items/7474f210efd82bb28490`）