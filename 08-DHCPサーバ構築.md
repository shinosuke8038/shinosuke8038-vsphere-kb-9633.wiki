# まえがき
前回：[[「07 vCenter インストール②」|07 vCenter インストール②]] 


# １．パッケージのインストール
以下コマンドを実行し、dhcp-serverをインストールします。  
```
[root@vnws01 ~]# dnf -y install dhcp-server
```

# ２．dhcpd.confの修正
dhcpd.confの内容は以下の通りです。
>/etc/dhcp/dhcpd.conf
```
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp-server/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#

option domain-name "tachyon.local";
option domain-name-servers vnws01.tachyon.local;
default-lease-time 28800;
max-lease-time 86400;

authoritative;

subnet 172.16.3.0 netmask 255.255.255.0 {

}
```

# ３．サービスの起動・自動起動の有効化

```
[root@vnws01 ~]# systemctl enable --now dhcpd
```

# あとがき
前回：[[「08 DHCPサーバ構築」|08 DHCPサーバ構築]]  
今回はサービスを起動するためだけの最低限の設定を実施しただけです。  
後ほどAuto Deployを実行するために追加設定を行います。  
