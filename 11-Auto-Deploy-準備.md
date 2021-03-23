# まえがき
前回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]

# １．Auto Deploy と ImageBuilder の起動
1. VAMIへログインします。
```
https://<vCenterのFQDN>:5480
```

<img src="https://user-images.githubusercontent.com/80091868/111423044-09a7b600-8733-11eb-81d0-321c6472252f.png" width="80%">

<br><br>

2. 「サービス」を開きます。

<img src="https://user-images.githubusercontent.com/80091868/111423048-0ad8e300-8733-11eb-8d22-f2670fd34580.png" width="80%">


<br><br>

3. 「Auto Deploy」を選択し、「起動タイプの設定」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423051-0ad8e300-8733-11eb-824b-d5750c539858.png" width="80%">


<br><br>

4. 「自動」を選択し、「SET」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423052-0ad8e300-8733-11eb-9a5f-021551b3e848.png" width="80%">


<br><br>

5. 「起動」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423054-0b717980-8733-11eb-9853-8f4a434e7aba.png" width="80%">


<br><br>

6. 「ImageBuilder Service」を選択し、「起動タイプの設定」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423055-0b717980-8733-11eb-93e7-c71a8de9ef0d.png" width="80%">

<br><br>

7. 「自動」を選択し、「SET」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423059-0c0a1000-8733-11eb-9984-703261cb67cc.png" width="80%">

<br><br>

8. 「起動」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423060-0c0a1000-8733-11eb-80e2-d6ced7e1c8a6.png" width="80%">

<br><br>





# ２．TFTP サーバへの資材の配置
1. vSphere Clientへログインします。
```
https://<vCenterのFQDN>/ui
```

<img src="https://user-images.githubusercontent.com/80091868/111423289-67d49900-8733-11eb-99c7-3e614c98fc7d.png" width="80%">

<br><br>

2. 「メニュー」-「Auto Deploy」を開きます。

<img src="https://user-images.githubusercontent.com/80091868/111423291-686d2f80-8733-11eb-8272-4328bb65767e.png" width="80%">

<br><br>

3. 「設定」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423292-6905c600-8733-11eb-9d51-25765af02f45.png" width="80%">

<br><br>

4. 「TFTP ZIP ファイルのダウンロード」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111423294-6905c600-8733-11eb-981a-c66cb7a78063.png" width="80%">

<br><br>

5. 「deploy-tftp.zip」がダウンロードされます。

6. 「deploy-tftp.zip」をvnws01の/var/lib/tftpboot配下に解凍します。  
/var/lib/tftpboot配下が以下の通りになっていればよいです。
```
[root@vnws01 ~]# ll /var/lib/tftpboot/
合計 4348
-rw-r--r-- 1 root root 2213344  3月 17 01:33 deploy-tftp.zip
-rw-r--r-- 1 root root  223744  3月 17  2021 snponly64.efi
-rw-r--r-- 1 root root  228544  3月 17  2021 snponly64.efi.officialkey
-rw-r--r-- 1 root root  227320  3月 17  2021 snponly64.efi.testkey
-rw-r--r-- 1 root root  223744  3月 17  2021 snponly64.efi.vmw-hardwired
-rw-r--r-- 1 root root  228544  3月 17  2021 snponly64.efi.vmw-hardwired.officialkey
-rw-r--r-- 1 root root  227320  3月 17  2021 snponly64.efi.vmw-hardwired.testkey
-rw-r--r-- 1 root root     107  3月 17  2021 tramp
-rw-r--r-- 1 root root  129547  3月 17  2021 undionly.0
-rw-r--r-- 1 root root  129547  3月 17  2021 undionly.kpxe
-rw-r--r-- 1 root root  100286  3月 17  2021 undionly.kpxe.debug
-rw-r--r-- 1 root root  104863  3月 17  2021 undionly.kpxe.debugmore
-rw-r--r-- 1 root root  129157  3月 17  2021 undionly.kpxe.nomcast
-rw-r--r-- 1 root root  129637  3月 17  2021 undionly.kpxe.vmw-hardwired
-rw-r--r-- 1 root root  129272  3月 17  2021 undionly.kpxe.vmw-hardwired-nomcast
```


# ３．dhcpのpxeブート設定の追記

1. vnws01にSSHログインします。

2. /etc/dhcp/dhcpd.confに以下の設定を追記します。
```
allow booting;
allow bootp;
option client-system-arch code 93 = unsigned integer 16;

class "pxeclients" {
   match if substring(option vendor-class-identifier, 0, 9) = "PXEClient";
   next-server 172.16.3.11;
   if option client-system-arch = 00:07 or option client-system-arch = 00:09 {
      filename = "snponly64.efi.vmw-hardwired";
   } else {
      filename = "undionly.kpxe.vmw-hardwired";
   }
}
```

# ４．オフラインバンドルのアップロード
1. 「FUJITSU Custom Image for VMware ESXi 7.0 U1 Offline Bundle」を[my vmware](https://my.vmware.com/group/vmware/downloads/details?downloadGroup=OEM-ESXI70U1-FUJITSU&productId=974)からダウンロードします。

2. vSphere Clientにログインします。

3. 「メニュー」-「Auto Deploy」を開きます。

<img src="https://user-images.githubusercontent.com/80091868/111425149-11b52500-8736-11eb-9ed2-ce257c6b5df4.png" width="80%">

<br><br>

4. 「ソフトウェア デポ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111425153-124dbb80-8736-11eb-828a-40d03096d88d.png" width="80%">

<br><br>

5. 「インポート」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111425154-12e65200-8736-11eb-8716-e9f55b55efd4.png" width="80%">

<br><br>

6. 「参照」をクリックし、ダウンロードしたオフラインバンドルを選択します。  
ソフトウェア デポの名前を入力し、「アップロード」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/111425155-12e65200-8736-11eb-8c23-66cefc6e8721.png" width="80%">

<br><br>

7. インポートしたオフラインバンドルの情報が画面に表示されます。

<img src="https://user-images.githubusercontent.com/80091868/111425157-137ee880-8736-11eb-8c70-f0ac79b9874f.png" width="80%">

<br><br>




# あとがき
次回：[[「07 vCenter インストール②」|07 vCenter インストール②]] 
