# 看文章
  1. https://www.kubernetes.org.cn/course/install
  2.https://github.com/HikoQiu/kubeadm-install-k8s
  3.https://kubernetes.io/zh/docs/setup/independent/install-kubeadm/
一、环境准备
环境	简介
环境	Vagrant + virtural box
系统	Centos 7
kubeadm	v1.3
kubernetes	v1.13.1
docker	v1.13.1，官方推荐使用 18.06，不过1.11, 1.12, 1.13 and 17.03 也会很好地运行， 见：https://kubernetes.io/docs/setup/cri/
1. 准备本地虚拟机
主机名	IP	配置	备注
m01	10.10.25.211	2核4G	master、同时作为 etcd 节点
m02	10.10.25.212	2核4G	master、同时作为 etcd 节点
m03	10.10.25.213	2核4G	master、同时作为tecd 节点
n01	10.10.25.214	2核4G	工作节点 node，容器编排最终 pod 工作节点
n02	10.10.25.214	2核4G	工作节点 node，容器编排最终 pod 工作节点

为了方面后面操作，配置 m01 m02 m03 n01 n02 的 /etc/hosts，如下：

# sudo vi /etc/hosts

10.10.25.211 m01  api.k8s.hiko.im
10.10.25.212 m02
10.10.25.213 m03
10.10.25.214 n01
10.10.25.215 n02

2. 虚拟机账号和 sudo 免密
在每台虚拟机上，创建 kubernetes 集群统一用户：kube

# useradd kube
# passwd kebe
# visudo
kube    ALL=(ALL)      NOPASSWD:ALL
%kube  ALL=(ALL)       NOPASSWD: ALL 

ii. 配置免密登录

为 m01 的 kube 和 root 账号配置免密登录，让 m01 上的 kube 可以免密登录到其他虚拟机的 kube 账号、m01 上的 root 可以免密登录到其他虚拟机的 root 账号。

在 m01 上，以 kube 账号，依次执行 ssh-copy-id，如下：

sudo su - kube
ssh-copy-id kube@m01
ssh-copy-id kube@m02
ssh-copy-id kube@m03
ssh-copy-id kube@n01
ssh-copy-id kube@n02
验证配置免密登录是否配置成功，在 m01 上依次测试免密登录时候成功，如：

## m01 虚拟机
ssh kube@m01
ssh kube@m02
ssh kube@m03
ssh kube@n01
ssh kube@n02
如果能正常免密登录到对应的虚拟机，表示配置通过。如果测试不通过，请先检查配置或重新配置，直到正常。

同理，配置 m01 的 root 免密登录到其他账号的 root 密码。如果不知道 root 账号，也可以手动拷贝 m01 root 账号的公钥文件的内容（ /root/.ssh/id_rsa.pub ），复制到其他机器的 /root/.ssh/authorized_keys 文件中。
ssh-copy-id root@m01
ssh-copy-id root@m02
ssh-copy-id root@m03
ssh-copy-id root@n01
ssh-copy-id root@n02

4. 关闭 SELinux 、关闭 swap 分区和配置 iptables
需要关闭 SELinux 避免安装过程中的 Permission Deny；关闭 Swap 分区，不然 kubelet 无法启动。 通过脚本进行配置所有机器。
yum install git
sudo su - kube
git conle https://github.com/HikoQiu/kubeadm-install-k8s.git
chmod +x ./init.sys.config.sh
./init.sys.config.sh

二、安装步骤



