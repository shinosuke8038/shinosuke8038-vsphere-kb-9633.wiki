# まえがき
前項：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]   
nwsv01にTFTPサーバ機能を実装します。  
nwsv01にrootユーザでログインして以下手順を実施します。  

<br><br>

# １．パッケージのインストール
以下コマンドを実行し、tftp-server , xinetdをインストールします。  
```
[root@vnws01 ~]# dnf -y --disablerepo=\* --enablerepo=InstallMedia-* install tftp-server xinetd
```

<br><br>

# ２．Firewall設定

```
### tftpサービスを許可
[root@vnws01]# firewall-cmd --permanent --add-service=tftp --zone=public
success
[root@vnws01]# firewall-cmd --reload
success

### 許可サービスにtftpが追加されていることを確認
[root@vnws01]# firewall-cmd --permanent --list-services --zone=public
cockpit dhcp dhcpv6-client dns ssh tftp
```

<br><br>

# ３．サービスの起動・自動起動の有効化

```
[root@vnws01 ~]# systemctl enable --now xinetd
```

<br><br>

# あとがき
次項：[[「10 Auto Deploy 準備」|10 Auto Deploy 準備]]  
