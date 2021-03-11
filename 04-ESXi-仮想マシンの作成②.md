# まえがき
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

1. 「日本語」を選択し、「続行」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721595-34d26700-8254-11eb-9f24-0a39c87b9096.png" width="80%">

<br><br>

2. 「時刻と日付」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721600-36039400-8254-11eb-8329-e7a47afae5bf.png" width="80%">

<br><br>

3. 地図上の日本をクリックし、「完了」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721601-369c2a80-8254-11eb-8c99-eccdd0e09f6b.png" width="80%">

<br><br>


4. 「root パスワード」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721604-3734c100-8254-11eb-9f7a-ec28475df616.png" width="80%">

<br><br>

5. パスワードを入力し、「完了」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721606-37cd5780-8254-11eb-90f4-7afbec709811.png" width="80%">

<br><br>

6. 「インストール先」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721608-37cd5780-8254-11eb-8b4e-d3205ac80964.png" width="80%">

<br><br>

7. インストール先を変更せず、「完了」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721610-3865ee00-8254-11eb-9ccf-62e72fae5274.png" width="80%">

<br><br>

8. 「ソフトウェアの選択」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721613-38fe8480-8254-11eb-91f9-664f930f2b36.png" width="80%">

<br><br>

9. 「選択した環境用のその他のソフトウェア」から必要となる機能を選択し、「完了」をクリックします。  
本項では以下のソフトウェアを選択しています。
    - ファイルとストレージサーバー
    - ネットワークファイルシステムクライアント
    - ネットワークサーバー
    - ベーシック Web サーバー
    - レガシーな UNIX 互換性
    - 開発ツール

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721616-39971b00-8254-11eb-92ea-05d6c3452727.png" width="80%">

<br><br>

10. 「ネットワークとホスト名」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721621-3a2fb180-8254-11eb-8ca7-c8809b70bdc9.png" width="80%">

<br><br>

11. ホスト名を必要に応じて変更し、「完了」をクリックします。  
本項ではホスト名を「centos8」に変更しています。  

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721622-3ac84800-8254-11eb-83e5-411b25ee7b65.png" width="80%">

<br><br>

12. 「インストールの開始」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721623-3ac84800-8254-11eb-9465-5a0733d660bd.png" width="80%">

<br><br>

13. インストールが完了するのを待ちます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110721628-3b60de80-8254-11eb-8e39-d71754ff756d.png" width="80%">

<br><br>

14. 「システムの再起動」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110723104-e07cb680-8256-11eb-94ad-9022ea5210f8.png" width="80%">

<br><br>

# あとがき
次項：[[「05 DNSサーバ構築」|05 DNSサーバ構築]]

