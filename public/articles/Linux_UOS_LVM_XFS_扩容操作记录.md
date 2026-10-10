# Linux UOS（LVM + XFS）在线扩容根目录操作记录

## 环境

-   操作系统：Linux UOS
-   LVM：已使用
-   文件系统：XFS
-   新磁盘：`/dev/sdb`（10.9T，裸盘）
-   目标：将 `/dev/sdb` 加入现有 VG，扩容根目录 `/`

## 当前状态

### lsblk

``` text
NAME         MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda            8:0    0 278.9G  0 disk
├─sda1         8:1    0   600M  0 part /boot/efi
├─sda2         8:2    0     1G  0 part /boot
└─sda3         8:3    0 277.3G  0 part
  ├─uos-root 253:0    0 229.4G  0 lvm  /
  ├─uos-swap 253:1    0  27.9G  0 lvm  [SWAP]
  ├─uos-tmp  253:2    0    10G  0 lvm  /tmp
  └─uos-var  253:3    0    10G  0 lvm  /var
sdb            8:16   0  10.9T  0 disk
```

### LVM

``` bash
pvs
vgs
lvs
```

结果：

-   VG：`uos`
-   Root LV：`/dev/uos/root`
-   根文件系统：XFS
-   VG 剩余空间：0

## 推荐扩容流程

### 1. 创建 GPT 分区（推荐）

``` bash
parted -s /dev/sdb mklabel gpt
parted -s /dev/sdb mkpart primary 0% 100%
```

确认：

``` bash
lsblk
```

应出现：

``` text
sdb
└── sdb1
```

### 2. 创建 PV

``` bash
pvcreate /dev/sdb1
```

### 3. 加入 VG

``` bash
vgextend uos /dev/sdb1
```

检查：

``` bash
vgs
```

应看到新增约 10.9T 可用空间。

### 4. 扩容 Root LV

全部空闲空间：

``` bash
lvextend -r -l +100%FREE /dev/uos/root
```

保留约 10% 空闲空间：

``` bash
lvextend -r -l +90%FREE /dev/uos/root
```

说明：

-   `-r`：自动扩展 XFS 文件系统。
-   `+90%FREE`：使用当前 VG 空闲空间的 90%。

### 5. 验证

``` bash
df -Th /
lvs
vgs
```

## 后续扩容

新增磁盘（例如 `/dev/sdc`）：

``` bash
parted -s /dev/sdc mklabel gpt
parted -s /dev/sdc mkpart primary 0% 100%

pvcreate /dev/sdc1
vgextend uos /dev/sdc1

lvextend -r -l +100%FREE /dev/uos/root
```

无需重启，可在线扩容。

## 建议

-   生产环境推荐 GPT 分区后再加入 LVM。
-   XFS 扩容使用 `lvextend -r` 或 `xfs_growfs`，不使用 `resize2fs`。
-   建议保留部分 VG 空闲空间，方便后续新增 LV 或调整容量。
