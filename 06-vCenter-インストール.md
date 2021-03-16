# まえがき
前回：[[「05 DNSサーバ構築」|05 DNSサーバ構築]]  
本項ではESXi上にUbuntuのクライアントマシンを作成し、vCenterのデプロイを実施したいと思います。  

# １．ubuntu インストール準備
ubuntuは[vCenter Serverインストーラのシステム要件](https://docs.vmware.com/jp/VMware-vSphere/7.0/com.vmware.vcenter.install.doc/GUID-BA4FA18C-1049-42AA-A5CD-DE863565251B.html)を確認した結果、サポートされている最新のバージョンとして18.04を使用します。  

<br>

[富山大学のミラーサイト](http://cdimage-u-toyama.ubuntulinux.jp/releases/18.04.3/)より「ubuntu-ja-18.04.3-desktop-amd64.iso」をダウンロードします。

<br>


1. 仮想マシンを以下の構成で作成します。
<img src="https://user-images.githubusercontent.com/80091868/111242044-b43fac00-8641-11eb-9913-3da397b8740a.png" width="80%">
<img src="https://user-images.githubusercontent.com/80091868/111242046-b570d900-8641-11eb-8fda-ee43ec451db4.png" width="80%">

2. ubuntuのisoファイルをデータストアにアップロードします。

3. 仮想マシンにubuntuのisoファイルを接続します。

4. 仮想マシンをパワーオンします。

# ２．ubuntu インストール

# ３．vCenterデプロイ準備

# ４．vCenter GUI デプロイ

# あとがき
次項：[[「06 vCenter インストール」|06 vCenter インストール]]  