# まえがき
本項は[[「01 ESXi 対話型インストール」|01 ESXi 対話型インストール]]の続きです。  
VMware Host Client」へアクセスができるようにネットワーク周りの設定をします。

<br>

# １．VMKernelが使用するNICの設定
ESXi自身が通信に使用するNICを設定します。  

1. コンソール画面で[F2]キーを押下し、ユーザ・パスワードを入力します。
2. 「Configure Management Network」にカーソルを合わせ、[Enter]キーを押下します。
3. 「Network Adapters」にカーソルを合わせ、[Enter]キーを押下します。
4. 使用するNICを選択します。  
MACアドレスを確認し、使用するNICに誤りがないことを確認します。  
NICの「Status」が「Connected」であることを確認します。  
5. [Enter]キーを押下し、「Network Adapters」の設定を保存します。

<br>

# ２．ネットワーク設定
ESXiのIPアドレスを設定します。
本項ではESXiに固定IPを割り当てます。

1. 「IPv4 Configuration」にカーソルを合わせ、[Enter]キーを押下します。
2. 「Set static IPv4 address and network configuration」にカーソルを合わせ、[Space]キーを押下します。
3. 「IPv4 Address」「Subnet Mask」「Default Gateway」を設定し、[Enter]キーを押下します。
4. [ Esc ]キーを押下すると「Configure Management Network: Confirm」と表示されるため[ y ]キーを押下

<br>

# ３．SSHの有効化
デフォルトではESXiのSSHサービスは無効化されているため、有効化しましょう。  
（VMware Host Clientへのアクセスに必要ない設定ですがSSH接続は今後すると思うのでついでに有効化しています。）  

1. 「Troubleshooting Mode Options」にカーソルを合わせ、[Enter]キーを押下します。
2. 「Enable SSH」にカーソルを合わせ、[Enter]キーを押下します。
3. [ Esc ]キーを2回押下し、設定画面を閉じます。

<br>

# ４．VMware Host Clientへのアクセス  
クライアントPCからVMware Host Clientへアクセスできることを確認しましょう。  
※クライアントPCがESXiと通信できる環境が準備されていることを前提とします。  

1. ブラウザを開きVMware Host Clientへアクセス
```
https://<ESXiのIP>/ui/
```
2. 「警告：潜在的なセキュリティリスクあり」と表示された場合は、「詳細情報」をクリック
3. 「危険性を承知で続行」をクリック
4. VMware Host Clientのログイン画面が表示されることを確認
5. ユーザ・パスワードを入力し、ログインできることを確認

<br>

# あとがき  
NICの設定は増設したNICを使用する場合や、NICを複数使用する際に必要です。  
ネットワーク環境はVLANを使用している場合はVLANIDの設定も必要になります。  

<br>

次項では仮想マシンを作成するところまでやります。  



