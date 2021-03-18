Welcome to the shinosuke8038-vsphere-kb-9633 wiki!  

# １．作成するサーバ
本手順で作成するサーバは以下の通りです。    
※ホスト名は適宜変更してください。  

ホスト名 | OS | 説明
--- | --- | ---
pesx01 | ESXi 7.0 U1 | 最初にサーバにインストールするESXi
cesx01 | ESXi 7.0 U1| pesx01上にリファレンスホストとして作成するESXi
cesx02 | ESXi 7.0 U1 | pesx01上にAuto Deployを用いて作成するESXi
vcsa01 | vCenter Server Appliance 7.0 U2 | ESXiの管理やAuto Deployに使用
nwsv01 | Cent OS 8 Stream | DNS/DHCP/TFTPサーバ
vcin01 | Ubuntu 18.04 | vCSAのインストーラを起動するクライアント

<br><br>
イメージとしてはpesx01を物理サーバに構築し、その他をpesx01上に作成します。  

<img src="https://user-images.githubusercontent.com/80091868/111578722-062a3280-87f8-11eb-9766-baa836a14bbf.png" width="50%">



# ２．ハードウェア スペック
各サーバを本手順では以下のスペックで作成しております。  
※こちらもホスト名同様適宜変更してください。  

ホスト名 | CPU数 | メモリサイズ | ディスクサイズ
--- | ---: | ---: | ---:
pesx01 | 6 | 32 GB | 2.7 TB
cesx01 | 4 | 8 GB | 256 GB
cesx02 | 4 | 8 GB | 256 GB
vcsa01 | 2 | 12 GB | 415 GB
nwsv01 | 1 | 2 GB | 32 GB
vcin01 | 1 | 4 GB | 16 GB

# ３．ネットワーク構成
ネットワークアドレス・ドメインは以下の通りです。  
ドメインはDNS用とvCenterのSSO用の2種類必要になります。

項目 | 値 
--- | --- 
ネットワークアドレス | 192.168.0.0/24
ドメイン（NW） | network.test
ドメイン（SSO） | sso.test

各サーバのIPアドレスは以下の通りです。  

ホスト名 | IP アドレス
--- | --- 
pesx01 | 192.168.0.10
cesx01 | 192.168.0.11
cesx02 | 192.168.0.12
vcsa01 | 192.168.0.21
nwsv01 | 192.168.0.22
vcin01 | 192.168.0.23




