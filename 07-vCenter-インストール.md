# まえがき
前項：[[「06 Ubuntu インストール」|06 Ubuntu インストール]]  
Ubuntuの仮想マシンを使用してvCenter Serverのインストールを行います。

<br><br>

# １．vCenter Server インストール準備

1. [my vmware](https://my.vmware.com/web/vmware/downloads)よりvCenter Serverのインストーラをダウンロードします。  
※vCenterのバージョンについて7.0 U1を使用したかったのですが評価版は最新バージョンしか利用できないため7.0 U2を使用します。  

1. vCenterのインストーラをデータストアにアップロードします。

2. vm-vcli01にvCenterのインストーラを接続します。

<br><br>

3. vm-vcliのコンソールを開きます。

4. 端末（terminal）を開きます。

5. 以下コマンドを実行し、インストーラを起動します。
```
ope01@vcli:~$ cd /media/ope01/VMware\ VCSA/vcsa-ui-installer/lin64
ope01@vcli:/media/ope01/VMware VCSA/vcsa-ui-installer/lin64$ ./installer
```

6. vcenterのインストーラが起動したことを確認します。

<br><br>

# ２．vCenter GUI デプロイ

1. 右上で言語を設定し、「インストール」をクリックします。

<br><br>

2. 概要を確認し、「次へ」をクリックします。

<br><br>

3. EULAを確認し、「次へ」をクリックします。

<br><br>

4. vCenterのデプロイ先となるESXiの情報を入力し、「次へ」をクリックします。

<br><br>

5. 「証明書に関する警告」が表示された場合は「はい」をクリックします。

<br><br>

6. vCenterの仮想マシン名とrootパスワードを設定し、「次へ」をクリックします。

<br><br>

7. デプロイサイズを選択し、「次へ」をクリックします。

<br><br>

8. vCenterの保存場所を選択し、「次へ」をクリックします。

<br><br>

9. vCenterのネットワークの設定をし、「次へ」をクリックします。

<br><br>

10. 設定内容の確認をし、「完了」をクリックします。

<br><br>

11. ステージ１のデプロイが完了するのを待ちます。

<br><br>

12. 「vCenter Server が正常にデプロイされました。」と表示されたら「続行」をクリックします。

<br><br>

13. 概要を確認し、「次へ」をクリックします。

<br><br>

14. 「SSH アクセス」を有効にし、「次へ」をクリックします。

<br><br>

15. SSO ドメインを設定し、「次へ」をクリックします。

<br><br>

16. 「VMware カスタマ エクスペリエンス向上プログラム(CEIP)に参加する」のチェックを外し、「次へ」をクリックします。

<br><br>

17. 設定の確認を行い、問題がなければ「完了」をクリックします。

<br><br>

18. 警告が表示されたら「OK」をクリックします。

<br><br>

19. セットアップが完了するのを待ちます。

<br><br>

20. 「この vCenter Server は正常にセットアップされました。」と表示されたら「閉じる」をクリックします。

<br><br>


# ３．vSphere Clientへのアクセス
vSphere Clientへアクセスできるか確認します。
```
https://<vCenterのFQDN>/ui/
```


# あとがき
次回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]  
