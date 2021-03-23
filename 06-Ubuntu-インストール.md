# まえがき
前項：[[「05 DNSサーバ構築」|05 DNSサーバ構築]]  
vCenterのインストーラを起動するクライアントとしてVMにubuntuをインストールします。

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


# ３．ubuntu OS 解像度設定

1. ope01ユーザでログインします。

2. 設定を開きます。

<img src="https://user-images.githubusercontent.com/80091868/112082301-76560100-8bc8-11eb-9789-aee1a63e6fd5.png" width="80%">

<br><br>

3. 「デバイス」を選択します。

<img src="https://user-images.githubusercontent.com/80091868/112082037-ff206d00-8bc7-11eb-936b-dbb00f3415a9.png" width="80%">

<br><br>

4. 「解像度」を選択します。

<img src="https://user-images.githubusercontent.com/80091868/112082038-ffb90380-8bc7-11eb-878d-e0ac39ff2bed.png" width="80%">

<br><br>

5. 「1280 x 960(4:3)」を選択します。

<img src="https://user-images.githubusercontent.com/80091868/112082043-00519a00-8bc8-11eb-98ea-f35fdc5d3264.png" width="80%">

<br><br>

6. 「適用」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112082045-00ea3080-8bc8-11eb-9cf7-cdc94766baa5.png" width="80%">

<br><br>

7. 「このディスプレイ設定を保存しますか？」と表示されたら「変更を保存」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112082047-0182c700-8bc8-11eb-9f74-aa18d267528f.png" width="80%">

<br><br>

# ４．ubuntu OS ネットワーク設定

1. [Ctrl]＋[Alt]＋[T]キーを押下し、端末(terminal)を起動します。

2. IPアドレスを設定します。  
```
### コネクションの削除

ope01@vcli:~$ nmcli con show
Name       UUID                                  TYPE      Device
有線接続 1  XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX  ethernet  ens160

ope01@vcli:~$ nmcli con delete "有線接続 1"
接続 '有線接続 1' (XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX) が正常に削除されました。

### コネクションの作成

ope01@vcli:~$ nmcli con add type ethernet con-name ens160 ifname ens160
接続 'ens160' (XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX) が正常に追加されました。

### コネクションの設定

ope01@vcli:~$ nmcli con mod ens160 ipv4.method manual ipv4.address 192.168.0.23/24
ope01@vcli:~$ nmcli con mod ens160 autoconnect yes

### コネクションをアクティブ化

ope01@vcli:~$ nmcli con up ens160
接続が正常にアクティベートされました (D-Bus アクティブパス: /org/freedesktop/NetworkManager/ActiveConnection/XX

### IPアドレスが設定されていることを確認

ope01@vcli:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether XX:XX:XX:XX:XX:XX brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.23/24 brd 192.168.0.255 scope global noprefixroute ens160
       valid_lft forever preferred_lft forever
    inet6 fe80::XXXX:XXXX:XXXX:XXXX/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

3. hostsを設定します。

```
### hostsファイルに「192.168.0.21    vcsa01.network.test」を追記
ope01@vcli:~$ sudo vi /etc/hosts
ope01@vcli:~$ cat /etc/hosts
127.0.0.1       localhost
127.0.1.1       vcin01
192.168.0.21    vcsa01.network.test

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
 
<br><br>

# あとがき
次項：[[「07 vCenter Server インストール」|07 vCenter Server インストール]]  