# 前置き
ESXiのインストールと一言で言ってもインストール方法は様々だと思います。  
（以下は私が知っている限りのインストール方法です）
- 対話型インストール
- PXEインストール
- Auto Deployインストール  

<br>

PXE、Auto Deployに関しては環境が必要となるため  
基本的に初回のインストールは対話型インストールになるかと思います。  

<br>

本稿では対話型インストールを行うための手順を記載しております。  
（Auto Deployインストールも後々執筆する予定です。）  

<br>

# １．インストーラのダウンロード
[my vmware](https://my.vmware.com/jp/group/vmware/downloads/info/slug/datacenter_cloud_infrastructure/vmware_vsphere/7_0)よりイメージをダウンロードします。  
私は富士通のカスタムISOをダウンロードしました。  

<br>

![Fujitsu-Custom-ISO](https://user-images.githubusercontent.com/80091868/110273217-6dcdca00-800f-11eb-8b24-7fec91d51c4a.JPG)

<br>

# ２．ブータブルUSBの作成
ESXiをインストールする際の媒体としては複数あるかと思いますが  
本稿ではUSBメモリを媒体として使用する手順を記載します。  

<br>

私は[Rufus](https://rufus.ie/ja_JP.html)を使用してブータブルUSBを作成しました。  
1. PCにUSBメモリを差し込み、Rufusを起動  
2. デバイスにUSBメモリを選択  
3. ブートの種類は「ISOイメージ」を選択し、右の「選択」ボタンをクリックし、ESXiインストーラを選択  
4. ボリュームラベルを必要に応じて変更  
5. 「スタート」ボタンをクリックし、イメージをUSBメモリに展開  

<br>

![rufus-002](https://user-images.githubusercontent.com/80091868/110274793-0580e780-8013-11eb-9381-82daf934e486.JPG)

<br>

# ３．対話型インストールの実行








