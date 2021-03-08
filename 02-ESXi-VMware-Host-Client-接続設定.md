# まえがき
本項は[[「01 ESXi 対話型インストール」|01 ESXi 対話型インストール]]の続きです。  
VMware Host Client」へアクセスができるようにネットワーク周りの設定をします。

<br>

# １．VMKernelが使用するNICの設定
ESXi自身が通信に使用するNICを設定します。  

1. コンソール画面で[F2]キーを押下し、ユーザ・パスワードを入力します。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110296022-2ce8ac00-8035-11eb-9715-baef036927f7.JPG" width="60%">

<br><br>

2. 「Configure Management Network」にカーソルを合わせ、[Enter]キーを押下します。
<br>

<img src="https://user-images.githubusercontent.com/80091868/110296027-2d814280-8035-11eb-865b-ab117b9fe882.JPG" width="60%">

<br><br>

3. 「Network Adapters」にカーソルを合わせ、[Enter]キーを押下します。
<br>

<img src="https://user-images.githubusercontent.com/80091868/110296030-2e19d900-8035-11eb-8ba2-675646a3bb3b.JPG" width="60%">

<br><br>

4. 使用するNICを選択します。  
MACアドレスを確認し、使用するNICに誤りがないことを確認します。  
NICの「Status」が「Connected」であることを確認します。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110296032-2e19d900-8035-11eb-8e8f-aa3497259c31.JPG" width="60%">

<br><br>

5. [Enter]キーを押下し、「Network Adapters」の設定を保存します。

<br><br>

# ２．IPアドレス設定
ESXiのIPアドレスを設定します。
本項ではESXiに固定IPを割り当てます。

1. 「IPv4 Configuration」にカーソルを合わせ、[Enter]キーを押下します。
<br>

<img src="https://user-images.githubusercontent.com/80091868/110297531-f2800e80-8036-11eb-81ac-3ee4760d6406.JPG" width="60%">

<br><br>

2. 「Set static IPv4 address and network configuration」にカーソルを合わせ、[Space]キーを押下します。
<br>

<img src="https://user-images.githubusercontent.com/80091868/110297524-f0b64b00-8036-11eb-8eea-248c1425bfe6.JPG" width="60%">

<br><br>

3. 「IPv4 Address」「Subnet Mask」「Default Gateway」を設定し、[Enter]キーを押下します。
<br>

<img src="https://user-images.githubusercontent.com/80091868/110297529-f1e77800-8036-11eb-9724-2c4990670a84.JPG" width="60%">

<br><br>

4. [ Esc ]キーを押下すると「Configure Management Network: Confirm」と表示されるため[ y ]キーを押下  
<br>

<img src="https://user-images.githubusercontent.com/80091868/110297530-f1e77800-8036-11eb-9077-6c30a803f48b.JPG" width="60%">

<br><br>

# ３．SSHの有効化
デフォルトではESXiのSSHサービスは無効化されているため、有効化しましょう。  
（VMware Host Clientへのアクセスに必要ない設定ですがSSH接続は今後すると思うのでついでに有効化しています。）  

1. 「Troubleshooting Mode Options」にカーソルを合わせ、[Enter]キーを押下します。
<br>

<img src="https://user-images.githubusercontent.com/80091868/110298422-eea0bc00-8037-11eb-981c-0cc369c46452.JPG" width="60%">

<br><br>

2. 「Enable SSH」にカーソルを合わせ、[Enter]キーを押下します。
<br>
<img src="https://user-images.githubusercontent.com/80091868/110298430-efd1e900-8037-11eb-9128-9e8948a177d8.JPG" width="60%">

<br><br>

3. [ Esc ]キーを2回押下し、設定画面を閉じます。

<br><br>

# ４．VMware Host Clientへのアクセス  
クライアントPCからVMware Host Clientへアクセスできることを確認しましょう。  
※クライアントPCがESXiと通信できる環境が準備されていることを前提とします。  

1. ブラウザを開きVMware Host Clientへアクセス
```
https://<ESXiのIP>/ui/
```
<br><br>

2. 「警告：潜在的なセキュリティリスクあり」と表示された場合は、「詳細情報」をクリック
<br>

<img src="https://user-images.githubusercontent.com/80091868/110298679-36274800-8038-11eb-9fe7-6e51b2b71181.JPG" width="60%">

<br><br>

3. 「危険性を承知で続行」をクリック
<br>

<img src="https://user-images.githubusercontent.com/80091868/110298686-37587500-8038-11eb-9dd0-adbd3a04294a.JPG" width="60%">

<br><br>

4. VMware Host Clientのログイン画面が表示されることを確認
<br>

<img src="https://user-images.githubusercontent.com/80091868/110298688-37587500-8038-11eb-8491-cb859212bfca.JPG" width="60%">

<br><br>

5. ユーザ・パスワードを入力し、ログインできることを確認
<br>

<img src="https://user-images.githubusercontent.com/80091868/110298691-37f10b80-8038-11eb-9e45-5431ab682bb2.JPG" width="60%">

<br><br>

# あとがき  
NICの設定は増設したNICを使用する場合や、NICを複数使用する際に必要です。  
ネットワーク環境はVLANを使用している場合はVLANIDの設定も必要になります。  

<br>

次項では仮想マシンを作成するところまでやります。  
[[「03 ESXi 仮想マシンの作成」|03 ESXi 仮想マシンの作成]]
