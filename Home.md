Welcome to the shinosuke8038-vsphere-kb-9633 wiki!  

# １．作成するサーバ
本手順で作成するサーバは以下の通りです。      

ホスト名 | OS | 説明
--- | --- | ---
pesx01 | ESXi 7.0 U1 | 最初に物理サーバにインストールするESXi
cesx01 | ESXi 7.0 U1| pesx01上にリファレンスホストとして作成するESXi
cesx02 | ESXi 7.0 U1 | pesx01上にAuto Deployを用いて作成するESXi
vcsa01 | vCenter Server Appliance 7.0 U2 | ESXiの管理やAuto Deployに使用
nwsv01 | Cent OS 8 Stream | DNS/DHCP/TFTPサーバ
vcin01 | Ubuntu 18.04 | vCSAのインストーラを起動するクライアント

イメージとしてはpesx01を物理サーバに構築し、その他をpesx01上にVMとして構築します。  

<img src="https://user-images.githubusercontent.com/80091868/111578722-062a3280-87f8-11eb-9766-baa836a14bbf.png" width="60%">



<br><br>



# ２．ハードウェア スペック
各サーバのスペックは以下の通りです。  

ホスト名 | CPU数 | メモリサイズ | ディスクサイズ
--- | ---: | ---: | ---:
pesx01 | 6 | 32 GB | 2.7 TB
cesx01 | 4 | 8 GB | 256 GB
cesx02 | 4 | 8 GB | 256 GB
vcsa01 | 2 | 12 GB | 415 GB
nwsv01 | 1 | 2 GB | 64 GB
vcin01 | 1 | 4 GB | 16 GB



<br><br>



# ３．ネットワーク構成
ネットワークアドレス・ドメインは以下の通りです。  

項目 | 値 
--- | --- 
ネットワークアドレス | 192.168.0.0/24
ドメイン（DNS） | network.test

各サーバのIPアドレスは以下の通りです。  

ホスト名 | IP アドレス
--- | --- 
pesx01 | 192.168.0.10
cesx01 | 192.168.0.11
cesx02 | 192.168.0.12
vcsa01 | 192.168.0.21
nwsv01 | 192.168.0.22
vcin01 | 192.168.0.23




