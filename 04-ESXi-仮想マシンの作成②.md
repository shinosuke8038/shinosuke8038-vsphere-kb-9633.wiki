# まえおき
本項は[[「03 ESXi 仮想マシンの作成①」|03 ESXi 仮想マシンの作成①]]の続きです。  
前回は仮想マシンを作成し、CentOS8のISOファイルをデータストアにアップロードするところまで行いました。  

<br>

# １．CentOS8のインストール準備

1. 「ナビゲータ」-「仮想マシン」をクリックします。  
⇒仮想マシンの一覧画面が表示されます。 

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607187-4d983980-81ce-11eb-914b-f6635c5e2e12.png" width="80%">

<br><br>

2. OSをインストールする仮想マシンを選択します。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607195-4ec96680-81ce-11eb-8b24-cc2665e49389.png" width="80%">

<br><br>

3. 「アクション」-「設定の編集」をクリックします。  
⇒「設定の編集」画面が表示されます。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607197-4f61fd00-81ce-11eb-83db-0bb641f16dcc.png" width="80%">

<br><br>

4. CentOS8のISOファイルを接続するよう以下の通り設定します。  

項目 | 値
--- | ---
CD/DVD ドライブ1 | データストア ISO ファイル
パワーオン時に接続 | チェックオン
CD/DVD メディア | CentOSのISOファイルを指定

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607201-4ffa9380-81ce-11eb-9141-67c21458460f.png" width="80%">

<br><br>

項目 | 値
--- | ---
強制的にBIOSセットアップ | チェックオン

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607202-4ffa9380-81ce-11eb-928d-09352979c812.png" width="80%">

<br><br>

5. 仮想マシンを選択した状態で「パワーオン」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607203-4ffa9380-81ce-11eb-86ba-7cbb276a38bd.png" width="80%">

<br><br>

6. 「コンソール」-「コンソールを新しいタブで開く」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607206-50932a00-81ce-11eb-87fe-3ddbe26e086a.png" width="80%">

<br><br>

7. 「EFI VMware Virtual SATA CDROM Drive」を選択します。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607207-512bc080-81ce-11eb-82ef-b4e7d1ec55ba.png" width="80%">

<br><br>

8. 「Install CentOS Stream 8-stream」を選択します。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607208-512bc080-81ce-11eb-9898-e719855dc58e.png" width="80%">

<br><br>

9. インストーラがするのを待ちます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607210-51c45700-81ce-11eb-9f1c-c6e6fb351fc6.png" width="80%">

<br><br>

# ２．CentOS8のインストール準備

1. 
2. 
3. 
4. 
5. 
6. 

# あとがき
