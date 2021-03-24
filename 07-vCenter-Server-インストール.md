# まえがき
前項：[[「06 Ubuntu インストール」|06 Ubuntu インストール]]  
Ubuntuの仮想マシンを使用してvCenter Server（以下「vCenter」と記載）のインストールを行います。

<br><br>

# １．vCenter インストール準備

1. [my vmware](https://my.vmware.com/web/vmware/downloads)よりvCenter のインストーラをダウンロードします。  

2. vCenter のインストーラをデータストアにアップロードします。

<img src="https://user-images.githubusercontent.com/80091868/112092841-b5418200-8bdb-11eb-8ee1-c7b7c8223c01.png" width="80%">

<br><br>

3. vm_vcin01にvCenterのインストーラをマウントします。

<img src="https://user-images.githubusercontent.com/80091868/112092842-b672af00-8bdb-11eb-806a-1c986d88c8ef.png" width="80%">

<br><br>

4. vm_vcin01のコンソールを開きます。

<img src="https://user-images.githubusercontent.com/80091868/112092843-b672af00-8bdb-11eb-9b4c-3f54b586351f.png" width="80%">

<br><br>

5. ope01ユーザでログインします。

6. [Ctrl]＋[Alt]＋[T]キーを押下し、端末(terminal)を起動します。

7. 以下コマンドを実行し、インストーラを起動します。
```
ope01@vcli:~$ cd /media/ope01/VMware\ VCSA/vcsa-ui-installer/lin64
ope01@vcli:/media/ope01/VMware VCSA/vcsa-ui-installer/lin64$ ./installer
```

8. vCenterのインストーラが起動したことを確認します。

<img src="https://user-images.githubusercontent.com/80091868/112092845-b70b4580-8bdb-11eb-925a-898a987f6e4f.png" width="80%">

<br><br>

# ２．vCenter GUI デプロイ

1. 右上で言語を設定し、「インストール」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093076-2bde7f80-8bdc-11eb-8d12-0b9b724c04ea.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112093078-2c771600-8bdc-11eb-8655-987d968b4cf0.png" width="80%">

<br><br>

2. 概要を確認し、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093079-2d0fac80-8bdc-11eb-88e5-10993920dda3.png" width="80%">

<br><br>

3. 同意にチェックを入れ、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093080-2da84300-8bdc-11eb-9d75-9c59e56e679f.png" width="80%">

<br><br>

4. vCenterのデプロイ先となるESXiの情報を入力し、「次へ」をクリックします。

項目 | 値 
--- | --- 
ESXiホスト名 | 192.168.0.10
HTTPSポート | 443
ユーザー名 | root
パスワード | rootユーザのパスワード

<img src="https://user-images.githubusercontent.com/80091868/112093082-2da84300-8bdc-11eb-81e4-e34906e5d88d.png" width="80%">

<br><br>

5. 「証明書に関する警告」が表示された場合は「はい」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093083-2e40d980-8bdc-11eb-8941-a7fded974731.png" width="80%">

<br><br>

6. vCenterの仮想マシン名とrootパスワードを設定し、「次へ」をクリックします。

項目 | 値 
--- | --- 
仮想マシン名 | vm_vcsa01
root パスワードの設定 | 任意のパスワード
root パスワードの確認 | 同上


<img src="https://user-images.githubusercontent.com/80091868/112093084-2e40d980-8bdc-11eb-9e7d-c47b7835dbdf.png" width="80%">

<br><br>

7. デプロイサイズを変更せず、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093085-2ed97000-8bdc-11eb-896f-322495fc4a2a.png" width="80%">

<br><br>

8. 「シン ディスク モードの有効化」にチェックを入れ、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093086-2ed97000-8bdc-11eb-9f82-fbe89bf470e5.png" width="80%">

<br><br>

9. vCenterのネットワークの設定をし、「次へ」をクリックします。

項目 | 値 
--- | --- 
ネットワーク | VM Network
IP バージョン | IPv4
IP 割り当て | 固定
FQDN | vcsa01.network.test
IP アドレス | 192.168.0.21
プリフィックス長 | 24
デフォルトゲートウェイ| 192.168.0.22
DNSサーバ | 192.168.0.22
HTTPポート | 80
HTTPSポート | 443

<img src="https://user-images.githubusercontent.com/80091868/112093088-2f720680-8bdc-11eb-8d46-9dc9a5879203.png" width="80%">

<br><br>

10. 設定内容の確認をし、「完了」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093090-2f720680-8bdc-11eb-9a44-19bd02c4bf22.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112093092-300a9d00-8bdc-11eb-88cc-de80f621be6d.png" width="80%">

<br><br>

11. ステージ１のデプロイが完了するのを待ちます。

<img src="https://user-images.githubusercontent.com/80091868/112093094-300a9d00-8bdc-11eb-81ae-bf35f5244478.png" width="80%">

<br><br>

12. 「vCenter Server が正常にデプロイされました。」と表示されたら「続行」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093096-30a33380-8bdc-11eb-839d-4bb56dea8fbe.png" width="80%">

<br><br>

13. 概要を確認し、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093097-30a33380-8bdc-11eb-9a2e-085befea2f19.png" width="80%">

<br><br>

14. 「SSH アクセス」を有効にし、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093100-313bca00-8bdc-11eb-9271-1e75547ad02e.png" width="80%">

<br><br>

15. SSO ドメインを設定し、「次へ」をクリックします。

項目 | 値 
--- | --- 
ドメイン名 | sso.test
パスワード | 任意のパスワード
パスワードの確認 | 同上

<img src="https://user-images.githubusercontent.com/80091868/112093102-313bca00-8bdc-11eb-9d80-8eadd3a7a515.png" width="80%">

<br><br>

16. 「VMware カスタマ エクスペリエンス向上プログラム(CEIP)に参加する」のチェックを外し、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093103-31d46080-8bdc-11eb-9985-d3ed4f476638.png" width="80%">

<br><br>

17. 設定の確認を行い、問題がなければ「完了」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093105-31d46080-8bdc-11eb-9499-4367df3b2897.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112093107-326cf700-8bdc-11eb-9997-6b38bea8d602.png" width="80%">

<br><br>

18. 警告が表示されたら「OK」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093109-326cf700-8bdc-11eb-8fe4-d97bbeab0b4a.png" width="80%">

<br><br>

19. セットアップが完了するのを待ちます。

<img src="https://user-images.githubusercontent.com/80091868/112093111-33058d80-8bdc-11eb-8ee0-ae71f510b215.png" width="80%">

<br><br>

20. 「この vCenter Server は正常にセットアップされました。」と表示されたら「閉じる」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112093113-33058d80-8bdc-11eb-805a-55c5c862f99c.png" width="80%">

<br><br>

21. vSphere Clientへアクセスできるか確認します。
```
https://<vCenterのFQDN>/ui/
```

<img src="https://user-images.githubusercontent.com/80091868/112093114-339e2400-8bdc-11eb-91bc-c90e4ab50826.png" width="80%">

<br><br>

22. vcin01の電源をオフにします。

<img src="https://user-images.githubusercontent.com/80091868/112093115-339e2400-8bdc-11eb-882d-398550322fe2.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112093116-3436ba80-8bdc-11eb-8376-452d834dcc44.png" width="80%">

<br><br>

# あとがき
次回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]  
