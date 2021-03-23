# まえがき
前項：[[「05 DNSサーバ構築」|05 DNSサーバ構築]]  
vCenterのインストーラを起動するクライアントとしてVMにUbuntuをインストールします。

<br><br>

# １．ubuntu インストール準備  
ubuntuはサポートされている最新のバージョンとして18.04を使用します。  
> 参考：[vCenter Serverインストーラのシステム要件](https://docs.vmware.com/jp/VMware-vSphere/7.0/com.vmware.vcenter.install.doc/GUID-BA4FA18C-1049-42AA-A5CD-DE863565251B.html)

<br>

1. [富山大学のミラーサイト](http://cdimage-u-toyama.ubuntulinux.jp/releases/18.04.3/)より「ubuntu-ja-18.04.3-desktop-amd64.iso」をダウンロードします。

<br>

2. ubuntuのisoファイルをデータストアにアップロードします。  

<img src="https://user-images.githubusercontent.com/80091868/112077537-1196a880-8bc0-11eb-8056-400d90a16930.png" width="80%">

<br><br>

3. 仮想マシンを以下の構成で作成します。  
下線が引かれている箇所がデフォルト値から変更した箇所です。  

<img src="https://user-images.githubusercontent.com/80091868/112076779-69341480-8bbe-11eb-9c58-321720e545a6.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112076195-5240f280-8bbd-11eb-82a1-e348b2e8364d.png" width="80%">

<br><br>

4. vm_vcin01にubuntuのisoファイルをマウントします。

<img src="https://user-images.githubusercontent.com/80091868/112078121-2b84bb00-8bc1-11eb-8ecd-a2a053fb32f8.png" width="80%">

<br><br>

3. vm_vcin01をパワーオンします。

<img src="https://user-images.githubusercontent.com/80091868/112078312-89190780-8bc1-11eb-85d0-d1e5abfb0e5c.png" width="80%">

<br><br>

4. vm_vcin01のコンソールを開きます。  

<img src="https://user-images.githubusercontent.com/80091868/112078473-d5fcde00-8bc1-11eb-9fb3-17f455678017.png" width="80%">

<br><br>

# ２．ubuntu インストール

1. 「Ubuntuをインストール」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111245726-6ed2ad00-8648-11eb-87ae-698bf58c3ff2.png" width="80%">

<br><br>

2. キーボードレイアウトを日本語に設定し、「続ける」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111245723-6ed2ad00-8648-11eb-9a8b-229d9a47aa1a.png" width="80%">

<br><br>

3. 「通常のインストール」を選択し、「続ける」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111245722-6e3a1680-8648-11eb-935b-e69fd76652c4.png" width="80%">

<br><br>

4. 「ディスクを削除してUbuntuをインストール」を選択し、「インストール」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111245720-6d08e980-8648-11eb-9f53-84e74450a9ee.png" width="80%">

<br><br>

5. 「ディスクに変更を書き込みますか？」と表示されたら「続ける」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111245733-71350700-8648-11eb-8146-331c8a6b9e9c.png" width="80%">

<br><br>

6. 「どこに住んでいますか？」と表示されたら「Tokyo」を選択し、「続ける」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111245731-709c7080-8648-11eb-9bd1-0dc50d7e7581.png" width="80%">

<br><br>

7. 「あなたの情報を入力してください」と表示されたら以下内容を入力し、「続ける」をクリックします。  

項目 | 値 
--- | --- 
あなたの名前 | 空白
コンピュータの名前 | vcin01
ユーザー名の入力 | ope01
パスワードの入力 | 任意のパスワード
パスワードの確認 | 同上

<img src="https://user-images.githubusercontent.com/80091868/112079761-13626b00-8bc4-11eb-9cb4-93d0d5533ca0.png" width="80%">

<br><br>

8. インストールが完了するまで待ちます。
<img src="https://user-images.githubusercontent.com/80091868/111245728-6f6b4380-8648-11eb-8161-a36f75ec6a21.png" width="80%">

<br><br>

9. 「インストールが完了しました」と表示されたら「今すぐ再起動する」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111245727-6f6b4380-8648-11eb-8155-f8c48fd9bec7.png" width="80%">

<br><br>

10. 「Please remove the installation medium, then reboot.」と表示されたら、ubuntuのisoファイルをマウントしないように設定を変更します。
<img src="https://user-images.githubusercontent.com/80091868/112080462-6557c080-8bc5-11eb-9183-4c544fa94df9.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112080464-65f05700-8bc5-11eb-9a12-755e1c21fe9c.png" width="80%">

<br><br>

11.　仮想マシンをパワーオフします。
<img src="https://user-images.githubusercontent.com/80091868/112080699-c7182a80-8bc5-11eb-963c-a02d15dfbb9d.png" width="80%">

<br><br>

12. 警告が出た場合は「はい」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111246853-5bc0dc80-864a-11eb-8a25-d0aaee8a69f2.png" width="80%">

<br><br>

13. 仮想マシンをパワーオンします。
<img src="https://user-images.githubusercontent.com/80091868/112080701-c8495780-8bc5-11eb-85db-dcfbd60a00e7.png" width="80%">

<br><br>

14. ubuntuが起動することを確認します。
<img src="https://user-images.githubusercontent.com/80091868/111247097-c83bdb80-864a-11eb-80e8-d0522963a946.png" width="80%">

<br><br>


# ３．ubuntu OS 設定

1. ope001ユーザでログインします。

2. 解像度設定を「1280 x 1024」に変更します  
「アクティビティ > 設定 > デバイス > ディスプレイ > 解像度」から設定を変更できます。

3. 端末(terminal)を起動します。

4. IPアドレスを設定します。  
以下は設定例です。
```
ope01@vcli:~$ nmcli con show
Name       UUID                                  TYPE      Device
有線接続 1  47abb2c6-8fa8-3177-b712-af1a2ca5042f  ethernet  --
ope01@vcli:~$ nmcli d
DEVICE  TYPE      STATE    CONNECTION
ens160  ethernet  切断済み  --
lo      loopback  管理無し  --
ope01@vcli:~$ nmcli con delete "有線接続 1"
接続 '有線接続 1' (47abb2c6-8fa8-3177-b712-af1a2ca5042f) が正常に削除されました。
ope01@vcli:~$ nmcli con add type ethernet con-name ens160 ifname ens160
接続 'ens160' (7bf72aed-8eae-47fe-add8-6b74fb113fb9) が正常に追加されました。
ope01@vcli:~$ nmcli con mod ens160 ipv4.method manual ipv4.address 172.16.3.15/24
ope01@vcli:~$ nmcli con mod ens160 autoconnect yes
ope01@vcli:~$ nmcli con up ens160
接続が正常にアクティベートされました (D-Bus アクティブパス: /org/freedesktop/NetworkManager/ActiveConnection/22
ope01@vcli:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:2d:fd:c2 brd ff:ff:ff:ff:ff:ff
    inet 172.16.3.15/24 brd 172.16.3.255 scope global noprefixroute ens160
       valid_lft forever preferred_lft forever
    inet6 fe80::46f:4ed8:2c8d:f0cd/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

5. NetworkManager 設定で DNS 処理を無効にする
```
ope01@vcli:~$ sudo vi /etc/NetworkManager/conf.d/90-dns-none.conf
ope01@vcli:~$ sudo systemctl reload NetworkManager
ope01@vcli:~$ sudo cat /etc/NetworkManager/conf.d/90-dns-none.conf
[main]
dns=none
```

6. 名前解決に使用するDNSサーバを指定
```
ope01@vcli:~$ sudo vi /etc/resolv.conf
ope01@vcli:~$ sudo systemctl reload NetworkManager
ope01@vcli:~$ sudo cat /etc/resolv.conf
nameserver     172.16.3.11
domain         tachyon.local
```

7. nsswitch.confの変更  
以下の箇所を修正しました。  
修正前：「hosts:            files mdns4_minimal [NOTFOUND=return] dns myhostname」  
修正後：「hosts:            files dns mdns4_minimal [NOTFOUND=return] myhostname」  
```
ope01@vcli:~$ sudo cp -p /etc/nsswitch.conf /etc/nsswitch.conf_org
ope01@vcli:~$ sudo vi /etc/nsswitch.conf
ope01@vcli:~$ sudo cat /etc/nsswitch.conf
passwd:           compat systemd
group:            compat systemd
shadow:           compat
gshadow:          files

hosts:            files dns mdns4_minimal [NOTFOUND=return] myhostname
networks:         files

protocols:        db files
services:         db files
ethers:           db files
rpc:              db files

netgroup:         nis
```
 
<br><br>

# あとがき
次項：[[「07 vCenter インストール②」|07 vCenter インストール②]]  