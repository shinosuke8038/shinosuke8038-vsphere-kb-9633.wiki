# まえがき
前項：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]] 
nwsv01にTFTPサーバ機能を実装します。  
nwsv01にrootユーザでログインして以下手順を実施します。  

# １．パッケージのインストール
以下コマンドを実行し、tftp-server , xinetdをインストールします。  
```
[root@vnws01 ~]# dnf -y --disablerepo=\* --enablerepo=InstallMedia-* install tftp-server xinetd
```

# ２．サービスの起動・自動起動の有効化

```
[root@vnws01 ~]# systemctl enable --now xinetd
```

# ３．Firewall設定

```
### dnsサービスを許可
[root@vnws01]# firewall-cmd --permanent --add-service=tftp --zone=public
success
[root@vnws01]# firewall-cmd --reload
success

### 許可サービスにdnsが追加されていることを確認
[root@vnws01]# firewall-cmd --permanent --list-services --zone=public
cockpit dhcpv6-client dns ssh
```
# あとがき
前回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]  
