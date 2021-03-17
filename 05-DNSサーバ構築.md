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

OSインストールでは以下の通り設定しました。

項目 | 値 | 備考
--- | --- | ---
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
以下は設定例です。
```
[root@vnws01 ~]# nmcli con show
NAME    UUID                                  TYPE      DEVICE
ens192  13ca4bc0-4318-4a64-91c6-de734450b2f3  ethernet  ens192
[root@vnws01 ~]# nmcli con mod ens192 ipv4.method manual ipv4.address 172.16.3.11/24
[root@vnws01 ~]# nmcli con mod ens192 autoconnect yes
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



<br>

# ３．DNSサーバ設定
本項ではBINDを使用してDNSサーバを実装します。

1. パッケージのインストール
```
[root@vnws01 ~] yum -y install bind bind-chroot bind-utils

[root@vnws01 ~]# systemctl status named
● named.service - Berkeley Internet Name Domain (DNS)
   Loaded: loaded (/usr/lib/systemd/system/named.service; disabled; vendor preset: disabled)
   Active: inactive (dead)

[root@vnws01 ~]# systemctl status named-chroot
● named-chroot.service - Berkeley Internet Name Domain (DNS)
   Loaded: loaded (/usr/lib/systemd/system/named-chroot.service; disabled; vendor preset: disabled)
   Active: inactive (dead)
[root@vnws01 ~]#
```
2. chroot化
```
[root@vnws01 ~] /usr/libexec/setup-named-chroot.sh /var/named/chroot on
[root@vnws01 ~] ls /var/named
chroot  data  dynamic  named.ca  named.empty  named.localhost  named.loopback  slaves
```
3. named.confの編集  
以下は設定例です。
```
[root@vnws01 ~]# cd /var/named/chroot/etc
[root@vnws01 etc]# ls
crypto-policies  localtime  named  named.conf  named.rfc1912.zones  named.root.key  pki  protocols  services
[root@vnws01 etc]# cp -p named.conf named.conf_`date +%Y%m%d`
[root@vnws01 etc]# ls
crypto-policies  named       named.conf_20210312  named.root.key  protocols
localtime        named.conf  named.rfc1912.zones  pki             services
[root@vnws01 etc]# vi named.conf
```
> named.conf
```
acl "acl-tachyon"{
    172.16.3.0/24;
};

options {
        listen-on port 53 { localhost; };
        #listen-on-v6 port 53 { ::1; };
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
        secroots-file   "/var/named/data/named.secroots";
        recursing-file  "/var/named/data/named.recursing";
        allow-query     { localhost; acl-tachyon; };

        recursion yes;

        dnssec-enable no;
        dnssec-validation no;

        managed-keys-directory "/var/named/dynamic";

        pid-file "/run/named/named.pid";
        session-keyfile "/run/named/session.key";

        /* https://fedoraproject.org/wiki/Changes/CryptoPolicy */
        include "/etc/crypto-policies/back-ends/bind.config";
};

logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

view "internal" {
        zone "." IN {
                type hint;
                file "named.ca";
        };

        match-clients { localhost; acl-tachyon; };
        zone "tachyon.local" {
                type master;
                file "tachyon.local";
        };

        zone "3.16.172.in-addr.arpa" {
                type master;
                file "3.16.172.in-addr.arpa.rev";
        };

        include "/etc/named.rfc1912.zones";
        include "/etc/named.root.key";
};
```

4. 正引きゾーンファイルの作成
```
[root@vnws01 ~] cd /var/named/chroot/var/named
[root@vnws01 named] vi tachyon.local
```
> tachyon.local
```
$TTL 3600
@                IN      SOA vnws01.tachyon.local. root.tachyon.local. (
                         20210312   ; serial
                         3600       ; refresh
                         600        ; retry
                         604800     ; expire
                         86400      ; minimum
)

                 IN      NS     vnws01.tachyon.local.
vnws01           IN      A      172.16.3.11
vweb01           IN      A      172.16.3.12
vbas01           IN      A      172.16.3.13
vnfs01           IN      A      172.16.3.14

vesx01           IN      A      172.16.3.101
vesx02           IN      A      172.16.3.102
vesx03           IN      A      172.16.3.103
vesx04           IN      A      172.16.3.104

