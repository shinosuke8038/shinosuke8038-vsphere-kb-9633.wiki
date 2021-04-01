# まえがき
前項：[[「11 Auto Deploy 準備」|11 Auto Deploy 準備]]
仮想マシンを作成し、Auto DeployでESXiをインストールします。

<br><br>

# １．DHCP設定の修正

1. VMware Host Clientへログインします。

2. 「vm_cesx01」と同じ構成で仮想マシンを作成します。  
※仮想マシン名は「vm_cesx02」で作成してください。  
※CD/DVDドライブの設定はデフォルトのままで作成してください。  

3. 「vm_cesx02」をパワーオンし、すぐにパワーオフします。

4. 「vm_cesx02」の設定画面を開き、MACアドレスを確認します。

<img src="https://user-images.githubusercontent.com/80091868/112266271-1f7b2500-8cb7-11eb-9192-7845d7772b9a.png" width="80%">

<br><br>

5. 「UEFI セキュア ブートの有効化」を無効化します。

<img src="https://user-images.githubusercontent.com/80091868/112266275-20ac5200-8cb7-11eb-9585-f47e9a1cb389.png" width="80%">

<br><br>

6. nwsv01にログインします。

7. 以下コマンドを実行します。
```
### cesx02のMACアドレスを先ほど確認した値に修正
vi /etc/dhcp/dhcpd.conf

host cesx02 {
   hardware ethernet 00:00:5e:00:53:00;　<-- ここを修正
   fixed-address 192.168.0.12;
}

### dhcpdサービスの再起動
systemctl restart dhcpd
```

<br><br>

# ３．デプロイルールの作成

1. vSphere Clientへログインします。

2. 「メニュー」-「Auto Deploy」を開きます。

<img src="https://user-images.githubusercontent.com/80091868/112266276-20ac5200-8cb7-11eb-8efd-a51d0d97e373.png" width="80%">

<br><br>

3. 「デプロイルール」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266278-2144e880-8cb7-11eb-9667-8448471daea7.png" width="80%">

<br><br>

4. 「新しいデプロイ ルール」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266279-2144e880-8cb7-11eb-99e5-2ab061c2adaa.png" width="80%">

<br><br>

5. 名前とルールを入力し、「次へ」をクリックします。  

項目 | 値
--- | --- 
名前 | rule-cesx02
パターン| IPv4
IPアドレス| 192.168.0.12

<img src="https://user-images.githubusercontent.com/80091868/112266280-21dd7f00-8cb7-11eb-91cd-87fda7e7ebbe.png" width="80%">

<br><br>

6. 構成に「ホストの場所」「イメージ プロファイル」「ホストプロファイル」を選択し、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266282-21dd7f00-8cb7-11eb-802a-e44feb69aded.png" width="80%">

<br><br>

7. 「Datacenter」を選択し、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266283-22761580-8cb7-11eb-8341-10b161449683.png" width="80%">

<br><br>

8. 「FJT-Addon-for-FujitsuCustomImage_7.0.1-510.1.0」を選択し、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266284-22761580-8cb7-11eb-9e9b-aebf8a3f886f.png" width="80%">

<br><br>

9. 「hp-ref」を選択し、「次へ」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266285-230eac00-8cb7-11eb-93bf-3fe100b399c1.png" width="80%">

<br><br>

10. 設定を確認し、「完了」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266287-230eac00-8cb7-11eb-8cb9-1bdae142dda7.png" width="80%">

<br><br>

11. 作成したデプロイルールが表示されます。  
「ルールの有効化/無効化」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266291-230eac00-8cb7-11eb-9645-95d904b65b09.png" width="80%">

<br><br>

12. 「rule-cesx02」を選択し、「有効化」をクリックします。  
「rule-cesx02」下から上に移動したことを確認し、「OK」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266292-23a74280-8cb7-11eb-8f98-a0214632602b.png" width="80%">

<br><br>

# ４．Auto Deployの実行

1. VMware Host Clientにログインします。

2. 「vm_cesx02」をパワーオンします。

3. 「vm_cesx02」のコンソールを開き、ESXiがブートしていることを確認します。

4. vSphere Clientにログインします。

5. 「cesx02.network.test」がインベントリに追加されるのを待ちます。

<img src="https://user-images.githubusercontent.com/80091868/112266295-23a74280-8cb7-11eb-9eeb-d8fd377ac8b4.png" width="80%">

<br><br>

6. 「cesx02.network.test」を右クリックし、「ホストプロファイル」-「ホストのカスタマイズの編集」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266297-243fd900-8cb7-11eb-91a7-64ac2b8d2fbe.png" width="80%">

<br><br>

7. IPアドレスとサブネットマスクを入力し、「OK」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266300-24d86f80-8cb7-11eb-8086-fa7bcf7555a1.png" width="80%">

<br><br>

8. 「設定」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266303-24d86f80-8cb7-11eb-83e8-1edcc40265e7.png" width="80%">

<br><br>

9. 「ホストプロファイル」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266306-25710600-8cb7-11eb-8979-038ad9954c7b.png" width="80%">

<br><br>

10. 「修正」をクリックし、「修正」をクリックします。

<img src="https://user-images.githubusercontent.com/80091868/112266313-26099c80-8cb7-11eb-83c3-7e88b88df9c7.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/112266309-26099c80-8cb7-11eb-8c8c-32443afdf153.png" width="80%">

<br><br>

11. ESXiに再起動が入り、修正が適用されるのを待ちます。  
再起動後、ステータスが「準拠」状態であることを確認します。

<img src="https://user-images.githubusercontent.com/80091868/112266317-26a23300-8cb7-11eb-8886-ec4df451da95.png" width="80%">

<br><br>

# あとがき
