Information from [site](https://waal70blog.wordpress.com/2017/12/16/disable-journaling-on-sd-card-raspberry-pi/) 

```
# echo u > /proc/sysrq-trigger 
# echo s > /proc/sysrq-trigger 
# tune2fs -O ^has_journal /dev/mmcblk0p2 
# e2fsck -fy /dev/mmcblk0p2 
# echo s > /proc/sysrq-trigger 
# echo b > /proc/sysrq-trigger
```