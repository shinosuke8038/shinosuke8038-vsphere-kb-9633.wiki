# まえがき

# １．vCenterデプロイ準備
vCenterのインストーラは[my vmware](https://my.vmware.com/web/vmware/downloads)からダウンロードします。  
※vCenterのバージョンについて7.0 U1を使用したかったのですが評価版は最新バージョンしか利用できないため7.0 U2を使用します。  

1. vCenterのインストーラをデータストアにアップロードします。

2. vm-vcli01にvCenterのインストーラを接続します。
<img src="https://user-images.githubusercontent.com/80091868/111262450-a43ac300-8667-11eb-9746-0927087d816f.png" width="80%">

<br><br>

3. vm-vcliのコンソールを開きます。

4. 端末（terminal）を開きます。

5. 以下コマンドを実行し、インストーラを起動します。
```
ope01@vcli:~$ cd /media/ope01/VMware\ VCSA/vcsa-ui-installer/lin64
ope01@vcli:/media/ope01/VMware VCSA/vcsa-ui-installer/lin64$ ./installer
```

6. vcenterのインストーラが起動したことを確認します。
<img src="https://user-images.githubusercontent.com/80091868/111262434-9e44e200-8667-11eb-879e-fd9c91a92f3e.png" width="80%">

<br><br>

# ２．vCenter GUI デプロイ

1. 右上で言語を設定し、「インストール」をクリックします。

2. 概要を確認し、「次へ」をクリックします。

3. EULAを確認し、「次へ」をクリックします。

4. vCenterのデプロイ先となるESXiの情報を入力し、「次へ」をクリックします。

5. 「証明書に関する警告」が表示された場合は「はい」をクリックします。

6. vCenterの仮想マシン名とrootパスワードを設定し、「次へ」をクリックします。

7. デプロイサイズを選択し、「次へ」をクリックします。

8. vCenterの保存場所を選択し、「次へ」をクリックします。










# あとがき