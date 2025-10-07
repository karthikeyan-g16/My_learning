## Linux LVM
From linux system\
| Physical disk -  XVDA |--> | Partitioned - XVDA1,XVDA2.. | 
1. This XVDA1,XVDA2 once partitioned cannot be extended or shrinked. 
2. We can add space to the disk xvda or add anaother disk xvdb
3. Physical disk should be used to create Virtual Group\
   XVDA1 (10G) + XVDA2 (5G) - **vg1 (15G)** - eg. _RootVG_
4. In Virtual Group we can use different Physical partitions to-gather and form a Volume Group.
5. From **VG** create Logical Volume LVM mentioning the size or extend LVM
6. Then use xfs_growfs and mention /home or / directory location to increase or grow the logical volume. 




