# まえがき
前回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]

# １．Auto Deploy と ImageBuilder の起動
1. VAMIへログインします。
```
https://<vCenterのFQDN>:5480
```

<img src="https://user-images.githubusercontent.com/80091868/112119820-13349080-8c01-11eb-99d0-c922e1243cc6.png" width="80%">

<br><br>

2. 「サービス」を開きます。

<img src="https://user-images.githubusercontent.com/80091868/112119824-1465bd80-8c01-11eb-886f-0d1acffc571a.png" width="80%">

<br><br>

3. 「Auto Deploy」を選択し、「起動タイプの設定」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112119827-14fe5400-8c01-11eb-85d8-36e58bf5b6aa.png" width="80%">

<br><br>

4. 「自動」を選択し、「SET」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112119829-1596ea80-8c01-11eb-8280-7d9fea38346c.png" width="80%">

<br><br>

5. 「起動」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112119831-1596ea80-8c01-11eb-90a9-a669d5616198.png" width="80%">

<br><br>

6. 「ImageBuilder Service」も「Auto Deploy」と同様の手順で起動します。

<img src="https://user-images.githubusercontent.com/80091868/112119832-162f8100-8c01-11eb-943a-52aeea738ee8.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112119835-162f8100-8c01-11eb-8504-090528e00f2b.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112119838-16c81780-8c01-11eb-833b-f415fe706e6a.png" width="80%">

<br><br>


# ２．TFTP サーバへの資材の配置
1. vSphere Clientへログインします。  
※すでにログイン済みの場合は一度ログアウトし、再度ログインを実施してください。  
```
https://<vCenterのFQDN>/ui
```

<img src="https://user-images.githubusercontent.com/80091868/112123171-5c3a1400-8c04-11eb-9158-d6af79b1371d.png" width="80%">

<br><br>

2. 「メニュー」-「Auto Deploy」を開きます。

<img src="https://user-images.githubusercontent.com/80091868/112123176-5cd2aa80-8c04-11eb-813d-e78135842ad8.png" width="80%">

<br><br>

3. 「設定」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112123179-5d6b4100-8c04-11eb-9e7d-042261f35cb5.png" width="80%">

<br><br>

4. 「TFTP ZIP ファイルのダウンロード」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112123182-5e03d780-8c04-11eb-83a0-f2684bfebd01.png" width="80%">

<br><br>

5. 「deploy-tftp.zip」がダウンロードされます。

6. 「deploy-tftp.zip」をvnws01の/var/lib/tftpboot配下に配置し、以下コマンドを実行します。  
```
[root@nwsv01 ~]# cd /var/lib/tftpboot
[root@nwsv01 tftpboot]# unzip deploy-tftp.zip
Archive:  deploy-tftp.zip
 extracting: snponly64.efi.testkey
 extracting: undionly.kpxe.vmw-hardwired
 extracting: undionly.kpxe
 extracting: undionly.0
 extracting: undionly.kpxe.vmw-hardwired-nomcast
 extracting: undionly.kpxe.nomcast
 extracting: snponly64.efi.officialkey
 extracting: undionly.kpxe.debugmore
 extracting: snponly64.efi.vmw-hardwired.testkey
 extracting: undionly.kpxe.debug
 extracting: snponly64.efi.vmw-hardwired
 extracting: snponly64.efi.vmw-hardwired.officialkey
 extracting: snponly64.efi
 extracting: tramp
[root@nwsv01 tftpboot]#
[root@nwsv01 tftpboot]#
[root@nwsv01 tftpboot]# ls
deploy-tftp.zip              snponly64.efi.vmw-hardwired.officialkey  undionly.kpxe.debug
snponly64.efi                snponly64.efi.vmw-hardwired.testkey      undionly.kpxe.debugmore
snponly64.efi.officialkey    tramp                                    undionly.kpxe.nomcast
snponly64.efi.testkey        undionly.0                               undionly.kpxe.vmw-hardwired
snponly64.efi.vmw-hardwired  undionly.kpxe                            undionly.kpxe.vmw-hardwired-nomcast
[root@nwsv01 tftpboot]#
```

# ３．オフラインバンドルのアップロード
1. [my vmware](https://my.vmware.com/group/vmware/downloads/details?downloadGroup=OEM-ESXI70U1-FUJITSU&productId=974)から「VMware-ESXi-7.0.1.update01-16850804-Fujitsu-v510-1-offline_bundle.zip」をダウンロードします。

2. 「メニュー」-「Auto Deploy」を開きます。

<img src="https://user-images.githubusercontent.com/80091868/112123309-7ffd5a00-8c04-11eb-84ad-77ec6482797f.png" width="80%">

<br><br>

4. 「ソフトウェア デポ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112123315-812e8700-8c04-11eb-8502-34a10aec7a33.png" width="80%">

<br><br>

5. 「インポート」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112123317-812e8700-8c04-11eb-9e2b-2b660f95a3e2.png" width="80%">

<br><br>

6. 「参照」をクリックし、ダウンロードしたオフラインバンドルを選択します。
ソフトウェア デポの名前を入力し、「アップロード」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112123320-81c71d80-8c04-11eb-8136-800bdc8b5ae6.png" width="80%">

<br><br>

7. インポートしたオフラインバンドルの情報が画面に表示されます。

<img src="https://user-images.githubusercontent.com/80091868/112123322-81c71d80-8c04-11eb-9aab-7a78cb2c4e5d.png" width="80%">

<br><br>




# あとがき
次回：[[「07 vCenter インストール②」|07 vCenter インストール②]] 
