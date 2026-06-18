*This project has been created as part of the 42 curriculum by amakino.*

# 👑 Born2beRoot - Complete System Administration Guide

---

# 🇺🇸 ENGLISH SECTION

## 1. Description
This project is a fundamental introduction to system administration, virtualization, and network security. The objective is to set up a secure, minimal Debian 13 (Trixie) server under strict security guidelines. It includes configuring logical partition management (LVM) with encryption, a hardened password policy, sudo restrictions, SSH key/password authentication with root-login disabled, a custom host-monitoring script running via cron, and an active firewall (UFW).
Furthermore, the bonus part implements a fully-functional WordPress site deployed with a compliant, lightweight Lighttpd web server, MariaDB for the database, and PHP-FPM, following the absolute prohibition of Nginx and Apache.

---

## 2. OS Comparison: Debian vs Rocky Linux
Choosing the right operating system is vital for server stability, maintenance, and compatibility.

| Feature | Debian GNU/Linux (Selected) | Rocky Linux |
| :--- | :--- | :--- |
| Origin / Type | Independent, community-driven, non-commercial. | Community enterprise OS designed to be 100% bug-for-bug compatible with Red Hat Enterprise Linux (RHEL). |
| Package Manager| `apt` and `aptitude` (uses `.deb` packages). | `dnf` and `rpm` (uses `.rpm` packages). |
| Stability | Ultra-stable. Uses thoroughly tested, older software versions ("stable" branch). | Enterprise-grade stability. Designed for heavy corporate production servers. |
| Security Module| AppArmor (Path-based MAC, easier to configure). | SELinux (Label-based MAC, highly complex). |
| Pros | Lightweight, massive software repositories, very easy to troubleshoot due to vast community documentation. | Perfect preparation for RHEL-based enterprise environments, highly professional and standardized lifecycle. |
| Cons | Slower to adopt bleeding-edge kernel features or software versions. | Steeper learning curve, smaller repository selection out-of-the-box compared to Debian. |

### 🔍 Apt vs Aptitude (Debian Package Managers)
* `apt` (Advanced Package Tool): The standard command-line tool. It is lightweight, fast, and handles basic package installation, updates, and removal.
* `aptitude`: A higher-level packaging tool that includes a text-based interactive menu (TUI). It features a vastly superior dependency resolution engine. If a package conflicts with another, `apt` will fail and stop, while `aptitude` will propose multiple resolution paths (such as upgrading, downgrading, or keeping packages back) for the administrator to choose.

---

## 3. Main Design Choices & Feature Comparisons

### 🔒 AppArmor vs SELinux (Mandatory Access Control)
* AppArmor: Restricts system capabilities and resources on a path-based approach. Security profiles associate program files with specific directory permissions (e.g., allowing `/usr/bin/vim` to write only to specific user directories). It is easy to write and read.
* SELinux (Security-Enhanced Linux): Restricts processes using a label-based approach. Every process, file, port, and hardware device is assigned a security context label. Policies dictate whether a label A can talk to label B. It is extremely secure but exceptionally complex to manage.

### 🛡️ UFW vs Firewalld (Firewalls)
* UFW (Uncomplicated Firewall): A lightweight, command-line interface designed to simplify the configuration of standard Linux packet filtering rules (`iptables`/`nftables`). Extremely easy to read and manipulate via basic commands like `ufw allow 80/tcp`.
* Firewalld: A dynamic daemon that manages firewall rules using zones (e.g., public, work, home) and services. It allows changing settings on-the-fly without dropping active network connections, making it ideal for enterprise servers.

### 💻 VirtualBox vs UTM (Virtualization Tools)
* VirtualBox: A widely used, open-source hypervisor for x86 hardware. Highly compatible across Linux, Windows, and Intel-based Macs. It offers graphical management interfaces and robust virtual hardware controls.
* UTM: A lightweight virtualization application built on top of QEMU, optimized specifically for Apple Silicon (M1/M2/M3) Macs. It uses macOS native Apple Virtualization Framework for near-native performance on ARM architectures.

