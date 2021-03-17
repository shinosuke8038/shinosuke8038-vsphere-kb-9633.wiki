# まえがき
ESXiのインストールと一言で言ってもインストール方法は複数あります。  
（以下は私が知っている限りのインストール方法です）
- 対話型インストール
- PXEインストール
- Auto Deployインストール  

<br>

本項では対話型インストールを行うための手順を記載しております。  
（Auto Deployインストールも後々執筆する予定です。）  

<br>

# １．インストーラのダウンロード
[my vmware](https://my.vmware.com/jp/group/vmware/downloads/info/slug/datacenter_cloud_infrastructure/vmware_vsphere/7_0)よりイメージをダウンロードします。  
※my vmwareのアカウントが必要です。

<br>
  
本項では富士通のカスタムISOをダウンロードしました。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110273217-6dcdca00-800f-11eb-8b24-7fec91d51c4a.JPG" width="60%">

<br><br>

# ２．ブータブルUSBの作成
本項ではESXiをインストールする際の媒体としてUSBメモリを媒体として使用する手順を記載します。  

<br>

本項では[Rufus](https://rufus.ie/ja_JP.html)を使用してブータブルUSBを作成しました。  
1. PCにUSBメモリを差し込み、Rufusを起動  
2. 「デバイス」にUSBメモリを選択  
3. 「ブートの種類」で「ISOイメージ」を選択し右の「選択」ボタンをクリック後ESXiインストーラを選択  
4. ボリュームラベルを必要に応じて変更  
5. 「スタート」ボタンをクリックし、イメージをUSBメモリに展開  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110274793-0580e780-8013-11eb-9381-82daf934e486.JPG" width="40%">  

<br><br>

# ３．対話型インストールの実行
ESXiをインストールするための準備ができたのでいよいよインストール開始です。  
1. ブータブルUSBをサーバに差し込みUEFI・BIOSを起動します。
2. USBデバイスを起動デバイスとして選択し起動します。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285553-be9ced00-8026-11eb-8911-bdeddc1f9103.JPG" width="70%">  

<br><br>

インストーラが起動したら指示に従ってインストールを進行します。  
1. 「Welcome to the VMware ESXi 7.0.0 Installation」と表示されたら[Enter]キーを押下します。  
<br>

<img src="https://user-images.githubusercontent.com/80091868/110285554-bf358380-8026-11eb-9b08-546f1ec9700e.JPG" width="70%">  

<br><br>

2. 「End User License Agreement (EULA)」と表示されたら[F11]キーを押下します。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285555-bf358380-8026-11eb-9594-89da2531b9a1.JPG" width="70%">  

<br><br>

3. 「Select a Disk to Install or Upgrade」と表示されたらインストール先のディスクを選択し、[Enter]キーを押下します。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285536-bba1fc80-8026-11eb-841b-545effa54722.JPG" width="70%">  

<br><br>

4. 「Please select a keyboard layout」と表示されたら「Japanese」を選択し、[Enter]キーを押下します。    

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285539-bcd32980-8026-11eb-9e14-5491e1acd42b.JPG" width="70%">  

<br><br>

5. 「Enter a root password」と表示されたら、rootパスワードを入力し、[Enter]キーを押下します。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285540-bcd32980-8026-11eb-982a-1ea237443216.JPG" width="70%">  

<br><br>

6. 「Confirm　Install」と表示されたら、[F11]キーを押下します。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285543-bd6bc000-8026-11eb-8f57-3b9b4d6b5ba3.JPG" width="70%">  

<br><br>

7. 「Installing ESXi 7.0.0」が表示されたら、インストールの進行度が100%になるのを待ちます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285546-bd6bc000-8026-11eb-8830-a1370bd4604c.JPG" width="70%">  

<br><br>

9. 「Installation Complete」が表示されたら、[Enter]キーを押下します。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285548-be045680-8026-11eb-8de3-a6ffaa022b54.JPG" width="70%">  

<br><br>

10. ESXiが再起動するのを待ちます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285551-be045680-8026-11eb-8aec-75825854fe02.JPG" width="70%">  

<br><br>

11. 以下画面が表示されたら起動完了です。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110285552-be9ced00-8026-11eb-9a98-f44ff675117e.JPG" width="70%">  

<br><br>

# あとがき
とりあえず対話型インストール手順としてはここまでです。  
数台インストールするのであればこの方法でよいですが、数百台インストールする場合はとてもお勧めできません。  
そんな時はPXEサーバを用意してPXEまたはAuto Deployでインストールをしましょう。  

<br>

次項：[[「02 ESXi VMware Host Client 接続設定」|02 ESXi VMware Host Client 接続設定]]  
