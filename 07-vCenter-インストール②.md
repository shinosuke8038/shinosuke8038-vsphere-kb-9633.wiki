# まえがき
前回：[[「06 vCenter インストール」|06 vCenter インストール]]  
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
<img src="https://user-images.githubusercontent.com/80091868/111267913-f8e23c00-866f-11eb-9ead-dc9467402b3c.png" width="80%">

<br><br>

2. 概要を確認し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267915-fa136900-866f-11eb-8991-3ba7dc0aa83e.png" width="80%">

<br><br>

3. EULAを確認し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267917-faabff80-866f-11eb-9e32-f2b43bd1b9fc.png" width="80%">

<br><br>

4. vCenterのデプロイ先となるESXiの情報を入力し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267919-faabff80-866f-11eb-8ec9-3b6a0909d46b.png" width="80%">

<br><br>

5. 「証明書に関する警告」が表示された場合は「はい」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267922-fb449600-866f-11eb-9f0b-f8474807ca59.png" width="80%">

<br><br>

6. vCenterの仮想マシン名とrootパスワードを設定し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267924-fb449600-866f-11eb-9e12-9af6f9245388.png" width="80%">

<br><br>

7. デプロイサイズを選択し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267926-fbdd2c80-866f-11eb-8f41-78513be188fc.png" width="80%">

<br><br>

8. vCenterの保存場所を選択し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267927-fbdd2c80-866f-11eb-8c9a-1fa763a32c76.png" width="80%">

<br><br>

9. vCenterのネットワークの設定をし、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267929-fc75c300-866f-11eb-8be0-8053cdc26e4f.png" width="80%">

<br><br>

10. 設定内容の確認をし、「完了」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111267931-fc75c300-866f-11eb-96c2-7cf210c06bbe.png" width="80%">

<br><br>

11. ステージ１のデプロイが完了するのを待ちます。
<img src="https://user-images.githubusercontent.com/80091868/111267932-fd0e5980-866f-11eb-8898-5935d58ff04e.png" width="80%">

<br><br>

12. 「vCenter Server が正常にデプロイされました。」と表示されたら「続行」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278264-b2dfa500-867c-11eb-9b3a-d0799a441a39.png" width="80%">

<br><br>

13. 概要を確認し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278270-b410d200-867c-11eb-84a2-956a2b499b86.png" width="80%">

<br><br>

14. 「SSH アクセス」を有効にし、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278272-b4a96880-867c-11eb-81de-89ad42f80ed2.png" width="80%">

<br><br>

15. SSO ドメインを設定し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278274-b4a96880-867c-11eb-8c4c-2555b2dadb4c.png" width="80%">

<br><br>

16. 「VMware カスタマ エクスペリエンス向上プログラム(CEIP)に参加する」のチェックを外し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278276-b541ff00-867c-11eb-80cd-9191fe95d571.png" width="80%">

<br><br>

17. 設定の確認を行い、問題がなければ「完了」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278279-b541ff00-867c-11eb-870b-4f5cad964392.png" width="80%">

<br><br>

18. 警告が表示されたら「OK」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278281-b5da9580-867c-11eb-980c-dc273958b759.png" width="80%">

<br><br>

19. セットアップが完了するのを待ちます。
<img src="https://user-images.githubusercontent.com/80091868/111278284-b5da9580-867c-11eb-8c8d-7602029812fb.png" width="80%">

<br><br>

20. 「この vCenter Server は正常にセットアップされました。」と表示されたら「閉じる」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111278286-b6732c00-867c-11eb-8e01-2cf82d33ca3b.png" width="80%">

<br><br>


# ３．vSphere Clientへのアクセス
vSphere Clientへアクセスできるか確認します。
```
https://<vCenterのFQDN>/ui/
```

<img src="https://user-images.githubusercontent.com/80091868/111279426-0999ae80-867e-11eb-8e76-397988920d5f.png" width="80%">








# あとがき
次回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]  
