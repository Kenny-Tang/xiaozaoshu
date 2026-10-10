# Linux UOS LVM + XFS 在线扩容运维手册

> 适用范围：Linux UOS、LVM2、XFS 文件系统，在线扩容根目录或其他逻辑卷。

## 1. 目标

新增磁盘后，将其加入现有 Volume Group (VG)，在线扩容 Logical Volume (LV)
和 XFS 文件系统，无需停机或重启。

## 2. 当前环境

  项目       值
  ---------- ---------------------
  VG         `uos`
  Root LV    `/dev/uos/root`
  文件系统   XFS
  新磁盘     `/dev/sdb`（10.9T）

## 3. 扩容流程

``` text
新增磁盘
    │
    ▼
创建 GPT 分区（推荐）
    │
    ▼
pvcreate
    │
    ▼
vgextend
    │
    ▼
lvextend -r
    │
    ▼
XFS 自动扩容完成
```

## 4. 操作步骤

### 4.1 检查环境

``` bash
lsblk -f
pvs
vgs
lvs
df -Th
```

### 4.2 创建 GPT 分区（推荐）

``` bash
parted -s /dev/sdb mklabel gpt
parted -s /dev/sdb mkpart primary 0% 100%
```

验证：

``` bash
lsblk
```

### 4.3 创建 Physical Volume

``` bash
pvcreate /dev/sdb1
```

### 4.4 扩展 Volume Group

``` bash
vgextend uos /dev/sdb1
```

确认：

``` bash
vgs
```

### 4.5 扩展 Logical Volume

全部空闲空间：

``` bash
lvextend -r -l +100%FREE /dev/uos/root
```

保留约 10% 空闲：

``` bash
lvextend -r -l +90%FREE /dev/uos/root
```

说明：

-   `-r`：自动执行文件系统扩容。
-   XFS 无需手工执行 `xfs_growfs`。

### 4.6 验证

``` bash
df -Th /
lvs
vgs
```

## 5. 后续新增磁盘

``` bash
parted -s /dev/sdc mklabel gpt
parted -s /dev/sdc mkpart primary 0% 100%

pvcreate /dev/sdc1
vgextend uos /dev/sdc1
lvextend -r -l +100%FREE /dev/uos/root
```

## 6. 回滚说明

-   `lvextend` 和 `xfs_growfs` 完成后**不能缩小 XFS 文件系统**。
-   如需回退，应依赖备份或存储快照。

## 7. 常见问题

### Q1：可以直接使用整盘吗？

可以：

``` bash
pvcreate /dev/sdb
vgextend uos /dev/sdb
```

但生产环境建议 GPT 分区。

### Q2：需要重启吗？

不需要，整个过程支持在线扩容。

### Q3：为什么建议保留部分 VG 空间？

便于后续： - 新建 LV - 调整 `/var`、`/tmp` - 应急扩容

## 8. 最佳实践

1.  新磁盘统一采用 GPT 分区。
2.  每次扩容前执行 `lsblk`、`pvs`、`vgs`、`lvs` 检查。
3.  扩容前完成备份或快照。
4.  优先使用 `lvextend -r`，减少人工操作。
5.  保留 5%～20% VG 空闲空间作为运维缓冲。
