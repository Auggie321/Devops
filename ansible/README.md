# Ansible

Ansible 基础配置、目录规范与性能优化参考。

## 安装

推荐使用 `pipx` 在隔离环境中安装，避免污染系统 Python 环境：

```bash
pipx install --include-deps ansible
ansible --version
```

或使用 `venv`：

```bash
python3 -m venv ~/.venvs/ansible
source ~/.venvs/ansible/bin/activate
pip install --upgrade pip ansible
```

## 推荐目录结构

```text
ansible/
├── ansible.cfg          # 核心配置与性能调优
├── inventory/
│   ├── hosts.ini        # 主机清单
│   ├── group_vars/      # 组变量
│   └── host_vars/       # 主机变量
├── playbooks/           # Playbook 入口
└── roles/               # 可复用角色
```

## 性能优化要点

`ansible.cfg` 已内置常用的基础调优项：

- **并发执行**：`forks = 10`（默认 5，可按控制节点 CPU 与目标规模调整）
- **SSH Pipelining**：`pipelining = True`，减少远程执行时的 SSH 往返次数（需目标主机 `sudoers` 未启用 `requiretty`）
- **SSH 连接复用**：`ControlMaster=auto` 与 `ControlPersist=60s`，避免重复建立 SSH 连接
- **Facts 缓存**：`gathering = smart` 配合 `jsonfile` 缓存，减少重复采集系统信息的开销
- **耗时分析**：启用 `ansible.posix.profile_tasks` 回调插件，快速定位慢任务

## 快速验证

```bash
# 检查主机连通性
ansible all -m ping

# 查看 Inventory 解析结果
ansible-inventory --graph
```

## 参考文档

- [Ansible 官方文档](https://docs.ansible.com/ansible/latest/)
- [Ansible for DevOps (GitHub)](https://github.com/geerlingguy/ansible-for-devops)
