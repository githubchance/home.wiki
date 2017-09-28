powershell-memo
▼ iis
-------------------------
iisreset /stop
iisreset /start

▼ cat
-------------------------
Get-ContentWPSDB\MSSQL\Backup\ASPState"
Get-ChildItem *.bak | Sort-Object -Descending CreationTime
Get-ChildItem *.trn | Sort-Object -Descending CreationTime

cd "D:\Microsoft SQL Server\MSSQL11.WPSDB\MSSQL\Backup\wpsdb"
Get-ChildItem *.bak | Sort-Object

▼ 容量チェック
-------------------------
cd "D:\Microsoft SQL Server\MSSQL11. -Descending CreationTime
Get-ChildItem *.trn | Sort-Object -Descending CreationTime

cd "\\10.2.118.152\wpspb\dbbackup\ASPState"
Get-ChildItem *.bak | Sort-Object -Descending CreationTime
Get-ChildItem *.trn | Sort-Object -Descending CreationTime

cd "\\10.2.118.152\wpspb\dbbackup\wpsdb"
Get-ChildItem *.bak | Sort-Object -Descending CreationTime
Get-ChildItem *.trn | Sort-Object -Descending CreationTime

Get-Service | Select-String  | Select-String
	
▼ ls 
-------------------------
Get-ChildItem "\\10.2.118.152\wpspb\dbbackup\ASPState"| Sort-Object -Descending CreationTime
Get-ChildItem "D:\Microsoft SQL Server\MSSQL11.WPSDB\MSSQL\Backup\ASPState"-include *.bak | Sort-Object -Descending CreationTime
Get-ChildItem "D:\Microsoft SQL Server\MSSQL11.WPSDB\MSSQL\Backup\ASPState" | Sort-Object -Descending CreationTime

Get-ChildItem "D:\Microsoft SQL Server\MSSQL11.WPSDB\MSSQL\Backup\ASPState\*.* -include *.bak " | Sort-Object -Descending CreationTime
Get-ChildItem "D:\Microsoft SQL Server\MSSQL11.WPSDB\MSSQL\Backup\ASPState\*.*-include *.bak " | Sort-Object -Descending CreationTime

Get-ChildItem "D:\Microsoft SQL Server\MSSQL11.WPSDB\MSSQL\Backup\wpsdb" | Select-String -Pattern "bak"

Get-Content C:\Windows\System32\drivers\etc\hosts
Get-ChildItem "\\file01\wpspb\"

dir \\10.2.118.152\wpspb\dbbackup\wpsdb

| Select-String -Pattern ".*trn"
| Select-String -Pattern ".*bak"

10.2.107.79
root
fujifilm001
Connect-VIServer -Server [vCenterIP or FQDN] -User [ユーザー名] -Password [パスワード]
Connect-VIServer -Server 10.2.107.79 -User root -Password fujifilm001

Connect-VIServer -Server 10.2.107.96 -User Administrator@vSphere.local -Password L.berger252
Get-VM | Select Name, @{N="IP";E={@($_.Guest.IPAddress)}} >> C:\work\ServiceList10.2.107.79.txt

Get-VM | Select Name, @{N="IP";E={@($_.Guest.IPAddress)}} >> C:\work\ServiceList10.2.107.96.txt

end-------powershell-memo

▼ tail -f
-------------------------
Get-Content C:\inetpub\logs\LogFiles\W3SVC1\u_ex160921.log -Tail 10

Get-Content C:\inetpub\logs\LogFiles\W3SVC1\u_ex160921.log -Tail 10 | Select-String "ashx" | Measure-Object | Format-List Count

Get-Content C:\inetpub\logs\LogFiles\W3SVC1\u_ex160921.log | Select-String "curl" | Measure-Object | Format-List Count

Get-Content C:\inetpub\logs\LogFiles\W3SVC1\u_ex160921.log | Select-String -NotMatch "lbhc.html" | Measure-Object | Format-List Count

▼ アクセス確認
-------------------------
Get-Content C:\inetpub\logs\LogFiles\W3SVC1\u_ex161207.log -Tail 10 | Select-String "ashx"

==================================================
■ システムアーキテクチャ
==================================================
▼ USBの特徴
-------------------------
・USBコントローラは最大127台のUSBデバイスを制御できる
・システムが起動している状態でもUSBデバイスが差し替えできる(ホットプラグ)
・接続しているホストから電源を供給できる
・キーボード、マウス、プリンタなど多くのデバイスがUSBに対応している

