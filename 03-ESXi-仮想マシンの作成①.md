# まえがき
本項は[[「02 ESXi VMware Host Client 接続設定」|02 ESXi VMware Host Client 接続設定]]の続きです。  
仮想マシンを作成し、CentOS8をインストールするところまでやります。  

<br>

# １．仮想マシンの作成
VMware Host Clientより仮想マシンを作成します。  

1. 「ナビゲータ」-「ホスト」をクリックします。  
⇒ESXiの詳細画面が表示されます。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566045-cbd6ea80-8192-11eb-93e7-0063a68b2141.JPG" width="80%">

<br><br>

2. 「仮想マシンの作成/登録」をクリックします。
⇒新規仮想マシンの作成ウィザードが表示されます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566048-cd081780-8192-11eb-9e24-e7c39b6bca74.JPG" width="80%">

<br><br>

3. 「作成タイプの選択」画面で「新規仮想マシンの作成」を選択し、「次へ」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566052-ce394480-8192-11eb-9776-5776910bc3c7.JPG" width="80%">

<br><br>

4. 「名前とゲストOSの選択」画面で仮想マシンの名前とゲストOSの種類を選択し、「次へ」をクリックします。  
本項では名前を「vm_centos8」にしています。  
ゲストOSは「CentOS 8 (64 ビット)」を選択します。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566053-ce394480-8192-11eb-973c-afae4605d0b8.JPG" width="80%">

<br><br>

5. 「ストレージの選択」画面でVMをどのデータストアに作成するか選択し、「次へ」をクリックします。  
本項ではデフォルトでインストール先に作成される「datastore1」を選択しています。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566057-ced1db00-8192-11eb-954f-f583a9e56a74.JPG" width="80%">

<br><br>

6. 「設定のカスタマイズ」画面でVMのハードウェアの設定をし、「次へ」をクリックします。  
本項では特に変更しませんでした。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566059-cf6a7180-8192-11eb-9eec-97cadfba7b56.JPG" width="80%">

<br><br>

7. 「設定の確認」画面で設定に誤りがないことを確認し、「完了」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566060-cf6a7180-8192-11eb-8f4d-8726f2c12178.JPG" width="80%">

<br><br>

8. 「ナビゲータ」-「仮想マシン」をクリックします。  
⇒仮想マシンの一覧画面が表示されます。ここで先ほど作成したVMが表示されることを確認します。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110566061-d0030800-8192-11eb-86ef-b979e58b828c.JPG" width="80%">

<br><br>



<br>

# ２．ISOファイルのアップロード
CentOS8のISOを入手し、それをデータストアにアップロードしましょう。  
※ブラウザによってアップロードできるファイルサイズの上限があるので気を付けてください。 

1. ISOファイルの入手  
[「CentOS8 Download」](https://www.centos.org/download/)よりCentOS Streamをダウンロードしましょう。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575295-fb412380-81a1-11eb-9410-e1f249f2cdbe.png" width="80%">

<br><br>

2. 「ナビゲータ」-「ストレージ」をクリックします。   
⇒デバイス一覧画面が表示されます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575309-fed4aa80-81a1-11eb-8391-5ebd090f96c5.png" width="80%">

<br><br>

3. 「データストア」タブをクリックします。  
⇒データストア一覧画面が表示されます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575308-fed4aa80-81a1-11eb-9d18-6a319fea4806.png" width="80%">

<br><br>

4. 「データストア ブラウザ」をクリックします。  
⇒「データストア ブラウザ」画面が表示されます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575307-fe3c1400-81a1-11eb-9460-2104b27ad67e.png" width="80%">

<br><br>

5. 「datastore1」を選択し、「ディレクトリの作成」をクリックします。  
⇒「新しいディレクトリ」画面が表示されます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575305-fe3c1400-81a1-11eb-8e0d-c17764993456.png" width="80%">

<br><br>

6. ディレクトリ名を入力し、「ディレクトリの作成」をクリックします。  
本項ではディレクトリ名を「iso」で作成しています。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575304-fda37d80-81a1-11eb-90b2-5bc4bb3b434e.png" width="80%">

<br><br>

7. 作成したディレクトリを選択し、「アップロード」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575303-fda37d80-81a1-11eb-82a5-53f72d1858b0.png" width="80%">

<br><br>

8. CentOS8のISOファイルを選択し、「開く」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575302-fd0ae700-81a1-11eb-875b-19affcf92e3e.png" width="80%">

<br><br>

9. アップロードが開始されるので完了するのを待ちます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110576012-490a5b80-81a3-11eb-9680-c38eb3379f6d.png" width="80%">

<br><br>

10. アップロードが完了するとデータストアブラウザにファイルが表示されます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110575297-fc725080-81a1-11eb-83f9-08830ea2e1dc.png" width="80%">

<br><br>

# あとがき
思っていた以上に長くなってしまったので仮想マシンの作成は前編と後編で分けようと思います。  

<br>


次回：[[「04 ESXi 仮想マシンの作成②」|04 ESXi 仮想マシンの作成②]]
