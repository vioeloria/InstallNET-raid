# InstallNET.sh 指定磁盘软 RAID 补丁

基于上游 `leitbogioro/Tools` 的 `Linux_reinstall/InstallNET.sh`（master），增加“只把指定磁盘纳入 RAID”的能力。

> 仓库：<https://github.com/vioeloria/InstallNET-raid>（公开；脚本基于 GPL 上游，无任何密钥/私有配置）

## 从 GitHub 运行

目标机先确认盘名（不要选错盘）：

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL
```

下载脚本并执行（脚本内部会 `bash $0 error` 重新调用自身打印用法，所以请保存成文件运行，不要用 `bash <(curl ...)`）：

```bash
curl -fsSL https://raw.githubusercontent.com/vioeloria/InstallNET-raid/main/InstallNET.sh -o /root/InstallNET.sh
# 没有 curl 时：wget -qO /root/InstallNET.sh https://raw.githubusercontent.com/vioeloria/InstallNET-raid/main/InstallNET.sh
bash -n /root/InstallNET.sh

# 你的 4 盘机器：只把 sda/sdb 两块 SSD 做系统 RAID0
bash /root/InstallNET.sh -debian 13 -raid 0 -raid-disks "sda,sdb" -pwd '你的root密码'
```

其余网络/端口参数按你原来的 InstallNET 命令保留。

## 改了什么

上游的 `-raid 0` 会把 `getDisk()` 枚举到的**所有磁盘**都放进 RAID recipe，`-setdisk` 只用于单盘安装的 `IncDisk`，不能给 RAID 选子集。

这个补丁新增：

| 选项 | 作用 |
| --- | --- |
| `-raid-disks "sda,sdb"` | 指定 RAID 成员盘 |
| `-raid-disk` / `-setraid` | 同上，别名 |
| `-setdisk "sda,sdb"` + `-raid` | 兼容写法，也会按 RAID 盘集处理 |

选择逻辑在 `getDisk()` 枚举完磁盘后执行：

- 支持 `sda`、`/dev/sda`、`/dev/nvme0n1`、`/dev/disk/by-id/...`、磁盘 `SERIAL`
- 只保留选中的盘，重写 `AllDisks` / `disksNum`
- 如果 `IncDisk` 不在选中集合里，自动改成第一块选中的盘
- 去重、自动重算 `diskCapacity`
- 未选中的盘不会进入 `partman-auto/disk`，也不会被分区/格式化
- 后续 Debian preseed、GRUB `bootdev`、RedHat kickstart 都使用过滤后的 `AllDisks`

RAID 级别和分区布局保持上游行为：

- `/boot`：RAID1（上游固定，便于降级启动）
- `/`：按 `-raid` 指定的级别（这里是 RAID0）
- UEFI 会按上游 recipe 生成 EFI + /boot RAID1 + / RAID0

## 你的 4 盘机器

当前布局大致是：

```
sda 447.1G   SSD
sdb 447.1G   SSD
sdc 7.3T     HDD
sdd 7.3T     HDD
```

只把两块 SSD 做系统 RAID0，HDD 不参与：

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL

bash InstallNET.sh -debian 13 -raid 0 -raid-disks "sda,sdb" -pwd '你的root密码'
```

其余网络/端口参数按你原来的命令保留。等价的兼容写法：

```bash
bash InstallNET.sh -debian 13 -raid 0 -setdisk "sda,sdb" -pwd '你的root密码'
```

如果设备名不是 sda/sdb，可以用 by-id 或序列号：

```bash
lsblk -dn -o NAME,SERIAL
bash InstallNET.sh -debian 13 -raid 0 \
  -raid-disks "/dev/disk/by-id/ata-...,/dev/disk/by-id/ata-..." \
  -pwd '你的root密码'
```

## 注意

- 这是 Debian installer 的**软 RAID（mdadm）**，会清空选中的磁盘；执行前确认盘名，不要把 HDD 选进去。
- 未选中的 `sdc/sdd` 不会被脚本分区/格式化，但上面可能还留着旧阵列的 md superblock。装完新系统后如果要拿它们做数据盘，先确认它们没有被新系统使用，再清理旧元数据并建新阵列，例如（**会丢数据，确认后再执行**）：

  ```bash
  lsblk -f /dev/sdc /dev/sdd
  mdadm --detail --scan
  # 确认 sdc/sdd 上没有新系统的 md0/md1 后再清
  mdadm --zero-superblock /dev/sdc2 /dev/sdc3 /dev/sdd2 /dev/sdd3
  wipefs -a /dev/sdc /dev/sdd

  mdadm --create /dev/md2 --level=0 --raid-devices=2 /dev/sdc /dev/sdd
  mkfs.xfs /dev/md2
  mkdir -p /data && mount /dev/md2 /data
  ```

  实际分区号以 `lsblk` 为准；如果旧阵列还在，先 `mdadm --stop` 对应 md 设备。

- 如果目标机是 UEFI，脚本会自动按 `EfiSupport` 生成 EFI 分区；不要手动改 recipe，否则可能出现 grub 安装失败。
- 该补丁只支持 Debian/Kali preseed 的 RAID recipe；RedHat 系走 kickstart，补丁同样会把 `AllDisks` 过滤，但未在真机验证。
- `/boot` 仍是 RAID1，不是 RAID0；这是上游为了避免降级启动失败的设计。

## 文件

| 文件 | 说明 |
| --- | --- |
| `InstallNET.sh` | 已打好补丁的完整脚本 |
| `InstallNET-raid.patch` | 相对上游 master 的 unified diff |

把补丁合到自己已有的 InstallNET.sh：

```bash
cp InstallNET.sh InstallNET.sh.bak
patch -p1 < InstallNET-raid.patch
bash -n InstallNET.sh
```

如果 `patch` 因版本差异失败，直接用本目录的完整 `InstallNET.sh`，或按 patch 里的两个 hunk 手工合并：

1. 参数解析加 `-raid-disks` 分支和 `setRaidDisks` 变量；
2. `getDisk()` 末尾调用 `selectRaidDisks`，并加入该函数；
3. 用法提示加 `-raid` / `-raid-disks`。

## 已验证

- `bash -n` 通过
- `selectRaidDisks` 单测：`sda,sdb` / `sda sdb` / `/dev/sda,/dev/sdb` / `all` / 去重 / 不存在磁盘报错
- 生成的 Debian preseed（2 块盘、RAID0）只包含：

  ```
  d-i partman-auto/disk string /dev/sda /dev/sdb
  /boot: /dev/sda2#/dev/sdb2
  /:     /dev/sda3#/dev/sdb3
  ```

  不包含 sdc/sdd。

> 未在真实目标机上执行安装（会清盘）；请先在目标机核对 `lsblk` 盘名再运行。