▼ modprobe
-------------------------
依存関係を考慮してカーネルモジュールをロードまたはアンロードするコマンド

▼ I/Oポートアドレスの情報が格納されているファイル
-------------------------
/proc/ioports

▼ デバイスの接続を検知(カーネルから通知される)した際、デバイスファイルを動的に作成します。
-------------------------
udev(Userspace DEVice management)

▼ IRQに関する情報が格納されているファイル
-------------------------
/proc/interrupts

▼ 接続されたUSBデバイスの情報を表示
-------------------------
cat /proc/bus/usb/devices
lsusb

▼ 各サービスの稼働状況や起動設定を管理する
-------------------------
systemctl サブコマンド [ Unit名 ]
	システムを再起動する					reboot
	サービスの設定ファイルを再読み込みする		reload
	サービスを再起動する					restart

	サービスを再起動する					start
	サービスの状態を表示する				status
	サービスを停止する					stop

	is-active						サービスが稼働しているかを表示する


▼ systemd
-------------------------
	initの代わりの常駐 				systemd
	log 						systemd-journald
	ログイン、起動停止、電源ボタン操作	systemd-logind
	udevdの代わりに動的変更検出		systemd-udevd		

▼ systemd システム起動時に最初に実行されるUnit
-------------------------
/etc/systemd/system/default.target

	0	poweroff.target
	1	rescue.target
	234	mult.user.target
	5	graphical.target
	6	reboot.target

▼ 一時的にルーティング追加
-------------------------
route add -net [宛先ネットワーク] netmask [サブネット] gw [ゲートウェイIP] [NIC名]

▼ apt-getやapt-cacheコマンドよりも高度なコマンドで、対話的なパッケージ管理が行えるコマンド
-------------------------
aptitude

▼ 「ssh」パッケージが依存しているパッケージの名前を一覧表示
-------------------------
apt-cache depends ssh

==================================================
■ Linuxのインストールとパッケージ管理
==================================================
▼ Debian形式のパッケージ
-------------------------
dpkg [オプション] アクション
	同バージョン	-E 
	新バージョン	-G　
	再帰的に 		-R
	インストールが中断しているパッケージの表示 -C(--audit)	

	指定したファイルがどのパッケージからインストールされたか確認	-s(search)
	
▼  依存関係を調整しながら、パッケージのインストール
-------------------------
apt-get [オプション] サブコマンド
	パッケージ名　						install 
	パッケージのアップグレード				upgrade 
	パッケージのデータベースを最新版			update	
	ディストリビューションを最新版にアップデート	dist-upgrade 

▼ パッケージの取得元(リポジトリ)
-------------------------
/etc/apt/sources.list

▼ dpkgツールにおいてインストール済みのパッケージを再設定するコマンド
-------------------------
dpkg-reconfigure

▼ Debian形式のパッケージ情報の検索・参照
-------------------------
apt-cache サブコマンド
	キーワードを含むパッケージ名を検索				search	キーワード
	指定したパッケージ情報の表示 					show	パッケージ名
	指定したパッケージの非依存関係を含めた情報の表示	showpkg	パッケージ名　	
	指定したパッケージが依存しているパッケジの一覧表示	depends	パッケージ名

▼ viショートカット
-------------------------
「tab」　　　　 コマンドやファイルの自動補完（足りない文字を補完する）
「Ctrl」+「c」　実行中のコマンドを停止
「Ctrl」+「z」　実行中のコマンドを一時停止
「Ctrl」+「p」　コマンドのひとつ前の履歴を呼び出す。
「Ctrl」+「n」　コマンドのひとつ後の履歴を呼び出す。
「Ctrl」+「a」 一文字目（行頭）に移動(homeキー)
「Ctrl」+「e」 行末に移動(endキー)
Ctrl + k	カーソル位置から行末まで削除
Ctrl + u	カーソル位置から行末まで削除
「Ctrl」+「d」　ログアウトする

Ctrl + f	→ カーソルを右に移動
Ctrl + b	← カーソルを左に移動
Ctrl + p	↑ コマンド履歴をさかのぼる
Ctrl + n	↓ コマンド履歴を進める

