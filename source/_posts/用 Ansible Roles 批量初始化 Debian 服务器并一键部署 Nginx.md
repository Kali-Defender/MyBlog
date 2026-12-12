---
title: 用 Ansible Roles 批量初始化 Debian 服务器并一键部署 Nginx
date: 2026/10/28
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Linux
banner: /img/head.png
description: 三台 Debian 主机用 Ansible Roles 做初始化，再用 playbook 部署 Nginx，靠 /hello 与 changed=0 验证幂等。
---

三台 Debian 受控机、两个 playbook、六个初始化任务，外加一个 `/hello` 探针，这就是 `ansible_project`（MIT-0）的全部。动手之前我想清楚了一件事，手工配出来的环境，第三台永远和第一台不一样，而且没人说得清差在哪里，这种差异最后都会变成排错时的糊涂账。

所以这次的目标是把它写死成流程。控制机 `vm1` 用 SSH 密钥加 sudo 管住三台受控机，一次做完主机名、`ops` 用户、免密 sudo、SSH 密钥、apt 源和 SSH 加固这六件事，再用另一个 playbook 把 Nginx 装好、配好、首页换掉，最后要求整套流程可重跑，再跑一遍 `changed=0`。

## 一、为什么不写成一个大 playbook

初始化（init）和业务部署（nginx）的生命周期完全不同，前者一辈子跑一次，后者要反复迭代。混在一个 playbook 里，每改 Nginx 配置都要把整套初始化重跑一遍，风险白白放大，拆成 Roles 之后 `Init.yaml` 和 `site.yaml` 谁变谁跑。

## 二、拓扑和清单

控制机 `vm1` 装 Debian 和 ansible-core，带一个 `ansible.posix` collection，三台受控机 `debian1~3` 都落在 Host-Only 的 192.168.88.0/24 上。另一张 NAT 网 192.168.118.0/24 专门出网和拉 apt 包，验证与内网互访只走 Host-Only。

```text
                        192.168.88.100
                        ┌──────────────┐
                        │ Debian       │
                        │ Ansible      │   控制机 vm1
                        └──────┬───────┘
                     SSH密钥 + sudo
             ┌─────────────────┼─────────────────┐
        ┌────┴────┐      ┌─────┴────┐      ┌─────┴────┐
        │ Debian1 │      │ Debian2 │      │ Debian3 │
        └─────────┘      └──────────┘      └──────────┘
        192.168.88.101   192.168.88.102   192.168.88.103
        └──────────────── web 组 ──────────────────────┘

双网段：
  192.168.88.0/24   Host-Only 网段（验证、内网互访）
  192.168.118.0/24  NAT 动态网段（外网访问 / apt 下载）
```

| 角色 | 主机名 | 系统 / 说明 |
|------|--------|-------------|
| 控制机 | vm1 | Debian，ansible-core + `ansible.posix` |
| 受控机 | debian1/2/3 | Debian，Python 3.13，部署 Nginx |

## 三、目录结构先定死

目录一次定下来，后面加东西就不用改形状。`defaults` 和 `vars` 我都留着，前者放用户可能想覆盖的东西，也就是 apt 镜像地址，后者放角色内部真正的常量，现在 `vars` 是空的，标准骨架还在，以后往里塞内容不必动别的文件。

```text
ansible_project/
├── inventory.ini          # 主机清单（web 组：debian1~3）
├── Init.yaml              # 基础初始化 playbook
├── site.yaml              # Nginx 部署 playbook
├── secrets.yml            # Ansible Vault（AES256）加密变量
├── .gitignore             # 排除 vim 交换文件
└── roles/
    ├── init/
    │   ├── tasks/main.yml           # 6 个任务
    │   ├── templates/sources.list.j2
    │   ├── handlers/main.yml        # 更新 apt 缓存、重启 ssh
    │   ├── defaults/main.yml        # apt 镜像地址（可覆盖）
    │   ├── vars/  meta/  README.md
    └── nginx/
        ├── tasks/main.yml           # 安装、启动、渲染配置、部署首页
        ├── templates/nginx.j2
        ├── files/index.html
        ├── handlers/main.yml        # 重启 nginx
        └── vars/  meta/  tests/  README.md
```

## 四、init 角色里的六个动作

六个任务，每个任务的注释里都写了对应的原生 Linux 命令，这是我坚持的习惯。Ansible 把细节抹平了，出问题的时候还是得落回 shell 去查，注释里没有等价命令，排错就只能一点点猜。