vvcs01           IN      A      172.16.3.151
```

5. 逆引きゾーンファイルの作成
```
[root@vnws01 ~] cd /var/named/chroot/var/named
[root@vnws01 named] vi 3.16.172.in-addr.arpa.rev
```
> 3.16.172.in-addr.arpa.rev
```
$TTL 3600
@                IN      SOA vnws01.tachyon.local. root.tachyon.local. (
                         20210312   ; serial
                         3600       ; refresh
                         600        ; retry
                         604800     ; expire
                         86400      ; minimum
)

                 IN      NS    vnws01.tachyon.local.
11               IN      A     vnws01.tachyon.local.
12               IN      A     vweb01.tachyon.local.
13               IN      A     vbas01.tachyon.local.
14               IN      A     vnfs01.tachyon.local.

101              IN      A     vesx01.tachyon.local.
102              IN      A     vesx02.tachyon.local.
103              IN      A     vesx03.tachyon.local.
104              IN      A     vesx04.tachyon.local.

151              IN      A     vvcs01.tachyon.local.

```

6. firewall設定
```
[root@vnws01 ~]# firewall-cmd --permanent --add-service=dns --zone=public
success
[root@vnws01 ~]# firewall-cmd --reload
success
[root@vnws01 ~]# firewall-cmd --permanent --list-services --zone=public
cockpit dhcpv6-client dns ssh
```

7. bind-chrootの起動
```
[root@vnws01 ~]# systemctl enable --now named-chroot
Created symlink /etc/systemd/system/multi-user.target.wants/named-chroot.service → /usr/lib/systemd/system/named-chroot.service.
[root@vnws01 ~]# systemctl status named-chroot
● named-chroot.service - Berkeley Internet Name Domain (DNS)
   Loaded: loaded (/usr/lib/systemd/system/named-chroot.service; enabled; vendor preset: disabled)
   Active: active (running) since Fri 2021-03-12 03:08:56 EST; 14s ago
  Process: 33997 ExecStart=/usr/sbin/named -u named -c ${NAMEDCONF} -t /var/named/chroot $OPTIONS (code=exited, status=>
  Process: 33994 ExecStartPre=/bin/bash -c if [ ! "$DISABLE_ZONE_CHECKING" == "yes" ]; then /usr/sbin/named-checkconf ->
 Main PID: 34000 (named)
    Tasks: 4 (limit: 11371)
   Memory: 58.8M
   CGroup: /system.slice/named-chroot.service
           mq34000 /usr/sbin/named -u named -c /etc/named.conf -t /var/named/chroot
```
<br>

# ４．DNSクライアント設定

1. NetworkManager 設定で DNS 処理を無効にする
```
[root@vnws01 ~]# vi /etc/NetworkManager/conf.d/90-dns-none.conf
[root@vnws01 ~]# systemctl reload NetworkManager
[root@vnws01 ~]# cat /etc/NetworkManager/conf.d/90-dns-none.conf
[main]
dns=none
```

2. 名前解決に使用するDNSサーバを指定
```
[root@vnws01 ~]# vi /etc/resolv.conf
[root@vnws01 ~]# systemctl reload NetworkManager
[root@vnws01 ~]# cat /etc/resolv.conf
nameserver     172.16.3.11
domain         tachyon.local
```

3. DNS動作確認
```
[root@vnws01 ~]# ping vnws01.tachyon.local
PING vnws01.tachyon.local (172.16.3.11) 56(84) bytes of data.
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=1 ttl=64 time=0.065 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=2 ttl=64 time=0.036 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=3 ttl=64 time=0.035 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=4 ttl=64 time=0.037 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=5 ttl=64 time=0.036 ms
^C
--- vnws01.tachyon.local ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 91ms
rtt min/avg/max/mdev = 0.035/0.041/0.065/0.014 ms

[root@vnws01 ~]# ping vnws01
PING vnws01.tachyon.local (172.16.3.11) 56(84) bytes of data.
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=1 ttl=64 time=0.017 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=2 ttl=64 time=0.034 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=3 ttl=64 time=0.035 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=4 ttl=64 time=0.035 ms
64 bytes from vnws01.tachyon.local (172.16.3.11): icmp_seq=5 ttl=64 time=0.035 ms
^C
--- vnws01.tachyon.local ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 126ms
rtt min/avg/max/mdev = 0.017/0.031/0.035/0.008 ms
[root@vnws01 ~]#
```

<br>

# あとがき
DNSができたらvCenterのインストールがいよいよできます！
次項：[[「06 vCenter インストール」|06 vCenter インストール]]  
