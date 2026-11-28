# Attribution / License Notice

This repository contains a modified copy of `InstallNET.sh` from:

- Upstream: <https://github.com/leitbogioro/Tools>
- Path: `Linux_reinstall/InstallNET.sh` (master)

The original script header states `License: GPL`. The upstream repository does not
ship a separate `LICENSE` file; all original author credits and the GPL notice are
retained in the script header.

Modifications in this repository are limited to:

- selecting a subset of block devices as RAID members
  (`-raid-disks` / `-raid-disk` / `-setraid`, plus `-setdisk "sda,sdb"` convenience);
- updating the usage text;
- adding this notice and the README/patch files.

If you redistribute the script, keep the upstream attribution and the script's
license header intact.
