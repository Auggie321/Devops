# DevOps

DevOps 常用自动化配置、本地实验环境编排与最佳实践模板。

## 目录结构

```text
.
├── ansible/                # Ansible 性能调优配置与标准清单示例
│   ├── README.md
│   ├── ansible.cfg
│   └── inventory/
│       └── hosts.ini
└── vagrant/                # 基于 VirtualBox 的多节点本地测试环境编排
    ├── README.md
    └── Vagrantfile
```

## 快速开始

- **本地实验环境**：参考 [vagrant/README.md](vagrant/README.md)，使用 `vagrant up` 一键启动 3 节点 Ubuntu 24.04 测试集群。
- **Ansible 自动化**：参考 [ansible/README.md](ansible/README.md)，使用已调优的 `ansible.cfg` 与 `inventory/hosts.ini` 连接测试节点。