Ctrl + [	ESCキーと同じ
Ctrl + h	BackSpaceキーと同じ
ESC f	カーソルを右に1単語移動
ESC b	カーソルを左に1単語移動
ESC d	カーソルの右の1単語削除
ESC Ctrl + h	カーソルの左の1単語削除

▼ 指定した行数でファイルを分割するコマンド
-------------------------
split [-行数] [入力ファイル名 [出力ファイル名]]

▼ 改行コードと代表的なOSの組み合わせ
-------------------------
・CRLF（\r\n）：Windows
・LF（\n）：Unix OS（Linux, Mac OS Xなど）
・CR（\r）：古いMacOS（バージョン9まで）

▼ カレントディレクトリ以下にある全てのファイルを1つにまとめて、ユーザのホームディレクトリに「backup.cpio」というアーカイブを作成
-------------------------
find . | cpio -o > ~/backup.cpio

▼ ファイルからデバイスにコピーを行う
-------------------------
dd [オプション]
	if=入力ファイル
	of=出力ファイル
	bs=バイト数
	count=回数

▼ Linuxにおいて、ファイルを圧縮できるコマンド
-------------------------
gzip形式のファイルを展開するコマンド
拡張子.gz
bzip2
拡張子.bz2

▼ gzip形式のファイルを展開するコマンド
-------------------------
gunzip

▼ cpio形式で複数のファイルをまとめて1つのファイル（アーカイブ）にする、もしくはアーカイブを展開するコマンド
-------------------------
・cpio

▼ シグナル
-------------------------
HUP(SIGHUP)		1　　ハングアップ
INT(SIGINT)		2	　割り込みによる終了
KILL(SIGKILL)	9	　強制終了
TERM(SIGTERM)	15　クリーンアップして終了（デフォルト）
CONT(SIGCONT)	18　一時停止のプロセスを再開
STOP(SIGSTOP)	19　一時停止
TSTP(SIGTSTP)	20　一時停止　端末から入力された　（Ctrl+ｚキー押下と同様）

kill -9 PID

▼ 「ping localhost > ping.txt」コマンドをログアウト後もバックグラウンドで実行
-------------------------
nohup ping localhost > ping.txt &

▼ accessを見るコマンド
-------------------------
netstat -an |grep 10.2.224.32

▼ ファイル最新を一番したに表示
-------------------------
ls -ltr

▼ ext2/ext3/ext4ファイルシステムを作成
-------------------------
mke2fs [オプション] デバイス名
-j ext3作成
-t　ファイル・システムの種類
-c　不良ブロックの検査

▼ ext2/ext3/ext4 reiserfs、xfs 作成
-------------------------
mkfs [オプション] デバイス名
-t ファイル・システムの種類
-c　不良ブロックの検査

▼ 次世代のLinux標準ファイルシステム

-------------------------
Btrfs（バターエフエス）

▼ 複数あるファイルの中から特定の文字列を検索するコマンド
-------------------------
find /探したいディレクトリ -name 検索キーワード
find ./ -type f -print | xargs grep check_log_el7
find . -type d -name lib -prune -o -type f -name '*service' -print
find . -type d -name config -prune -o -type f | xargs grep check_log_el7

▼ ログの期間を指定して取得
-------------------------
awk -F - '"Feb 25 09:00:00" < $1 && $1 <= "Feb 25 12:00:00"' /var/log/messages-20160228
awk -F - '"Dec  8 22:30:30" < $1 && $1 <= "Dec  8 23:30:30"' /cus/logs/backup/postfix/postfix_log
grep -v sent /cus/logs/backup/postfix/postfix_log.1 | awk -F - '"Dec  8 22:30:30" < $1 && $1 <= "Dec  8 23:30:30"' | less

▼ 処理以上
-------------------------
grep 'real' /cus/logs/backup/mount_check/mount_check.log | awk '$6 >= 5 {print $4,$6,$8}' | tail


▼ 負荷計測
-------------------------
vmstat 1

▼ cpuの数確認
-------------------------
top 1

▼ 優先度を落として実行する
-------------------------
nice -n 19 ./collect-basic15.sh
nice -n 19 ionice -c 3 -n 7 ./collect-basic15.sh

▼ ssh切断後もコマンドを実行
-------------------------
nohup コマンド &

▼ history
-------------------------
history 10
!467
!!

▼ シェル
-------------------------
nohup ./size.sh $

#!/bin/sh
i=0
count=0
while read line; do
        ARRAY[$count]=$line
        count=`expr $count+1`
done < /root/work/readfile.txt

while (( $i < $count ))
do
    du -d0 "${ARRAY[$i]}" >> /root/work/sizeWritefile.txt
    i=`expr $i + 1`
done

▼ プロセス確認
-------------------------
ps -elf
ps auxw

▼ windows サーバ間確認
-------------------------
portqry -n server -p both -e 80

▼ ブートローダであるGRUB2の設定ファイルを編集した。変更内容を反映させるコマンド
-------------------------
grub-mkconfig

▼ ブートローダであるGRUB Legacy（GRUB1）の設定ファイル
-------------------------
/boot/grub/menu.lst
/boot/grub/grub.conf

▼ 共有ライブラリの検索パスを設定する環境変数
-------------------------
LD_LIBRARY_PATH

▼ バックアップからHDDのMBRを復元したいが既存のパーティションテーブルは残しておきたい
-------------------------
# dd if=mbr_backup.img of=/dev/sda bs=446 count=1

▼ シェルのオプション機能の有効・無効
-------------------------
set [-o][+o]オプション
allexport 新規作成変更した変数を自動的に環境変数とする
emacs
ignoreeof　Ctrl＋Dでログアウトしない設定にする
noclobber　リダイレクト演算子で既存ファイルの上書きを無効にする
noglob パス名展開を無効に設定にする
noexec　シェルスクリプトを実行せずに構文エラーを検査する
vi

▼ scp
-------------------------
scp ローカルファイルのPATH ユーザ名@ホスト名:/リモート先のPATH
scp ユーザ名@ホスト名:/リモート先のPATH ユーザ名@ホスト名:/リモート先のPATH


▼ apacheログを集計する
-------------------------
grep '/download' /var/log/apache2/access.log | awk '{print $7;}' | sort | uniq -c 

▼ カレントディレクトリ以下を結合
-------------------------
cat `find ./` > /cus/home/nssadm01/all_access_log

▼ ext2/ext3/ext4ファイルシステムの状態の調査・変更 ファイルシステムの対話的なデバッガ
-------------------------
debugfs

▼ ps
-------------------------
ps
a 他のユーザーのプロセス
f　プロセスの親子関係
u　実行ユーザ名
x　デーモン
-e　全て
-p | p PID　指定したプロセス情報の表示
-l | l　親プロセス　nice

▼ タブをスペースに変換
-------------------------
expand
-i 行頭のタブのみ
-t スペース数

▼ 8進数や16進数で表示する
-------------------------
od [オプション] [ファイル名]
-t 出力フォーマットを指定
-o　8進数
-x　16進数
-c　ASC2文字またはバックスラッシュ

c　ASC2文字またはバックスラッシュ
o　8進数
x　16進数

▼ ブートローダであるGRUB LegacyまたはGRUB2をインストール
-------------------------
grub-install

▼ 論理ボリュームを作成するまでの手順
-------------------------
・物理ボリューム(PV)の作成
pvcreateコマンドを使用して作成します。

・ボリュームグループ(VG)の作成
vgcreateコマンドを使用して作成します。

・論理ボリューム(LV)の作成
lvcreateコマンドを使用して作成します。

▼ 変数表示
-------------------------
set　シェル変数
env　環境変数表示
printenv　一部、またはすべての環境変数表示

▼ FW
-------------------------
Untrust
WAN側のポート

trust
LAN側のポート

From DMZ To Internet
DMZからインターネットへ

From DMZ To PNS
DMZからPNSへ

From PNS To DMZ
PNSからDMZへ

▼ crontab 設定
-------------------------
crontab -l -u root
crontab -e -u root

### */1 * * * * echo "TEST settings conflict with policy" >> /var/log/messages

▼ du
-------------------------
sudo du -h /cus/ | sort -nr | head -100

▼ 確認くん
-------------------------
wget -q -O - ipcheck.ieserver.net
http://ipcheck.ieserver.net

▼ cpuコア数確認
-------------------------o
cat /proc/cpuinfo | grep -c "processor"

▼ sar
-------------------------
env LANG=C sar -A -f /var/log/sa/sa11 >> /cus/home/nssadm01/20161111sareoder.txt

▼ ping 日付
-------------------------
ping -5 file01 | while read pi; do echo "$(date '+[%Y/%m/%d %H:%M:%S]') $pi"; done　>> /cus/home/nssadm01/ping.txt

▼ ps 日付
-------------------------
ps -ef | while read pi; do echo "$(date '+[%Y/%m/%d %H:%M:%S]') $pi"; done　>> /cus/home/nssadm01/ps.txt

▼ ps sort
-------------------------
ps aux | sort -rk 3,4 | head -n 20

▼ #と空行除外
-------------------------
grep -v '^\s*#' /etc/postfix/main.cf | grep -v '^\s*$'

nohup nice -n 19 du -h /cus/home/ | sort -nr | head -10 >> /cus/home/nssadm01/du.txt &
ls -lh /cus/home/ | sort -k 5 -nr | head -10
ls -lh /cus/home/nssadm01/ | sort -k 5 -nr | head -30

▼ ディレクトリ一覧
-------------------------
ls -l | grep ^d|grep -v "\./"|awk '{print $9}'

▼ ファイル数数える
-------------------------
find . -type f | wc -l
find . -type d | wc -l
nice -n -5

▼ timestamp
-------------------------
### Start Timestamp
echo `date +"%F %a %T"` "[ NOTICE ] du_search start." > $LOG_FILE

### Finish Timestamp
echo `date +"%F %a %T"` "[ NOTICE ] du_search finished." >> $LOG_FILE

dir /b *.eml > list.txt

dir /b *.eml > 20170212-20170218-maillist.txt
dir /b *.eml > 20170312-20170318-maillist.txt

http://hikikomori-channel.com/category/%e5%8f%8e%e7%9b%8a/page/2/

C:\LocalRepository\Public\20.インフラ設計\29.移行設計

■改行削除
^\n

snmpstatus -v 2c -c OpjAndWatch pcs17

Get-Process -Name SNMP

#!/bin/bash
# ****************************************************************************
# 
# ****************************************************************************
# nagiosでマウントポイントの監視を別途しているため本shell内では存在チェックをしていない
SOURCEDIR=/cus/mnt/StorageArea/atn_db_backup

# バックアップ作成先ディレクトリのパス
DESTDIR=ffsadm@hostname:/mnt/storage01/atn_db/

# ログファイル logrotet.dでローテートする
TMPLOG=/cus/logs/backup/send_check/atnmssqlrsync.log

# 沖縄DCのbup1にssh通信するための鍵ファイル
IDRSA='/cus/home/.ssh/rsyncbup/id_rsa_rsyncbup'

# ログファイルの存在チェック。存在しなければ作成
if [ ! -e $TMPLOG ]; then
    echo "$TMPLOG NOT found." >> $TMPLOG
    touch $TMPLOG # touchコマンドを利用してログ用の空ファイルを作成
    echo "$TMPLOG was created.\n" >>$TMPLOG
fi

# 最新ファイル取得
LATESTBAKFILE="`ls -ltR $SOURCEDIR/*/*.bak | head -n 1 | gawk '{print $9}'`"

# 最新ファイルのタイムスタンプ取得
TIMESTAMP=`stat -c %y $LATESTBAKFILE |date -f - +%y%m%d`

#本日の日付を取得
TODAYDRSV=`date +%y%m%d`

# 最新bakファイルがあるかチェック。無ければエラー処理
if [ $TIMESTAMP -ne $TODAYDRSV ]; then
    echo "ERROR There is no NewBAKFile." >> $TMPLOG
    exit 1
fi

# 鍵ファイルの存在チェック。無ければエラー処理
if [ ! -e $IDRSA ]; then
    echo "ERROR $IDRSA NOT found." >> $TMPLOG
    exit 1
fi

date "+%Y/%m/%d %T INFO:rsync backup start" >> $TMPLOG

md5sum "$SOURCEDIR"/*/*.bak | awk '{ print $1 }' > "$SOURCEDIR/md5.out"

# -a コピー元のファイルと同一条件でコピーする
# -u 転送先に既にファイルが存在し、転送先のタイムスタンプの方が新しい場合は転送しない
# -z データ転送時に圧縮
# --block-size=1252 デフォルトは700。処理を早くするために1252を指定
rsync -auvz --block-size=1252 -e "ssh -i $IDRSA" $SOURCEDIR $DESTDIR >> $TMPLOG 2>&1

code=$?

# $codeが0でない場合の処理（正常終了でない場合）
if [ $code -eq 0 ]; then
    date "+%Y/%m/%d %T INFO:rsync OK" >> $TMPLOG
else
    date "+%Y/%m/%d %T ERROR:rsync NG ERROR is /cus/script/atnmssqlrsync.sh" >> $TMPLOG
    exit 1
fi

date "+%Y/%m/%d %T INFO:rsync backup end" >> $TMPLOG