---

## 4. Partitioning & LVM (Logical Volume Manager)
To maximize security and flexible storage management, the disk is partitioned using LVM with LUKS encryption (under `/dev/sda5_crypt`), splitting system directories into isolated, resilient logical volumes (LVs).

### 📊 LVM Architecture Concept
```
[ Physical Disk: /dev/sda5 ] ──> [ LUKS Encryption: /dev/sda5_crypt ]
│
[ Physical Volume (PV): sda5_crypt ]
│
[ Volume Group (VG): LVMGroup / amakino42-vg ]
│
┌────────────────┬───────────────┬─────┴──────────┬──────────────┐
[LV: root]       [LV: swap]      [LV: home]       [LV: var]      [LV: srv] ...
(10GB)          (2.3GB)          (5GB)            (3GB)          (3GB)
```

* Why LVM?: Unlike rigid legacy physical partitioning, LVM pools disk space. This allows system administrators to dynamically expand or shrink partitions (Logical Volumes) on-the-fly without unmounting or risking data corruption, simply by drawing from the unused space in the Volume Group.
* Storage Isolation: Placing directories like `/var`, `/tmp`, and `/var/log` into distinct LVs prevents malicious users or runaway log files from writing infinitely, filling the disk, and crashing the entire operating system (`/` root partition).

---

## 5. Security & Configuration Mandates

### 🛡️ Sudo Hardening Policies
Configured in `/etc/sudoers` using `visudo`:
* Sudo Authentication Limit: Restricted to 3 attempts.
* Custom Error Message: Custom message displayed on password failure.
* I/O Logging: Active session auditing. Inputs/outputs are recorded into `/var/log/sudo/`.
* TTY Requirement: Sudo commands can only be executed within a valid, allocated TTY session (prevents automated web exploitation scripts from running elevated commands).
* Restricted Path: Executable paths restricted to secure system binaries: `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`

### 🔑 Password Policy Hardening
* Expiration: Passwords expire every 30 days (`/etc/login.defs`).
* Modification Window: Minimum interval between modifications set to 2 days.
* Warning Window: Users are warned 7 days prior to expiration.
* Complexity Rules: Configured in `/etc/pam.d/common-password` via `pam_pwquality.so`:
* Minimum length of 10 characters.

Must contain at least 1 uppercase, 1 lowercase, and 1 numeric character.
* No more than 3 consecutive identical characters (e.g., `aaa` is banned).
* Cannot contain the active username.
* Root password is also strictly bound to these configurations.

---

## 6. The Monitoring Script (`monitoring.sh`)
The script regularly broadcasts server health status directly to all terminal consoles using `wall` every 10 minutes, managed through `cron`.

### 📊 Script Architecture
* Architecture / Kernel: Extracts from `uname -a`.
* Physical & Virtual CPUs: Counts sockets from `/proc/cpuinfo`.
* Memory & Disk Usage: Parses outputs of `free -m` and `df -Bg`.
* CPU Load: Calculates load percentages via `top` or `vmstat`.
* LVM Status: Safely evaluates if `lsblk` contains `lvm` types.
* Active Connections & Users: Audits sockets (`ss`) and currently logged-in sessions (`who`).
* IP & MAC Addresses: Parses network interface cards via `ip addr`.
* Sudo Logs: Counts executed entries in `/var/log/sudo/`.

---

## 7. Bonus: WordPress Deployment via Lighttpd (No Nginx/Apache!)
According to the evaluation sheet, Nginx and Apache2 are strictly prohibited for the bonus.
Thus, Lighttpd was selected as the highly compliant, secure, lightweight web server.

