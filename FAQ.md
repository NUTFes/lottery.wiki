## Proxmoxでlotteryの`docker image`のビルド時に以下のエラーが発生した。
<img width="989" alt="image" src="https://user-images.githubusercontent.com/50622120/218249546-c0d1a3e9-3fa7-4112-8a09-60017b4fa757.png">

- [解決方法]

オプション→Feature→ネストの許可を行う<br>
ネストの許可をすることで、lxcコンテナにdockerコンテナを開くことを許可する
<img width="682" alt="image" src="https://user-images.githubusercontent.com/50622120/218249580-22844898-6355-41c1-a294-012544797c65.png">
