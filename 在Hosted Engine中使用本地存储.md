## 如果只有一台机器，不使用共享存储，而希望可以使用本地存储，如何使用EayunOS4.1来部署？
* 由于EayunOS4.1是基于oVirt3.5的，目前它的部署只支持NFS和iSCSI两种存储，对于本地存储使用的解决方案如下：
* 部署过程，Hosted Engine会等待appliance中engine部署好：</br>


  You may also be interested in installing ovirt-guest-agent-common package in the VM.</br>

  To continue make a selection from the options below:</br>

  (1) Continue setup - engine installation is complete</br>

  (2) Power off and restart the VM</br>

  (3) Abort setup</br>

  (1, 2, 3)[1]: 

* 当engine部署好以后，实际上已经可以访问了，此时，用webadmin登录到engine环境里
* 在环境中新建一个local数据中心，选择类型为“本地的”，即使用本地存储
* 在这个数据中心中建立一个集群
* 回到部署中，在上述等待中输入1，即通知Hosted Engine的部署程序，Engine已经部署完成
* 此时，Hosted Engine的部署程序会检测engine环境中所有的集群，然后列出，询问要把当前的主机加到哪个集群中：</br>


  Engine replied: DB Up!Welcome to Health Status!</br>

  Enter the name of the cluster to which you want to add the host (Default, local) [Default]: local

* 选择local集群，完成部署
* 登录到webadmin，新建本地存储，即可在Hosted Engine的环境中使用本地存储