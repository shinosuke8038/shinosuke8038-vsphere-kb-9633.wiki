# まえがき
前項：[[「02 ESXi VMware Host Client 接続設定」|02 ESXi VMware Host Client 接続設定]]  
DNSサーバの器となる仮想マシンの作成を行います。  

<br><br>

# １．仮想マシンの作成

1. 「ナビゲータ」-「ホスト」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111730336-8dd57700-88b4-11eb-8582-94e22e30b4f5.png" width="80%">

<br><br>

2. 「仮想マシンの作成/登録」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111730339-8f06a400-88b4-11eb-8d32-a616de617a21.png" width="80%">

<br><br>

3. 「作成タイプの選択」画面で「新規仮想マシンの作成」を選択し、「次へ」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111730340-8f9f3a80-88b4-11eb-926b-4e2a9c01df97.png" width="80%">

<br><br>

4. 「名前とゲスト OS の選択」画面で仮想マシンの名前とゲストOSの種類を選択し、「次へ」をクリックします。  

項目 | 値 | 備考
--- | --- | ---
仮想マシン名 | vm_nwsv01 | vm + hostname
ゲスト OS ファミリ | Linux | 
ゲスト OSのバージョン | CentOS8(64ビット)　| 
<img src="https://user-images.githubusercontent.com/80091868/111730341-8f9f3a80-88b4-11eb-92fd-94c22fe25a73.png" width="80%">

<br><br>

5. 「ストレージの選択」画面で「datastore1」を選択し、「次へ」をクリックします。   
<img src="https://user-images.githubusercontent.com/80091868/111730342-8f9f3a80-88b4-11eb-9b02-70846ab5a77b.png" width="80%">

<br><br>

6. 「設定のカスタマイズ」画面でVMのハードウェアの設定をし、「次へ」をクリックします。  

項目 | 変更前 | 変更後
--- | --- | ---
メモリ | 2048 MB | 2 GB
ハード ディスク1 | 16 GB | 64 GB
ディスク プロビジョニング | シック プロビジョニング<br>(Lazy Zeroed) | シン プロビジョニング
<img src="https://user-images.githubusercontent.com/80091868/111730344-9037d100-88b4-11eb-88a5-82996bad4593.png" width="80%">

<br><br>

7. 「設定の確認」画面で設定に誤りがないことを確認し、「完了」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111730346-9037d100-88b4-11eb-8d56-b412b6e51d72.png" width="80%">

<br><br>

8. 「ナビゲータ」-「仮想マシン」をクリックします。  
作成された仮想マシンが表示されることを確認します。  
<img src="https://user-images.githubusercontent.com/80091868/111730347-90d06780-88b4-11eb-8ff9-f89a6a3b17d9.png" width="80%">


<br><br>

# あとがき  
次は仮想マシンにCentOSをインストールします。 

<br>

次項：[[「04 CentOS8 インストール」|04 CentOS8 インストール]]
