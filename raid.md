[[https://wiki.alpinelinux.org/wiki/Setting_up_a_software_RAID_array]]

[[https://wiki.archlinux.org/index.php/RAID]]

## Adding a disk to a RAID 1 (mirror)

`mdadm --grow /dev/md0 --level=1 --raid-devices=2 --add /dev/sda1`


## Creating a RAID 1 mirror

`mdadm --create --level=1 --raid-devices=2 /dev/md0 /dev/sda1 /dev/sdb1`

## Removing an unplugged / failed disk

`mdadm /dev/md0 --remove detached`


## Preparing a disk for the mirror

(via https://askubuntu.com/questions/200801/how-should-a-raid-partition-be-created-and-configured-using-parted)

```
parted -a optimal /dev/sdN

mktable gpt 

mkpart 1
# any partition type
2048s
-2048s
set 1 raid on
```

