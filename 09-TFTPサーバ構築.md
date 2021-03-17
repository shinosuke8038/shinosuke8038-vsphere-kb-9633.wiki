# まえがき
前回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]] 


# １．パッケージのインストール
以下コマンドを実行し、dhcp-serverをインストールします。  
```
[root@vnws01 ~]# dnf -y install tftp-server xinetd
```

# ２．サービスの起動・自動起動の有効化

```
[root@vnws01 ~]# systemctl enable --now xinetd
```

# あとがき
前回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]  