| # | 任务 | 模块 | 等价的 shell |
|---|------|------|--------------|
| 1 | 设置主机名 | `hostname` | `hostnamectl set-hostname debian1` |
| 2 | 创建 ops 用户 | `user` | `useradd -m -s /bin/bash ops` |
| 3 | 免密 sudo | `copy` + `validate` | 写 `/etc/sudoers.d/ops-nopasswd` 并 `chmod 0440` |
| 4 | SSH 密钥 | `ansible.posix.authorized_key` | 组装 `~/.ssh` 权限 + 追加 `authorized_keys` |
| 5 | apt 源 | `template` + `notify` | `cp` 备份 + 改 `sources.list` + `apt-get update` |
| 6 | SSH 加固 | `lineinfile` ×2 + `notify` | `sed` 改 `sshd_config` + `systemctl restart ssh` |

### 4.1 主机名交给清单

主机名不写死，取 `inventory_hostname`，清单里叫什么机器上就是什么，`debian1` 这台一定叫 `debian1`。这是清单即事实来源的最小体现，以后加机器也不用回头改硬编码。

```yaml
- name: 设置主机名为inventory里的名字
  ansible.builtin.hostname:
    name: "{{ inventory_hostname }}"
```

### 4.2 免密 sudo 靠 validate 兜底

直接往 sudoers.d 里 `echo` 一行，语法错一处 sudo 就整体报废，只能靠控制台或者单用户模式救回来，所以这个操作我不敢不带校验，宁可多写一行 validate。

```yaml
- name: 给ops免密sudo
  ansible.builtin.copy:
    dest: /etc/sudoers.d/ops-nopasswd
    content: "ops ALL=(ALL) NOPASSWD:ALL\n"
    owner: root
    group: root
    mode: "0440"
    validate: "visudo -cf %s"
```

`validate` 让 Ansible 先把内容写进临时文件，用 `visudo -cf` 过一遍才覆盖正式文件，`mode: 0440` 和 `owner: root` 也不是可选项，权限过宽 sudo 会直接忽略这个文件。整个角色里这一行是我最有安全感的地方，它把不可逆的操作换成了一次允许失败的校验。

### 4.3 apt 源模板化

模板只认 `ansible_distribution_release`，自动取 `bookworm` 这类代号，换发行版不用动内容。镜像地址抽到 `defaults/main.yml`，想换国内源改一处就够，也可以在 playbook 里覆盖。

```jinja
{{ ansible_managed | comment }}
# 由 Ansible roles/init 自动生成，请勿手动编辑

deb {{ apt_mirror }} {{ ansible_distribution_release }} main contrib non-free non-free-firmware
deb {{ apt_mirror }} {{ ansible_distribution_release }}-updates main contrib non-free non-free-firmware
deb {{ apt_mirror_security }} {{ ansible_distribution_release }}-security main contrib non-free non-free-firmware
```

`backup: true` 会保留原文件，改坏了能回滚。文件变化之后用 `notify: 更新apt缓存` 触发 handler，没变就不跑 `apt-get update`，这正是幂等的关键所在。

### 4.4 SSH 加固和那个顺序陷阱

```yaml
- name: 禁止root密码登录
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin prohibit-password'
  notify: 重启ssh

- name: 禁止密码认证
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PasswordAuthentication'
    line: 'PasswordAuthentication no'
  notify: 重启ssh
```

两个任务 notify 同一个 handler，Ansible 在执行阶段对同名 handler 去重，所以即便两处都变更，`ssh` 也只重启一次，这比在任务里直接写 `service: state=restarted` 优雅得多。

`regexp: '^#?PermitRootLogin'` 同时匹配被注释掉的默认行和已经改过的行，第一次跑是替换注释行，第二次跑就是无操作，重复执行不会把这份配置改出第二种写法。

顺序上有个坑得先说清楚。加固会关闭密码登录，跑之前务必确认 `ops` 用户的密钥登录已经生效，否则就是把自己锁在门外。项目 README 里专门写了这一条，我认为它应该排在安全提示的第一位，因为代价是失去入口。

## 五、nginx 角色只有四步

部署本身不复杂，装包、启动、渲染配置、部署首页，第 3、4 步都 `notify: 重启 nginx`，同样只重启一次。

```yaml
- name: 安装Nginx        → apt: name=nginx state=present
- name: 启动Nginx服务    → service: state=started enabled=true
- name: 渲染 nginx 配置  → template: nginx.j2 → sites-available/default
- name: 部署应用首页     → copy: index.html → /var/www/html/index.nginx-debian.html
```

### 5.1 Debian 的默认首页不叫 index.html

在 Debian 和 Ubuntu 上，Nginx 装完的欢迎页文件名是 `index.nginx-debian.html`，不是 `index.html`。只往 `/var/www/html/index.html` 丢文件，浏览器打开的还是欢迎页，而 `curl` 又确实返回 200，第一次遇到的人容易在终端前卡很久。

```nginx
root /var/www/html;
index index.nginx-debian.html index.html;
```

