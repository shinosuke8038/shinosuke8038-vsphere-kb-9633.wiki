# まえがき
前回：[[「04 ESXi 仮想マシンの作成②」|04 ESXi 仮想マシンの作成②]]  

<br>

# １．仮想マシン作成
DNSサーバ用の仮想マシンを作成しましょう。  
本項で使用している仮想マシンの主な設定値は以下の通りです。
項目 | 値 | 備考
--- | --- | ---
仮想マシン名 | vm-vnws01 | 
メモリ | 2GB | 
ハードディスク | 32GB | 
ネットワークアダプタ | VM Network | 
ホスト名 | vnws01 | 
ベース環境 | サーバー | GUI不要
ソフトウェアの選択 | ネットワークサーバー<br>レガシーな UNIX 互換性<br>開発ツール |

<br>

# ２．OS基本設定
1. rootユーザでログインします。
```
[root@vnws01 ~]
```

2. SELinuxを無効化します。
```
[root@vnws01 ~] getenforce  
Enforcing  
[root@vnws01 ~] vi /etc/selinux/config  
### 「SELINUX=enforcing」を「SELINUX=disabled」に修正します。  
[root@vnws01 ~] reboot  

### 再起動後に、SELinuxの状態を確認
[root@vnws01 ~] getenforce
Disabled

```
3. IPアドレスを設定します。
```
[root@vnws01 ~]# nmcli con show
NAME    UUID                                  TYPE      DEVICE
ens192  13ca4bc0-4318-4a64-91c6-de734450b2f3  ethernet  ens192
[root@vnws01 ~]# nmcli con mod ens192 ipv4.method manual ipv4.address 172.16.3.11/24
[root@vnws01 ~]# nmcli con up ens192
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/1)
[root@vnws01 ~]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:d9:c6:0d brd ff:ff:ff:ff:ff:ff
    inet 172.16.3.11/24 brd 172.16.3.255 scope global noprefixroute ens192
       valid_lft forever preferred_lft forever
    inet6 fe80::674:103c:9c3f:46ee/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

4. aaaaaaaaaaaa
```
[root@vnws01 ~]
```
5. aaaaaaaaaaaa
```
[root@vnws01 ~]
```
6. aaaaaaaaaaaa
```
[root@vnws01 ~]
```


<br>

# ３．DNSサーバ設定

<br>

# ４．DNSクライアント設定

<br>

# ５．DNS動作確認

<br>

# ６．

# あとがき