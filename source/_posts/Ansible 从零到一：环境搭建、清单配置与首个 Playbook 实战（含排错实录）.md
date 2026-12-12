---
title: Ansible 从零到一：环境搭建、清单配置与首个 Playbook 实战（含排错实录）
date: 2026/10/28
categories: 
  - 运维进阶
tags: 
  - Linux
banner: /img/head.png
description: 一台 Debian 主控端管三台虚拟机，从装 Ansible、写清单到第一份 playbook 跑通，中间撞上指纹校验、免密登录与解释器版本三类报错。
---

## 一、装 Ansible 并确认版本

主控端是一台 Debian 13.7，受控端是三台虚拟机，地址从 192.168.118.101 排到 103。我原以为最难的是写剧本，动手后才发现时间全花在连通性上，ping 连着失败两轮。安装没什么可折腾，Debian 仓库有现成的包，装完顺手看一眼版本，模块文档跟着版本走，后面查参数时能对上。

```bash
sudo apt install ansible
ansible --version
```

## 二、清单要写清楚管哪些机器

Ansible 不会自己去网络上找机器，它先要一份名单，也就是清单。我给它单开了项目目录，清单文件叫 inventory.ini，三台虚拟机归进 myhosts 组，组名执行命令时要用到，拼错一个字母整条命令就落空。

```bash
mkdir ansible_project && cd ansible_project
touch inventory.ini
```

```ini
[myhosts]
192.168.118.101
192.168.118.102
192.168.118.103
```

清单写完先别急着 ping，用 ansible-inventory 带 --list 过一遍，它把解析结果按组打出来，格式或组名错了当场就报，比留到剧本执行到一半再回头翻文件省事。

```bash
ansible-inventory -i inventory.ini --list
```
![验证清单](/img/Ansible/验证清单.png)

## 三、一次 ping 撞出三轮报错

```bash
ansible myhosts -m ping -i inventory.ini
```

第一次探连通性用最轻量的 ping 模块，第一下就红了，报错是 Host key verification failed。SSH 第一次连陌生主机要确认指纹，记录落在 ~/.ssh/known_hosts 里，这三台新机器没有记录，而 Ansible 不接受未知主机放行，握手阶段就把连接掐了。
![ping错误](/img/Ansible/ping错误.png)

处理办法是手动连一遍，让指纹落进 known_hosts，三台各连一次，问是否继续时输入 yes，这一步只解决指纹，密码那关还在后面。

```bash
ssh root@192.168.118.101  # 假设受控系统用户是 root
ssh root@192.168.118.102
ssh root@192.168.118.103
```
![交互](/img/Ansible/交互.png)

再 ping 还是红字，这次是 Permission denied。SSH 能连上，但 Ansible 走非交互式执行，每次人工输密码它就干不了活，主控端必须能用公钥直接登录受控端，先把密钥生成出来，再用 ssh-copy-id 推过去。
![ping错误1](/img/Ansible/ping错误1.png)

```bash
# 如果你之前没生成过密钥，先执行这句，一路回车
ssh-keygen -t rsa

# 把公钥拷贝给受控机（每台机器都执行一次）
ssh-copy-id debian@192.168.118.101
ssh-copy-id debian@192.168.118.102
ssh-copy-id debian@192.168.118.103
```

公钥推完再 ping，红字换成绿字，三台一起返回成功。前面两次失败都不是配置写错，而是 SSH 的信任链没建起来，指纹和公钥缺一样都不行。
![成功](/img/Ansible/成功.png)

绿字里还夹着一行警告。Ansible 自动扫到了解释器路径 /usr/bin/python3.13，并提示不在配置里写死的话，以后受控机装了别的版本它可能挑错。这行警告不影响执行，我还是回清单补了两个组变量，ansible_user 指定登录账号，ansible_python_interpreter 固定解释器路径。

```ini
[myhosts]
192.168.118.101
192.168.118.102
192.168.118.103

[myhosts:vars]
ansible_user=debian
ansible_python_interpreter=/usr/bin/python3.13
```

补完变量再 ping，红字消失，清单和登录这两块就算收拾干净了，接下来才是剧本。
![成功1](/img/Ansible/成功1.png)

