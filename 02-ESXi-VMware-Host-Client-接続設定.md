# まえがき
前項：[[「01 ESXi 対話型インストール」|01 ESXi 対話型インストール]]   
VMware Host Client」へアクセスができるようにネットワーク周りの設定をします。

<br>

# １．VMKernelが使用するNICの設定
ESXi自身が通信に使用するNICを設定します。  

1. コンソール画面で[F2]キーを押下し、ユーザ・パスワードを入力します。

<img src="https://user-images.githubusercontent.com/80091868/112110137-d3b47700-8bf5-11eb-999c-cb5450ca7494.png" width="60%">

<br><br>

2. 「Configure Management Network」にカーソルを合わせ、[Enter]キーを押下します。

<img src="https://user-images.githubusercontent.com/80091868/112110138-d44d0d80-8bf5-11eb-9f7c-f1e51171a036.png" width="60%">

<br><br>

3. 「Network Adapters」にカーソルを合わせ、[Enter]キーを押下します。

<img src="https://user-images.githubusercontent.com/80091868/112110139-d44d0d80-8bf5-11eb-8801-2e55c837d9b7.png" width="60%">

<br><br>

4. 使用するNICを選択します。  
MACアドレスを確認し、使用するNICに誤りがないことを確認します。  
NICの「Status」が「Connected」であることを確認します。  

<img src="https://user-images.githubusercontent.com/80091868/112110141-d4e5a400-8bf5-11eb-8613-d59954a18451.png" width="60%">

<br><br>

5. [Enter]キーを押下し、「Network Adapters」の設定を保存します。

<br><br>

# ２．IPアドレス設定
ESXiのIPアドレスを設定します。
本項ではESXiに固定IPを割り当てます。

1. 「IPv4 Configuration」にカーソルを合わせ、[Enter]キーを押下します。  

<img src="https://user-images.githubusercontent.com/80091868/112110143-d4e5a400-8bf5-11eb-9070-76b3b47cb6a0.png" width="60%">

<br><br>

2. 「Set static IPv4 address and network configuration」にカーソルを合わせ、[Space]キーを押下します。  
「IPv4 Address」「Subnet Mask」を設定し、[Enter]キーを押下します。  

項目 | 値 
--- | --- 
IPv4 Address | 192.168.0.10
Subnet Mask | 255.255.255.0

<img src="https://user-images.githubusercontent.com/80091868/112110123-d1521d00-8bf5-11eb-8073-782f0abcb395.png" width="60%">

<br><br>

3. 「DNS configuration」にカーソルを合わせ、[Enter]キーを押下します。  

<img src="https://user-images.githubusercontent.com/80091868/112110128-d2834a00-8bf5-11eb-8776-b8e8abbee2bf.png" width="60%">

<br><br>

4. 「Use the following DNS server addresses and hostname」にカーソルを合わせ、[Space]キーを押下します。  
「Primary DNS server」「hostname」を設定し、[Enter]キーを押下します。

項目 | 値 
--- | --- 
Primary DNS server | 192.168.0.22
hostname | pesx01

<img src="https://user-images.githubusercontent.com/80091868/112110131-d31be080-8bf5-11eb-85d1-901b6cf9107b.png" width="60%">

<br><br>

5. 「Custom DNS Suffixes」にカーソルを合わせ、[Enter]キーを押下します。  

<img src="https://user-images.githubusercontent.com/80091868/112110132-d31be080-8bf5-11eb-9c56-eaaa3cf88e09.png" width="60%">

<br><br>

6. 「Suffixes」を設定し、[Enter]キーを押下します。

項目 | 値 
--- | --- 
Suffixes | network.test

<img src="https://user-images.githubusercontent.com/80091868/112110133-d3b47700-8bf5-11eb-8d33-3a105813cdac.png" width="60%">

<br><br>

7. [ Esc ]キーを押下すると「Configure Management Network: Confirm」と表示されるため[ y ]キーを押下  

<img src="https://user-images.githubusercontent.com/80091868/112110135-d3b47700-8bf5-11eb-9351-913333c9de42.png" width="60%">

<br><br>

# ３．SSHの有効化
デフォルトではESXiのSSHサービスは無効化されているため、有効化しましょう。  
（VMware Host Clientへのアクセスに必要ない設定ですがSSH接続は今後すると思うのでついでに有効化しています。）  

1. 「Troubleshooting Options」にカーソルを合わせ、[Enter]キーを押下します。  
<img src="https://user-images.githubusercontent.com/80091868/110298422-eea0bc00-8037-11eb-981c-0cc369c46452.JPG" width="60%">

<br><br>

2. 「Enable SSH」にカーソルを合わせ、[Enter]キーを押下します。  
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

2. 「警告：潜在的なセキュリティリスクあり」と表示された場合は、「詳細情報」をクリック  
「危険性を承知で続行」をクリック  

<img src="https://user-images.githubusercontent.com/80091868/112109852-6d2f5900-8bf5-11eb-8838-f32582757c75.png" width="60%">

<br><br>

4. ユーザ・パスワードを入力しログインします。  
<img src="https://user-images.githubusercontent.com/80091868/112109856-6e608600-8bf5-11eb-9663-54bfd03ec202.png" width="60%">

<br><br>

3. 初回ログイン時にCEIPへの参加を促すポップアップが表示されるのでチェックを外し、「OK」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/112109857-6ef91c80-8bf5-11eb-827f-3257a912a4d9.png" width="60%">

<br><br>

# あとがき  
次はVMware Host ClientからDNSサーバ用の仮想マシンを作成します。 

<br>

次項：[[「03 ESXi 仮想マシンの作成」|03 ESXi 仮想マシンの作成]]