### 🌐 LNMP Stack Topology
```
[ Host Browser (http://localhost:8080) ]
│ (Port Forwarding: Host 8080 -> Guest 80)
▼
[ Lighttpd (Port 80) ]
│ (Communicates via FastCGI socket: /run/php/php8.4-fpm.sock)
▼
[ PHP-FPM 8.4 Process Manager ]
│ (Executes WordPress PHP files & queries database)
▼
[ MariaDB Database (Port 3306) ] (wpuser @ localhost)
```

---

## 8. Step-by-Step Command History (All Commands Used)

### System Cleanup (Removing Nginx)
```bash
# Safely stop and purge Nginx config files completely
systemctl stop nginx
apt purge -y nginx nginx-common nginx-core
apt autoremove -y
```

### Installing and Configuring Lighttpd & PHP-FPM
```bash
# Install PHP-FPM and essential modules for WordPress
apt install -y php-fpm php-mysql php-curl php-gd php-intl php-mbstring php-soap php-xml php-zip

# Install Lighttpd
apt install -y lighttpd

# Enable FastCGI modules on Lighttpd
lighty-enable-mod fastcgi
# Crucial Debian 13 Fix: Enable php-fpm specifically (avoiding default php-cgi crash)
lighty-enable-mod fastcgi-php-fpm

# Apply and restart
systemctl restart php8.4-fpm
systemctl restart lighttpd
```

### MariaDB Setup (WP Database and User)
```bash
# Start secure installation wizard
mariadb-secure-installation

# Log in to MariaDB
mariadb -u root -p

# Execute SQL Commands
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'Queen_20020618';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### WordPress Installation & Ownership Transfer
```bash
# Download WordPress package
apt install -y wget
cd /tmp
wget https://ja.wordpress.org/latest-ja.tar.gz
tar -xzf latest-ja.tar.gz

# Clear web public directory and copy assets
rm -rf /var/www/html/*
cp -r /tmp/wordpress/* /var/www/html/

# Secure web server permissions (Crucial for WordPress file modifications/uploads)
chown -R www-data:www-data /var/www/html/
```

### Firewall Rules (UFW)
```bash
# Allow web traffic on port 80
ufw allow 80/tcp
ufw status
```

---

## 9. Evaluation Checklist: How to Perform Defense Tasks

During the evaluation, the examiner will ask you to perform certain administrative actions. Here are the exact commands:

### 👤 1. Create a New User & Assign Group
```bash
# Create user
useradd -m -g user42 evaluser
passwd evaluser # Must comply with password complexity policy!

# Create group "evaluating"
groupadd evaluating

# Assign user to the evaluating group
usermod -aG evaluating evaluser

# Confirm group assignments
id evaluser
```

### 🏷️ 2. Change Hostname
```bash
# Set new hostname (e.g., evaluator42)
hostnamectl set-hostname evaluator42

# Open /etc/hosts and update references
vim /etc/hosts

# Reboot machine to apply completely
reboot
```

### 🛡️ 3. Open and Close Port 8080 in UFW
```bash
# Show current status
ufw status

# Allow port 8080
ufw allow 8080/tcp

# Show status to prove rule was added
ufw status

# Delete the port 8080 rule
ufw delete allow 8080/tcp

# Confirm deletion
ufw status
```

### 🕰️ 4. Modify Cron Execution Frequency (to 1-minute intervals)
```bash
# Edit crontab for root
crontab -e

# Locate the line:
*/10 * * * * /usr/local/bin/monitoring.sh
# Change to (remove /10):
* * * * * /usr/local/bin/monitoring.sh
```

### 🔕 5. Disable Automatic Script Startup (WITHOUT touching or modifying the script)
The evaluation criteria asks to prevent the script from broadcasting at server startup without altering the script or its permissions.
The mechanism running the script is the Cron service. By disabling the service itself, the script will not run.
```bash
# Stop cron service immediately
systemctl stop cron

# Disable cron service on startup
systemctl disable cron