## 四、第一份 playbook

ping 只能把一条命令推过去跑一次，谈不上编排。真正要把一批操作固化下来、每次按同样顺序执行，得靠剧本，也就是 playbook。我在项目目录里新建 playbook.yaml，两个任务，一个用 ping 模块探活，一个用 debug 打印 Hello world，hosts 指向 myhosts 组。

```yaml
- name: My first play
  hosts: myhosts
  tasks:
   - name: Ping my hosts
     ansible.builtin.ping:

   - name: Print message
     ansible.builtin.debug:
       msg: Hello world
```

```bash
ansible-playbook -i inventory.ini playbook.yaml
```

执行时用 -i 指定清单，playbook 名字跟在最后，三台结果按顺序打出来。收尾的 PLAY RECAP 里，ok=3 changed=0 unreachable=0 failed=0 就说明三台都到位，没有失败也没有意外变更。
![剧本成功](/img/Ansible/剧本成功.png)

## 五、一条命令怎么变成 task

第一个剧本跑通只说明管道通了，真正写的时候面对的是一堆日常 shell 命令。我后来的习惯是先在机器上手动做一遍，拿到确切命令，再去模块库里找对应的模块，而不是对着 YAML 硬凑。

```bash
hostnamectl set-hostname node1
```

找模块靠 ansible-doc 的 -l 参数，它列出全部模块名，接一个 grep 过滤关键词，要改主机名就搜 hostname。模块找到还得看它认哪些参数，ansible-doc 后面直接跟模块名就是文档，改主机名的参数叫 name，值填目标主机名。

```bash
ansible-doc -l | grep -i hostname
ansible-doc hostname
```

参数对上，一个 task 就成型了，写法是名字、模块、参数三层，name 只是任务描述，真正干活的是下面那个模块，缩进或参数名错一个字符它就跑不起来。

```yaml
- name: 修改主机名
  ansible.builtin.hostname:
    name: node1
```

写死 node1 只能管一台，换成变量才能复用。inventory_hostname 是内置变量，值是清单里登记的主机名，填进 name 之后，同一个 task 在三台机器上会各自改自己的名字。

```yaml
- name: 修改主机名
  ansible.builtin.hostname:
    name: "{{ inventory_hostname }}"
```

单个 task 只是零件，要被执行得装进 play，一个 play 至少要有 hosts 和 tasks 两段，become 打开表示提权执行，这几样凑齐 Ansible 才认。

```yaml
---
- name: 基础配置
  hosts: all
  become: true
  tasks:
    - name: 修改主机名
      ansible.builtin.hostname:
        name: "{{ inventory_hostname }}"
...
```

改完别直接往生产上跑，先拿 --syntax-check 过语法，它只查文件不连机器；再用 --check --diff 走演练，把将要发生的变化打出来；两步都干净才正式执行。查模块的捷径我整理成了表，常见命令和对应模块照着找比翻文档快。

```bash
ansible-playbook -i inventory.ini xxx.yaml --syntax-check
ansible-playbook -i inventory.ini xxx.yaml --check --diff
ansible-playbook -i inventory.ini xxx.yaml
```

| 命令 | 模块 |
|------|------|
| `hostnamectl set-hostname` | `hostname` |
| `useradd` | `user` |
| `apt install` | `apt` |
| `systemctl restart` | `service` / `systemd` |
| `sed -i` | `lineinfile` |
| `cp` | `copy` / `template` |

## 六、缩进和几个后来才明白的点

YAML 靠缩进表达层级，缩进写错是这活里最常见的翻车点，Ansible 报的位置经常指不到真正出问题的那一行。冒号后面必须有空格，同层的键左对齐，参数的缩进比模块名多两格，下面这段骨架就是照这个排的。

```yaml
- name: task名              # 2空格 + "- "
  模块名:                    # 和 name 对齐
    参数: 值                 # 比模块名多缩进 2 格
```

还有一件容易被当成故障的事，受控端毫无反应。命令发下去，三台机器屏幕上什么都没有，其实 Ansible 是集中式输出，受控机后台静默执行，结果统一回到主控端。这一圈走下来，装、清单、ping、剧本本身技术含量都不高，卡住人的全在连接和格式上。
