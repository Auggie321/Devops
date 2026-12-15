# Vagrant

基于 Vagrant 的本地多节点虚拟机编排示例，适用于快速搭建可复现的 Linux 实验与测试环境（如 Ansible / 集群测试）。

## 适用场景

- 通过单一 `Vagrantfile` 代码化定义多台本地虚拟机，避免在 GUI 中重复创建与配置。
- 需要完整内核、systemd、网络隔离或多节点架构时，作为容器环境的补充。

## 常用命令

```bash
# 查看本地已有镜像
vagrant box list

# 添加本地镜像（可选）
vagrant box add <box-name> /path/to/package.box

# 启动并初始化所有虚拟机
vagrant up

# 查看当前虚拟机状态
vagrant status

# 登录指定节点
vagrant ssh master

# 关闭虚拟机
vagrant halt

# 销毁虚拟机
vagrant destroy -f
```

## 示例说明

当前目录下的 `Vagrantfile` 会使用 VirtualBox 启动 3 台 Ubuntu 24.04 节点（使用 VirtualBox 默认允许的 `192.168.56.0/24` 私网段）：

| 节点名 | IP 地址 | 规格 |
| :--- | :--- | :--- |
| `master` | `192.168.56.11` | 1 vCPU / 1024 MB |
| `node1` | `192.168.56.12` | 1 vCPU / 1024 MB |
| `node2` | `192.168.56.13` | 1 vCPU / 1024 MB |

## 参考文档

- [Vagrant 官方文档](https://developer.hashicorp.com/vagrant/docs)
