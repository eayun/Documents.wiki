# 加入数据域失败，提示已经连接某个存储
## 出现步骤
* 部署好Hosted Engine环境后，新建NFS数据域
* 由于某些原因(如存储连接出问题之类的)，engine虚拟机pause
* 手动执行命令：

    * hosted-engine --connect-storage
    * hosted-egnine --start-pool

* 启动engine虚拟机：

    * hosted-engine --vm-start

* 等待虚拟机启动完毕后，engine能够正常运行，登录到webadmin，激活之前添加的NFS数据域
* 提示激活失败：

    * vdsm.log

  CannotConnectMultiplePools: Cannot connect pool, already connected to another pool: ("['5a43ddf9-9b3d-4672-9635-14bcb5fab09d']",)

    * engine.log

  IrsBroker::Failed::GetStoragePoolInfoVDS due to: IRSNonOperationalException: IRSGenericException: IRSErrorException: IRSNonOperationalException: Could not connect host to Data Center(Storage issue)

## 能否复现
* 不用复现虚拟机pause的状态也能出现存储的问题
* 关闭NFS服务
* 虚拟机也许因为NFS服务关闭，连接不上存储而处于pause的状态，也可能不会
* 重启主机上的vdsmd，保证/rhev/data-center/目录下只有一个mnt/目录，而没有以spUUID命名的目录
* 启动NFS服务
* 在主机上执行：

    * hosted-engine --connect-storage
    * hosted-engine --start-pool

* 此时，看到/rhev/data-center/目录下多了个以spUUID命名的目录，这个目录是hosted-engine所使用的存储的spUUID

## 一些分析
* /rhev/data-center/目录下有两个目录，一个以spUUID命名，一个是mnt/
* 在mnt/下，是该主机所挂载的所有存储域
* 正常情况下，以spUUID命名的目录链接到mnt/目录的数据域中，也就是，这个spUUID应该是数据域的spUUID
* 此时出现错误的时候，这个spUUID指向hosted engine所使用的特殊spUUID，所以出错

## 备注
* spUUID是StorageDomain的poolID

## 结论
* StoragePool对应于DataCenter，因此，主机只能连接到一个StoragePool，也就是只能加到一个数据中心里
* StorageDomain对应于数据中心里的存储域，数据中心里可以有多个存储域
* Hosted Engine所使用的数据中心是一个隐藏的数据中心，对于VDSM来说，这个数据中心是不可见的
* 执行了

    * hosted-engine --connect-storage
    * hosted-engine --start-pool

* 就相当于连接到Hosted Engine的隐藏数据中心，并且激活了这个数据中心
* 此时主机就不能再连接到其他StoragePool了，因为它已经连接到了一个StoragePool，所以报错
* 因此，那两个命令在部署完毕以后是 **不应该使用** 的