模板里把 `index.nginx-debian.html` 显式排在前面，自定义首页也直接覆盖到这个文件名上，两条同时做才稳，只靠其中一条，访问根路径时仍可能落到欢迎页。

### 5.2 /hello 探针

这个三行配置是整个项目里性价比最高的东西，`=` 是精确匹配，不受 `location /` 的 `try_files` 影响，不会 404，拿来做部署后的自检刚好。

```nginx
location = /hello {
    add_header Content-Type text/plain;
    return 200 'hello from {{ inventory_hostname }} ({{ ansible_default_ipv4.address }})\n';
}
```

```bash
$ curl http://192.168.118.101/hello
hello from debian1 (192.168.118.101)
$ curl http://192.168.118.102/hello
hello from debian2 (192.168.118.102)
```

模板在渲染时就把主机名和 IP 烤进去了，每条返回都能证明这台机器收到的是自己的配置，而不是三台共用一份。`add_header` 保证浏览器和终端不会把纯文本当 HTML 下载，配置渲染正确、服务在跑、清单映射正确，一条 `curl` 就同时验证了。

## 六、执行顺序是先 root 后 ops

首跑有个鸡生蛋问题，清单里写的是 `ansible_user=ops`，但第一次跑的时候 `ops` 还没被创建，所以临时用 `-u root -k` 覆盖连接用户，交互输入密码。这是整套流程里唯一一次需要密码的地方。

```bash
ansible-playbook Init.yaml -i inventory.ini -u root -k
```

`ops`、密钥、免密 sudo 都就位之后，`site.yaml` 就能完全无密码、无交互地跑，之后每次部署都是这个形态，人不用守在机器前面。

```bash
ansible-playbook site.yaml -i inventory.ini
```

用到加密变量的时候，再多给一个 vault 密码文件，用 `--vault-password-file` 指到仓库外面那份就行，不用交互输入。

```bash
ansible-playbook site.yaml -i inventory.ini --vault-password-file ~/.vault_pass
```

验证按五项来，命令都在下面这段里，逐条抄就行。

```bash
# 1) 连通性：三台全返回 pong
ansible web -i inventory.ini -m ping

# 2) 首页 200
curl -s -o /dev/null -w '%{http_code}\n' http://192.168.118.101/

# 3) /hello 探针：主机名 + IP
curl http://192.168.118.101/hello

# 4) 初始化结果
ssh ops@192.168.118.101 hostnamectl status
ansible web -i inventory.ini -m shell -a 'sudo -n true && echo sudo-ok'
ansible web -i inventory.ini -m shell -a 'grep -E "^(PermitRootLogin|PasswordAuthentication)" /etc/ssh/sshd_config'

# 5) 幂等性：再跑一遍应 changed=0 / failed=0
ansible-playbook Init.yaml -i inventory.ini
ansible-playbook site.yaml -i inventory.ini
```

第 5 步是我判断这个项目算不算完成的唯一判据。`PLAY RECAP` 里 `changed=0`、`failed=0`，说明所有任务都用了声明式模块，handler 也没有乱触发。

## 七、复盘

| 问题                    | 现象                    | 处理                                                                      |
| --------------------- | --------------------- | ----------------------------------------------------------------------- |
| Debian 默认首页文件名不同      | `curl /` 返回 Nginx 欢迎页 | 首页覆盖到 `index.nginx-debian.html`                                         |
| sudoers 语法风险          | 写错则 sudo 全废           | `validate: visudo -cf %s` + `mode 0440`                                 |
| 首跑无 `ops` 用户          | 直接跑 playbook 认证失败     | 首跑 `-u root -k`，之后走密钥                                                   |
| SSH 加固自锁              | 禁密码后无法登录              | 先验证密钥可用，README 明确警告                                                     |
| 两处改 `sshd_config`     | 担心重启两次断开              | 同名 handler 自动去重                                                         |
| vim 交换文件误入仓库          | `.Init.yaml.wap` 之类   | `.gitignore` 排除 `*.wap/*.swp/*.swo`（本次目录里确实还残留一个 `.wap`，说明规则加得及时但清理要跟上） |

这个项目的价值不在几行 YAML 装了 Nginx，而在把三件容易出事的事情变成可重复、可验证、可回退的流程。Roles 加 defaults 保证一次写好、N 台一致，`changed=0` 证明幂等，`/hello` 证明每台跑的是自己的配置，`backup: true` 留了回滚余地，`validate` 挡住 sudoers 的语法风险，SSH 加固带着明确的安全前提。

清单里三台机器、两个 playbook、六个初始化任务和一个 `/hello` 探针，凑起来就是从裸机到三台可访问、主机名正确、运维用户就位、SSH 已加固的 Web 节点，一条命令的事。

*环境：Debian，ansible-core，`ansible.posix` collection；受控机 Python 3.13（`/usr/bin/python3.13`）；License MIT-0。*
