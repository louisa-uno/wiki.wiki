## General
https://192.168.1.187:8006

## VMs
- [docker - 192.168.1.188](https://github.com/louisa-uno/wiki/wiki/docker)

## ZFS RAID
### How to recreate
Proxmox UI config:
Name: raidz2
Raid Level: RAIDZ2
Compression: on
ashift: 12
```bash
zfs set compression=lz4 raid2
zpool add raid2 log /dev/disk/by-id/nvme-eui.e8238fa6bf530001001b448b4a4345ad-part2
zpool add raid2 cache /dev/disk/by-id/nvme-eui.e8238fa6bf530001001b448b4a4345ad-part1
```

### How to read status & stats
```bash
zpool status
## reading iostats with refresh every 60s
zpool iostat -v raid2 -n 60
```

### How to replace disk
```bash
zpool offline zpool_name disk_name
zpool replace zpool_name old_disk new_disk
## Example:
## zpool offline raid2 ata-ST4000VN006-3CW104_ZW62Y7P7-part1
## zpool replace raid2 /dev/disk/by-id/ata-ST4000VN006-3CW104_ZW62Y7P7-part1 /dev/disk/by-id/ata-ST4000VN008-2DR166_ZDHBJ41W
```