# To re-enable after evaluation:
systemctl enable cron
systemctl start cron
```

---

## 10. AI Usage Disclosure
* AI was utilized as a virtual infrastructure architect to troubleshoot the strict network routing rules, secure local sockets for PHP-FPM, configure PAM policy configurations, and design a compliant transition from Nginx to Lighttpd due to the bonus constraints.

---
---

# 🇯🇵 日本語セクション

## 1. プロジェクト概要
本プロジェクトは、システム管理、仮想化、およびネットワークセキュリティを総合的に学習するための基礎課題です。
VirtualBox上に、極めてセキュリティ要件の厳しい、最小構成の Debian 13 (Trixie) サーバーを構築します。本プロジェクトには、LUKSによるLVM暗号化パーティション設計、堅牢なパスワードポリシーの制定、Sudo利用の監査と制限、SSHによる鍵認証およびパスワード認証の整備（root直接ログインの禁止）、Cronを用いたサーバー監視スクリプトのバックグラウンド自動実行、およびUFW（ファイアウォール）によるポート遮断が含まれます。
また、ボーナス課題では「NginxおよびApacheの利用禁止」という厳格なルールの下、軽量Webサーバー Lighttpd、データベース MariaDB、および高速実行環境 PHP-FPM を使用したWordPress環境のデプロイを完全実装しています。

---

## 2. OSの比較：Debian vs Rocky Linux
サーバーを安全かつ長期にわたって運用するため、OSの設計思想と特徴を理解することは極めて重要です。

| 項目 | Debian GNU/Linux (採用) | Rocky Linux |
| :--- | :--- | :--- |
| 開発元 / 属性 | 非営利・完全コミュニティ主導による、独立したディストリビューション。 | Red Hat Enterprise Linux (RHEL) と100%完全互換を目指したコミュニティOS。 |
| パッケージ管理| `apt` および `aptitude` （`.deb` パッケージを使用）。 | `dnf` および `rpm` （`.rpm` パッケージを使用）。 |
| 安定性基準 | 徹底的に検証された「安定版（Stable）」パッケージのみをリリース。極めて安定。 | 企業のエンタープライズサーバー用途。商用利用に耐えうる抜群の堅牢性。 |
| アクセス制御 | AppArmor （パスベースのアクセス制御。設定が比較的容易）。 | SELinux （ラベルベースのアクセス制御。極めて詳細だが難解）。 |
| メリット | 動作が極めて軽量、リポジトリが豊富、日本語を含むネット上のドキュメントが膨大。 | RHELの検証に最適、プロのインフラエンジニアのデファクトスタンダード。 |
| デメリット | 安定を最優先するため、最新のパッケージ（カーネル等）が導入されるのが遅い。 | 個人用途には難易度が高く、Debianと比較すると初心者向けのトラブルシューティング情報が少なめ。 |

### 🔍 Apt と Aptitude の本質的な違い
* `apt` (Advanced Package Tool): Debianの標準的なコマンドライン管理ツール。動作が軽快で、基本的なパッケージの導入やアップデートを高速に処理します。
* `aptitude`: より高度な依存関係解決エンジンを備えたパッケージツール（TUI画面も提供）。パッケージ同士の依存関係が複雑に衝突（競合）した際、`apt`は「インストール不可」とエラーで停止しますが、`aptitude`は「特定のパッケージをダウングレードする」「別のパッケージを削除する」といった複数の解決プランを自動で提示し、システム管理者が選択できるようにします。

---

## 3. 主要な設計と技術の比較

### 🔒 AppArmor vs SELinux（強制アクセス制御）
* AppArmor: ファイルの「フルパス」に基づいて制限をかけます。「このフォルダにあるこのファイルだけを、このプログラム（Vimなど）に読み書きさせる」という直感的なセキュリティルール（プロファイル）を適用します。構造がシンプルで人間が読みやすいのが特徴です。
* SELinux (Security-Enhanced Linux): すべてのファイル、プロセス、ネットワークポートに貼り付けられた「セキュリティラベル（コンテキスト）」をベースに動作します。セキュリティ管理者があらかじめ設定したルールに適合しない限り、プロセス間やハードウェアへのアクセスを徹底的に拒否します。非常に強固ですが、設定が極めて複雑です。

### 🛡️ UFW vs Firewalld（ファイアウォール）
* UFW (Uncomplicated Firewall): 複雑な `iptables` / `nftables` を人間向けに直感的なコマンドで操作できるようにしたラッパー（便利ツール）です。`ufw allow 80/tcp` のように、シンプルにファイアウォールの穴あけや遮断が可能です。
* Firewalld: 「ゾーン」という概念（公共スペース、社内、自宅など）に基づき、動的にアクセスを管理します。サービス実行中であっても、接続を切断することなくファイアウォールの設定をリアルタイムに変更できるため、企業のネットワークインフラに適合します。

### 💻 VirtualBox vs UTM（仮想化環境）
* VirtualBox: 主にx86（Intel/AMD）ハードウェア向けに開発された、歴史のあるオープンソース仮想化ハイパーバイザー。Windows、Mac、Linuxを問わず幅広い互換性を持ちます。
* UTM: Apple Silicon（M1/M2/M3）Mac向けに最適化された軽量仮想化アプリ。裏でQEMUエミュレータを呼び出すことで、ARMアーキテクチャ上でネイティブに近いパフォーマンス（仮想ハードディスク、CPU、グラフィックアクセラレーションなど）を実現します。

---

## 4. パーティショニングとLVM（論理ボリュームマネージャー）
ディスク全体の耐障害性と運用の柔軟性を両立させるため、システムは `/dev/sda5_crypt`（LUKS暗号化）上で LVM を構築しています。

### 📊 LVMの論理階層イメージ
```
[ 物理ディスク: /dev/sda5 ] ──> [ LUKS暗号化領域: /dev/sda5_crypt ]
│
[ 物理ボリューム (PV): sda5_crypt ]
│
[ ボリュームグループ (VG): amakino42-vg ]
│
┌────────────────┬───────────────┬─────┴──────────┬──────────────┐
[LV: root]       [LV: swap]      [LV: home]       [LV: var]      [LV: srv] ...
(10GB)          (2.3GB)          (5GB)            (3GB)          (3GB)
```

* なぜLVMなのか？: 従来の物理パーティション方式とは異なり、複数のハードディスクや暗号化されたディスク領域を仮想的な「1つの容量プール（ボリュームグループ）」としてまとめます。これにより、サーバー稼働中の状態であっても、データを壊すことなく論理ボリューム（LVs）の容量を柔軟に増減させることができます。
* ディレクトリ分離の価値: `/var` や `/tmp`、`/var/log` などを別々の論理ボリュームに分離することで、ログファイルの肥大化や悪意ある大量のデータ書き込みが起きても、そこが一杯になるだけで、OSの中枢（`/` rootパーティション）のクラッシュを防ぐことができます（セキュリティの防壁設計）。

---

## 5. セキュリティと要塞化設定

### 🛡️ Sudoの設定ポリシー
`/etc/sudoers` 内に `visudo` を使って設定を記述：
* 試行回数の制限: パスワードミスの許容回数は3回まで。
* カスタムエラーメッセージ: 失敗時にユーモアや威厳のあるカスタムメッセージを表示。
* ログ記録: コマンドの入力と実行画面出力を `/var/log/sudo/` に完全記録（監査証跡の保存）。
* TTY強制: 認証は必ず仮想コンソール（TTY）経由で実行されなければならない（Webシェル経由の不正実行防止）。
* パスの制限: 実行可能なコマンドの配置場所を厳しく指定：`/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`

### 🔑 厳格なパスワードポリシー
* 寿命: パスワードの有効期限は30日間（`/etc/login.defs`）。
* 変更制限: パスワードを一度変更したら、その後2日間は再変更不可。
* 警告日数: 期限切れの7日前から、ログイン時に警告メッセージを表示。
* 複雑さ基準: `/etc/pam.d/common-password` 内の `pam_pwquality.so` モジュールにより、以下をシステムが強制：
* 最低10文字以上。
* 大文字・小文字・数字をそれぞれ必ず1文字以上含む。
* 3連続の同じ文字（例：`aaa`）の入力拒否。
* ユーザー名と同じ文字列を含むことの拒否。
* rootパスワードも、この厳しい複雑さポリシーに完全に適合させます。

---

## 6. 監視スクリプト（`monitoring.sh`）
10分ごとに自動で動き、システムの健康状態をサーバー上のすべての端末（TTY）に `wall` コマンドを使って一斉放送します。

### 📊 スクリプトが収集する情報
* OS / カーネル情報: `uname -a` より抽出。
* 物理 & 論理CPU: `/proc/cpuinfo` のソケットIDやプロセッサ行を精査。
* メモリ・ディスク: `free` コマンドや `df` から、使用量と使用率（%）を正確に計算。
* CPU負荷率: `top` などの動作ステータスからアクティブな計算量を百分率化。

LVMステータス: `lsblk` に `lvm` という種類が定義されているかを自動検出。
* 接続セッション数: 開いているTCP接続（ESTABLISHED）および現在ログイン中のユーザー数をカウント。
* IP/MACアドレス: 有効なNIC（ネットワークカード）のアドレス群を `ip addr` より解析。
* Sudo実行回数: `/var/log/sudo/` に残されたコマンド履歴の総行数を計算。

---

## 7. ボーナス課題：LighttpdによるWordPress展開（Nginx/Apache完全禁止対応）
ボーナス課題のルールに基づき、NginxおよびApacheは一切使用していません。
そのため、要件を100%満たす高セキュアで軽量なWebサーバーである Lighttpd を採用しました。

### 🌐 LNMPスタック連携マップ
```
[ ホストPCブラウザ (http://localhost:8080) ]
                  │ (VirtualBoxポートフォワーディング: Mac 8080 -> VM 80)
                  ▼
         [ Lighttpd Webサーバー (Port 80) ]
                  │ (PHP-FPM専用ソケット経由: /run/php/php8.4-fpm.sock)
                  ▼
        [ PHP-FPM 8.4 プロセスマネージャー ]
                  │ (WordPressのPHPプログラムを実行し、DBへ問い合わせ)
                  ▼
         [ MariaDB データベース (Port 3306) ] (wpuser @ localhost)
```

---

## 8. 詳細な実行コマンド履歴（すべてのコマンド）

### 禁止されているNginxの完全撤去
```bash
# Nginxを停止し、設定ファイルを含めて完全に消し去る
systemctl stop nginx
apt purge -y nginx nginx-common nginx-core
apt autoremove -y
```

### LighttpdおよびPHP-FPMの導入
```bash
# WordPressの稼働に必要なPHP拡張モジュール一式をインストール
apt install -y php-fpm php-mysql php-curl php-gd php-intl php-mbstring php-soap php-xml php-zip

# Lighttpdのインストール
apt install -y lighttpd

# FastCGIモジュールの有効化
lighty-enable-mod fastcgi
# Debian 13 の最新環境に合わせたPHP-FPMモジュールの開通（起動エラー255回避）
lighty-enable-mod fastcgi-php-fpm

# 職人（サービス）の再起動と同期
systemctl restart php8.4-fpm
systemctl restart lighttpd
```

### MariaDB データベースのセットアップ
```bash
# セキュリティ初期設定ウィザード（rootパスワードの設定と不要アカウント・ゴミDBの削除）
mariadb-secure-installation

# MariaDBに管理者としてログイン
mariadb -u root -p

# SQL内での命令実行
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'Queen_20020618';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### WordPress本体の配置と権限設定
```bash
# ネットからのダウンロードツールを導入
apt install -y wget
cd /tmp
wget https://ja.wordpress.org/latest-ja.tar.gz
tar -xzf latest-ja.tar.gz

# 公開フォルダを一度空にして、WordPressの全ファイルを投入
rm -rf /var/www/html/*
cp -r /tmp/wordpress/* /var/www/html/

# 【超重要】フォルダの所有権をWeb職人ユーザー（www-data）へ譲渡
chown -R www-data:www-data /var/www/html/
```

### UFW（ファイアウォール）の設定
```bash
# 外部（ホストPC）からWebにアクセスできるように80番ポートを開く
ufw allow 80/tcp
ufw status
```

---

## 9. 防衛・評価用コマンド集（試験官からの要求対策）

本番の評価時に、試験官がその場で求める実演手順とコマンドの一覧です：

### 👤 1. 新規ユーザーの作成とグループ所属
```bash
# 1. ユーザー作成
useradd -m -g user42 evaluser
passwd evaluser # ➔ パスワードポリシーを満たすものを入力！

# 2. グループ「evaluating」の作成
groupadd evaluating

# 3. ユーザーをevaluating（サブグループ）に追加
usermod -aG evaluating evaluser

# 4. 所属グループを確認
id evaluser
```

### 🏷️ 2. ホスト名の変更
```bash
# ホスト名を「evaluator42」に変更
hostnamectl set-hostname evaluator42

# /etc/hosts 内の古いホスト名を新しいものへ書き換え
vim /etc/hosts

# 再起動して完全にシステムへ適用する
reboot
```

### 🛡️ 3. UFWによるポート8080番の開放と削除（目の前での実演用）
```bash
# 現在のファイアウォールの状態を表示
ufw status

# ポート8080番を許可
ufw allow 8080/tcp

# 許可されたか確認
ufw status

# ポート8080番のルールを削除
ufw delete allow 8080/tcp

# 削除されたか確認
ufw status
```

### 🕰️ 4. 定期監視スクリプトの実行頻度を「1分毎」へ変更する
```bash
# rootユーザーで cron予定表 を開く
crontab -e

# 最下行にある以下の部分を探す:
*/10 * * * * /usr/local/bin/monitoring.sh
# 以下のように「/10」を削除して「*」のみにする:
* * * * * /usr/local/bin/monitoring.sh
```

### 🔕 5. 起動時のスクリプト自動実行を「スクリプトファイルを1文字も触らずに」停止する
評価基準書に記載されている意地悪な質問です。「スクリプト本体のファイルや権限は一切変更せず、起動時のカルテ配信のみをオフにしろ」と要求されます。
この実行トリガーを握っているのは監視スクリプト自身ではなく、時間管理サービスである「Cron」です。Cronサービスをシステムレベルで無効化（disable）すれば、スクリプトを一切いじることなく美しく実行を止めることができます。
```bash
# Cron（時計サービス）を一時停止
systemctl stop cron

# サーバー起動時に、Cron自体が自動起動しないようにする（無効化）
systemctl disable cron

# 【確認】サーバーを再起動して、カルテが流れなくなったことを試験官に証明する
reboot

# --- 評価終了後、必ず元の稼働状態（自動起動オン）に戻す ---
systemctl enable cron
systemctl start cron
```

---

## 10. AIの利用について
* 本プロジェクトの構築にあたり、ネットワークポートのフォーワーディング設計、PAMモジュールによるセキュリティポリシーの完全な制定、およびボーナス課題の「Nginx禁止」に伴うLighttpd＋PHP-FPMの最新版でのモジュール競合エラー（Status 255）のトラブルシューティングにおいて、AIをバーチャルシステムインフラ担当アドバイザーとして利用しました。
