遠隔管理用PC(Raspberry Pi）のセットアップ手順

# 1.Raspbianのインストール

## 1.1 Raspbianのダウンロード

- **公式サイト**	https://www.raspberrypi.org/
- **バージョン**	RASPBIAN JESSIE Version March 2016 Release date 2016-03-18 Kernel version 4.1
- **ファイル名**	2016-03-18-raspbian-jessie.zip
- **展開後のファイル名**	2016-03-18-raspbian-jessie.img

## 1.2 Win32 Disk Imagerのダウンロード

- **公式サイト**	https://sourceforge.net/projects/win32diskimager/
- **バージョン**	Last Update: 2015-09-22
- **ファイル名**	Win32DiskImager-0.9.5-install.exe

## 1.3 Win32 Disk Imagerのインストール

画面の指示に従ってインストール

## 1.4 起動ディスクの作成

1. SDメモリカードをPCに接続
2. Win32 Disk Imagerを起動
3. Raspbianのimgファイルを指定
4. SDメモリカードのドライブを指定
5. Writeボタンを選択

## 1.5 Raspbianの起動

1. SDメモリカードをRaspberry Piに接続
2. 電源投入

# 2. Raspbianの基本設定

## 2.1 SDカードの容量をフルに使う
インストールするイメージによってパーティションサイズが固定されている

```text
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       3.6G  3.3G  115M  97% /
devtmpfs        214M     0  214M   0% /dev
tmpfs           218M     0  218M   0% /dev/shm
tmpfs           218M  4.5M  213M   3% /run
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           218M     0  218M   0% /sys/fs/cgroup
/dev/mmcblk0p1   60M   20M   41M  34% /boot
tmpfs            44M     0   44M   0% /run/user/1000

$ sudo raspi-config
[1 Expand Filesystems]を選択
再起動

$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       7.2G  3.3G  3.6G  48% /
devtmpfs        214M     0  214M   0% /dev
tmpfs           218M     0  218M   0% /dev/shm
tmpfs           218M  4.5M  213M   3% /run
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           218M     0  218M   0% /sys/fs/cgroup
/dev/mmcblk0p1   60M   20M   41M  34% /boot
tmpfs            44M     0   44M   0% /run/user/1000
```

## 2.2 ネットワーク設定
IPアドレス等は、各自の環境に合わせて設定する。

```text
$ sudo cp /etc/network/interfaces /etc/network/interfaces.bak
$ sudo vi /etc/network/interfaces
$ diff /etc/network/interfaces /etc/network/interfaces.bak
12,17c12
< auto eth0
< iface eth0 inet static
<     address 192.168.1.1
<     netmask 255.255.255.0
<     gateway 192.168.1.254
<     dns-nameservers 192.168.1.253
---
> iface eth0 inet manual
$ sudo ifdown eth0
$ sudo ifup eth0
```

## 2.3 最新の状態にアップデートする

```text
パッケージの情報をダウンロード
$ sudo apt-get update
最新のバージョンに更新
$ sudo apt-get upgrade
```

![シリアル接続](img/serial.jpg)

![シリアル接続](img/serial.png)

