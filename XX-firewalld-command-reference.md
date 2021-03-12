# まえがき
firewalldであれこれする際にコマンドを忘れてしまったので自分で見やすいように作成しようと思いました。  
※CentOS8で検証したコマンドなので他環境で使用できることは保証できません。  

<br>

# １．サービス操作

command | Description
--- | ---
systemctl status firewalld | サービス状態確認
systemctl start firewalld | サービス起動
systemctl stop firewalld | サービス停止
systemctl is-enabled firewalld | サービスの自動起動設定の確認
systemctl enable firewalld | サービスの自動起動設定の有効化
systemctl disable firewalld | サービスの自動起動設定の無効化
firewalld-cmd --reload | 設定の再読み込み

# ２．ゾーン操作

command | Description
--- | ---
firewall-cmd --permanent --get-zones | ゾーンの一覧表示
firewall-cmd --permanent --list-all-zones | 全てのゾーンの詳細情報の表示
firewall-cmd --permanent --zone=<ゾーン名> --list-all | 特定のゾーンの詳細情報の表示
firewall-cmd --permanent --new-zone=<ゾーン名> | ゾーンの作成
firewall-cmd --permanent --delete-zone=<ゾーン名> | ゾーンの削除
firewall-cmd --get-default-zone | デフォルトゾーンの確認
firewall-cmd --set-default-zone=<ゾーン名> | デフォルトゾーンの変更
firewall-cmd --get-active-zones | アクティブゾーンの確認
nmcli connection modify <コネクション名> connection.zone <ゾーン名> | アクティブゾーンの変更

# ３．ルール操作

command | Description
--- | ---
firewall-cmd --permanent --list-services --zone=<ゾーン名> | 許可サービスの確認
firewall-cmd --permanent --add-service=<サービス名> --zone=<ゾーン名> | 許可サービスの追加
firewall-cmd --permanent --remove-service=<サービス名> --zone=<ゾーン名> | 許可サービスの削除
firewall-cmd --permanent --list-ports --zone=<ゾーン名> | 許可ポートの確認
firewall-cmd --permanent --add-port=<ポート番号>/<tcp又はudp> --zone=<ゾーン名> | 許可ポートの追加
firewall-cmd --permanent --remove-port=<ポート番号>/<tcp又はudp> --zone=<ゾーン名> | 許可ポートの削除
firewall-cmd --permanent --list-sources --zone=<ゾーン名> | 許可IPアドレスの確認
firewall-cmd --permanent --add-source=X.X.X.X/XX --zone=<ゾーン名> | 許可IPアドレスの追加
firewall-cmd --permanent --remove-source=X.X.X.X/XX --zone=<ゾーン名> | 許可IPアドレスの削除
firewall-cmd --permanent --list-rich-rules --zone=<ゾーン名> | リッチルールの確認
firewall-cmd --permanent --add-rich-rule="rule family=ipv4 source address=X.X.X.X/XX <br> port protocol=<tcp又はudp> port=<ポート番号> accept" --zone=<ゾーン名> | リッチルールの追加
firewall-cmd --permanent --remove-rich-rule="rule family=ipv4 source address=X.X.X.X/XX <br> port protocol=<tcp又はudp> port=<ポート番号> accept" --zone=<ゾーン名> | リッチルールの削除