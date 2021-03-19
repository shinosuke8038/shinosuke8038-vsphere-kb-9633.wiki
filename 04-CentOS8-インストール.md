# まえがき
前項：[[「03 ESXi 仮想マシンの作成」|03 ESXi 仮想マシンの作成]]   
作成した仮想マシンにCentOSをインストールします。

# １．データストアへISOファイルをアップロード

1. ISOファイルの入手  
[「CentOS8 Download」](https://www.centos.org/download/)よりCentOS Streamをダウンロードします。

<br><br>

2. 「ナビゲータ」-「ストレージ」をクリックします。   

<br><br>

3. 「データストア」タブをクリックします。  

<br><br>

4. 「データストア ブラウザ」をクリックします。  

<br><br>

5. 「datastore1」を選択し、「ディレクトリの作成」をクリックします。  

<br><br>

6. ディレクトリ名を入力し、「ディレクトリの作成」をクリックします。    

<br><br>

7. 作成したディレクトリを選択し、「アップロード」をクリックします。

<br><br>

8. CentOS8のISOファイルを選択し、「開く」をクリックします。

<br><br>

9. アップロードが完了するとデータストアブラウザにファイルが表示されます。

<br><br>

# ２．ISOファイルのマウント
# まえがき
本項は[[「03 ESXi 仮想マシンの作成①」|03 ESXi 仮想マシンの作成①]]の続きです。  
前回は仮想マシンを作成し、CentOS8のISOファイルをデータストアにアップロードするところまで行いました。  

<br>

# １．インストール準備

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

<img src="https://user-images.githubusercontent.com/80091868/110723502-7fa1ae00-8257-11eb-9ba6-c616f65df7ab.png" width="80%">

<br><br>

8. 「Install CentOS Stream 8-stream」を選択します。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607208-512bc080-81ce-11eb-9898-e719855dc58e.png" width="80%">

<br><br>

9. インストーラがするのを待ちます。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110607210-51c45700-81ce-11eb-9f1c-c6e6fb351fc6.png" width="80%">

<br><br>

# ２．CentOS8 インストール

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

# ３．初期設定

1. 「License Information」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724845-dd36fa00-8259-11eb-936d-dac737295c8f.png" width="80%">

<br><br>

2. 「ライセンス契約に同意します。」をチェックオンし、「完了」をクリックします。
<br>

<img src="https://user-images.githubusercontent.com/80091868/110724842-dc9e6380-8259-11eb-93e6-6bf74bd82f44.png" width="80%">

<br><br>

3. 「設定の完了」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724840-dc9e6380-8259-11eb-9e71-c6fd5af084ef.png" width="80%">

<br><br>

4. 「ようこそ」画面で「次へ」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724838-dc05cd00-8259-11eb-9bfc-6e3472752178.png" width="80%">

<br><br>

5. 「プライバシー」画面で位置情報サービスをオフにし、「次へ」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724836-dc05cd00-8259-11eb-8993-fbbc1db74b22.png" width="80%">

<br><br>

6. 「オンラインアカウント」画面で設定をせず、「スキップ」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724830-dad4a000-8259-11eb-9dda-7ddc88157045.png" width="80%">

<br><br>

7. 「ユーザー情報」画面で「フルネーム」と「ユーザー名」を入力し、「次へ」をクリックします。  
本項ではフルネーム及びユーザ名は「gui」と設定しています。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724851-de682700-8259-11eb-90e4-ed14d73f9b35.png" width="80%">

<br><br>

8. 「パスワード」画面でパスワードを入力し、「次へ」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724849-de682700-8259-11eb-9ed9-7a62cf17fda3.png" width="80%">

<br><br>

9. 「CentOS Stream を使い始める」をクリックします。

<br>

<img src="https://user-images.githubusercontent.com/80091868/110724848-ddcf9080-8259-11eb-800c-a41057c4ea14.png" width="80%">

<br><br>

10. 「初めて使う方へ」画面が表示されることを確認します。

<br>


<img src="https://user-images.githubusercontent.com/80091868/110725985-eb861580-825b-11eb-98d6-48555b3693c3.png" width="80%">

<br><br>

# あとがき
次項：[[「05 DNSサーバ構築」|05 DNSサーバ構築]]



# あとがき


<br><br>


次回：[[「04 ESXi 仮想マシンの作成②」|04 ESXi 仮想マシンの作成②]]
