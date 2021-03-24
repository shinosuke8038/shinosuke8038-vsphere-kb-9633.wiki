# まえがき
前項：[[「03 ESXi 仮想マシンの作成」|03 ESXi 仮想マシンの作成]]   
作成した仮想マシンにCentOSをインストールします。

# １．データストアへISOファイルをアップロード

1. ISOファイルの入手  
[「CentOS8 Download」](https://www.centos.org/download/)よりCentOS Streamをダウンロードします。
<img src="https://user-images.githubusercontent.com/80091868/111737888-bf097380-88c3-11eb-9128-21ad69ec3a10.png" width="80%">

<br><br>

2. 「ナビゲータ」-「ストレージ」をクリックします。   
<img src="https://user-images.githubusercontent.com/80091868/111737894-c0d33700-88c3-11eb-8632-5e98b55ef0cc.png" width="80%">

<br><br>

3. 「データストア」タブをクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111737895-c0d33700-88c3-11eb-8b77-1f27a400ee54.png" width="80%">

<br><br>

4. 「データストア ブラウザ」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111737897-c16bcd80-88c3-11eb-8e7d-61ffbe67461a.png" width="80%">

<br><br>

5. 「datastore1」を選択し、「ディレクトリの作成」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111737899-c16bcd80-88c3-11eb-9b2d-1bd139937454.png" width="80%">

<br><br>

6. ディレクトリ名を入力し、「ディレクトリの作成」をクリックします。    
<img src="https://user-images.githubusercontent.com/80091868/111737900-c2046400-88c3-11eb-9edb-8abd57bf7861.png" width="80%">

<br><br>

7. 作成したディレクトリを選択し、「アップロード」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111737902-c2046400-88c3-11eb-9fe8-5db022f60f3a.png" width="80%">

<br><br>

8. CentOS8のISOファイルを選択し、「開く」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111737903-c29cfa80-88c3-11eb-8b43-89726d328cc5.png" width="80%">

<br><br>

9. アップロードが完了するとデータストアブラウザにファイルが表示されます。
<img src="https://user-images.githubusercontent.com/80091868/111737904-c29cfa80-88c3-11eb-903e-f2e8df1a6bb8.png" width="80%">

<br><br>

# ２．ISOファイルのマウント

1. 「ナビゲータ」-「仮想マシン」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111738105-1c9dc000-88c4-11eb-8349-4d65f5c421f3.png" width="80%">

<br><br>

2. OSをインストールする仮想マシンを選択し、「アクション」-「設定の編集」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111738108-1dceed00-88c4-11eb-8e73-8042c0362044.png" width="80%">

<br><br>

3. 以下の設定を変更します。  

項目 | 値
--- | ---
CD/DVD ドライブ1 | データストア ISO ファイル
パワーオン時に接続 | チェックオン
CD/DVD メディア | CentOSのISOファイル

<img src="https://user-images.githubusercontent.com/80091868/111738112-1dceed00-88c4-11eb-8515-cf87bfbc1ece.png" width="80%">

<br><br>

4. 仮想マシンを選択し「パワーオン」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738113-1e678380-88c4-11eb-971f-16486ca7c9aa.png" width="80%">

<br><br>

# ３．CentOS インストール

1. 「コンソール」-「コンソールを新しいタブで開く」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738591-fc223580-88c4-11eb-8e13-d5143c656f94.png" width="80%">

<br><br>

2. 「Install CentOS Stream 8-stream」にカーソルを合わせ、[Enter]キーを押下します。
<img src="https://user-images.githubusercontent.com/80091868/111738593-fcbacc00-88c4-11eb-8b86-3e2026809886.png" width="80%">

<br><br>

3. 「日本語」を選択し、「続行」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738595-fd536280-88c4-11eb-895b-a84e761e9690.png" width="80%">

<br><br>

4. 「時刻と日付」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738597-fd536280-88c4-11eb-980f-714f699b9629.png" width="80%">

<br><br>

5. 地図上の日本をクリックし、「完了」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738598-fdebf900-88c4-11eb-8de6-3950fc2db3b6.png" width="80%">

<br><br>


6. 「root パスワード」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738601-fe848f80-88c4-11eb-8e4d-be46db96a312.png" width="80%">

<br><br>

7. パスワードを入力し、「完了」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738602-fe848f80-88c4-11eb-8d09-d62800f8be52.png" width="80%">

<br><br>

8. 「インストール先」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738603-ff1d2600-88c4-11eb-89e8-42882433afb9.png" width="80%">

<br><br>

9. インストール先を変更せず、「完了」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738605-ff1d2600-88c4-11eb-8f68-eee380abc262.png" width="80%">

<br><br>

10. 「ソフトウェアの選択」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738606-ff1d2600-88c4-11eb-9410-c43316948d10.png" width="80%">

<br><br>

11. 以下の内容を選択し、「完了」をクリックします。  
- ベース環境
    - サーバー
- ソフトウェア
    - ネットワークサーバー
    - レガシーな UNIX 互換性
    - 開発ツール
<img src="https://user-images.githubusercontent.com/80091868/111738608-ffb5bc80-88c4-11eb-857c-098133b0d6b8.png" width="80%">

<br><br>

12. 「ネットワークとホスト名」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738609-004e5300-88c5-11eb-8d4a-4d859846cb14.png" width="80%">

<br><br>

13. ホスト名を「nwsv01」に変更し、「適用」をクリックします。  
現在のホスト名が変更されたことを確認し、「完了」をクリックします。  
<img src="https://user-images.githubusercontent.com/80091868/111738610-004e5300-88c5-11eb-8f76-f5ce1cf16c9f.png" width="80%">

<br><br>

14. 「インストールの開始」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738613-00e6e980-88c5-11eb-92bf-6a5e6fc87952.png" width="80%">

<br><br>

15. インストールが完了するのを待ちます。
<img src="https://user-images.githubusercontent.com/80091868/111738615-00e6e980-88c5-11eb-8798-2a134ed12d91.png" width="80%">

<br><br>

16. 「システムの再起動」をクリックします。
<img src="https://user-images.githubusercontent.com/80091868/111738617-017f8000-88c5-11eb-88e6-57e2529ebb34.png" width="80%">

<br><br>

17. 再起動後、ログインプロンプトが表示されることを確認します。
<img src="https://user-images.githubusercontent.com/80091868/111738618-02181680-88c5-11eb-9b2e-3120d08b0e55.png" width="80%">

<br><br>

# あとがき
次はOSの基本的な設定とDNSサーバの構築を行います。

<br><br>

次項：[[「05 DNSサーバ構築」|05 DNSサーバ構築]]
