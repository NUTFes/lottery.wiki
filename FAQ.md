## lxcのコンテナのネストが許可されていない時に発生するエラー
<img width="989" alt="image" src="https://user-images.githubusercontent.com/50622120/218249546-c0d1a3e9-3fa7-4112-8a09-60017b4fa757.png">

- [解決方法]

オプション→Feature→ネストの許可を行う<br>
ネストの許可をすることで、lxcコンテナにdockerコンテナを開くことを許可する
<img width="682" alt="image" src="https://user-images.githubusercontent.com/50622120/218249580-22844898-6355-41c1-a294-012544797c65.png">

## ディスクが足りない際に発生するエラー
<img width="994" alt="image" src="https://user-images.githubusercontent.com/50622120/218250025-5b92097f-6dba-4478-bc3e-6af7921add31.png">

- [解決方法]

ディスク容量を増やす

リソース→ディスクのリサイズから以下のように容量を増やす<br>
<img width="356" alt="image" src="https://user-images.githubusercontent.com/50622120/218250250-74625dad-aa4d-40d0-963a-6b5c24cd287a.png">

## mysqlに入りたい時は？
-　[解決方法]

直接DBがあるVMに入ることはできないので、lotteryのlxcから以下のコマンドを叩く
```
mysql -h [ホスト名] -u [username] -p 
```