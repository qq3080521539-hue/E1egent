---
title: Linux 命令行基础
aliases: [Linux命令行, 命令行实训, 第三章小测]
tags: [Linux, 命令行, 文件权限, 期末复习]
created: 2026-12-29
source: Linux课程复习笔记.md
up: "[[Linux期末复习-总览]]"
---

# Linux 命令行基础

> [!abstract]
> 一条路径贯穿全部操作：`~ → ~/study → ~/study/notes → ~/study/backup → ~/study/temp`。
> 记住这条链，七个部分的 `cd` 与 `../` 就不会走错。

## 1 上机环境（可能考填空）

| 步骤 | 命令 / 动作 |
|---|---|
| 解压 VM 压缩包 | 依次执行 `INST.cmd`、`INST.Net.cmd` |
| 运行虚拟机本体 | 往下翻找到 VM 本体运行，装老师给的系统 |
| 允许 root 远程登录 | `vi /etc/ssh/sshd_config` → 找 `PermitRootLogin` 行，改成 `PermitRootLogin yes`（找不到就在文件末尾手动加一行） |
| 保存退出 | 按 `Esc` → 输入 `:wq` 回车 |
| 重启 SSH 生效 | `systemctl restart sshd` |
| 设密码 | `passwd` → 设 `123123` |
| 查虚拟机 IP | `ip a` |
| Windows 连接 | CMD 里 `ssh root@192.168.128.128` → 输 `yes` → 输密码 |

> [!tip] 前提：**已用 root 登录，或在命令前加 sudo**；所有操作按顺序执行。
> `192.168.128.128` 只是样例地址，实机以 `ip a` 里 `inet` 后面的地址为准。

## 2 单句命令题

### 2.1 命令解释

| 题 | 命令 | 标准答法 |
|---|---|---|
| 1 | `ls -l /home` | 以**长格式**显示 `/home` 目录下的内容（含权限、属主、属组、大小、时间、文件名）。`-l` = long |
| 2 | `grep -i -n "error" /var/log/syslog` | **忽略大小写**，在 `/var/log/syslog` 中查找 `"error"`，并**显示匹配行的行号**。`-i` = ignore-case，`-n` = number |

### 2.2 命令编写

| 题 | 答案 | 思路 |
|---|---|---|
| 3 找主目录下所有 `.txt` | `find ~ -type f -name "*.txt"` | `~` = 主目录，递归查找，`-type f` 只留普通文件 |
| 4 report.txt：所有者读写、组只读、其他无权限 | `chmod 640 report.txt` | `rw-` = 6、`r--` = 4、`---` = 0 → **640** |
| 5 列出定时器及下次触发时间 | `systemctl list-timers` | `NEXT` 列 = 下次触发，`UNIT` 列 = 定时器名；加 `--all` 连未激活的一起列 |

> [!tip] 速记
> `ls -l` 看详细 · `grep -in` 带行号且忽略大小写 · `find ~ -name` 递归找 · `chmod 640` 三位数 · `list-timers` 看 NEXT。

## 3 第三章小测：命令行基础实训（7 部分全流程）

### 3.1 第一部分 · 认识当前位置

| 步 | 命令 | 返回 |
|---|---|---|
| 1 显示当前完整路径 | `pwd` | `/root`（或 `/home/用户名`） |
| 2 列内容（不含隐藏文件） | `ls` | 无输出（主目录初始为空）或已有内容 |
| 3 建 study | `mkdir study` | 无输出 |
| 4 再列确认 | `ls` | `study` |
| 5 进入 | `cd study` | 无输出 |
| 6 显示路径 | `pwd` | `/root/study` |

### 3.2 第二部分 · 建立子目录结构

```bash
clear
mkdir notes backup temp      # 一次性建三个
ls                           # backup  notes  temp
cd notes                     # 无输出
pwd                          # /root/study/notes
```

### 3.3 第三部分 · 创建文件并写入内容

```bash
clear
touch linux.txt python.txt    # 无输出
ls                            # linux.txt  python.txt
```

用 **nano** 写 `linux.txt`（3 行）：

```text
Linux is an operating system.
Ubuntu is a Linux distribution.
Command line is powerful.
```

> [!tip] nano 操作：`nano linux.txt` → 录入 → `Ctrl+O` 回车保存 → `Ctrl+X` 退出。

用 **vim** 写 `python.txt`（按屏幕给出的行录入）：

```text
Python is a programming language.
Python is easy to learn.
```

> [!tip] vim 操作：`vim python.txt` → `i` 进入插入模式 → 录入 → `Esc` → `:wq`。

```bash
cat linux.txt                 # 显示 linux.txt 全部内容
cat linux.txt python.txt      # 一次性显示两个文件全部内容
```

### 3.4 第四部分 · 查看文件内容

```bash
clear
head -n 2 linux.txt           # 前 2 行（等价 head -2）
tail -n 1 linux.txt           # 最后 1 行（等价 tail -1）
wc -l linux.txt               # 统计行数，返回如：3 linux.txt
grep "Linux" linux.txt        # 查找包含 Linux 的行
```

### 3.5 第五部分 · 复制与移动（当前在 `notes`）

```bash
clear
cp linux.txt ../backup/       # 复制到上一级目录的 backup
ls ../backup                  # linux.txt
cd ../backup                  # 无输出
pwd                           # /root/study/backup
ls                            # linux.txt
mv linux.txt linux_copy.txt   # 重命名
ls                            # linux_copy.txt
```

### 3.6 第六部分 · 删除文件与目录（当前在 `backup`）

```bash
clear
cd ../temp                    # = /root/study/temp
touch a.txt b.txt c.txt       # 无输出
ls                            # a.txt  b.txt  c.txt
rm a.txt                      # 无输出
ls                            # b.txt  c.txt
cd ..                         # 返回 study
rm temp/b.txt temp/c.txt      # 删掉 temp 里剩的两文件
rmdir temp                    # 删空目录（空了才能 rmdir）
ls                            # backup  notes   （temp 已消失）
```

### 3.7 第七部分 · 查找与权限

```bash
clear
cd ~                                      # 回主目录
find ~/study -type f -name "*.txt"        # 找 study 下所有 .txt
cd ~/study/notes                          # 进 notes
chmod 700 linux.txt                       # 权限改 700
ls -l linux.txt                           # -rwx------ 1 root root 84 Dec  9 11:30 linux.txt
```

> [!warning] 这里的 `find` 会**命中 3 个文件**：`notes/linux.txt`、`notes/python.txt`、`backup/linux_copy.txt`（因为第五部分把副本改名成了 `linux_copy.txt`）。题目若问"找到几个"，答 3 个；排列顺序由系统决定，照屏幕写即可。

> [!tip] 本块口诀
> pwd → ls → mkdir → cd → pwd ／一次 `mkdir` 三目录／`touch` 两文件、nano + vim 写／`cat` 单 + 双／head 前 tail 后 wc 行 grep 找／cp → cd → mv／rm → `cd ..` → rmdir／cd ~ → find → chmod → ls -l

## 4 容易踩的坑

| 现象 / 写法 | 说明 |
|---|---|
| `cp linux.txt backup/` | 漏 `../`，会以为在 notes 下找 backup；跨目录一定用相对路径 `../backup/` |
| `rmdir temp` 报 `Directory not empty` | 目录里还有文件；先 `rm temp/*.txt` 或按题删到空 |
| `chmod 700` 后写 `-rwxrwxrwx` | 700 只能是 `-rwx------` |
| `chmod 640` 后写 `-rw-r-----` | 正确；`6`=rw-、`4`=r--、`0`=--- |
| `ls` 看不到隐藏文件 | 属正常，`ls` 默认不显示 `.` 开头的；题目没要求 `-a` 就别加 |
| `wc -l` 结果抄成 `2 linux.txt` | 行数按实际文件行数（linux.txt 是 3 行） |

## 5 回忆卡

> [!question]- ① `ls -l` 比 `ls` 多显示了什么？
> 权限、链接数、属主、属组、大小、修改时间，一行一个文件（长格式）。

> [!question]- ② `grep -i -n` 两个参数各管什么？
> `-i` 忽略大小写，`-n` 显示行号；`-in` 可合写。

> [!question]- ③ 把 notes 里的 linux.txt 复制到上级的 backup，命令是什么？
> `cp linux.txt ../backup/`。

> [!question]- ④ 所有者 rwx、组 r-x、其他 ---，八进制是多少？
> `751`。

> [!question]- ⑤ `rm` 和 `rmdir` 的区别？
> `rm` 删文件（`-r` 可删非空目录）；`rmdir` 只能删**空**目录。

> [!question]- ⑥ 在 `~/study/temp` 里怎么回到 `~/study`？
> `cd ..`（或 `cd ~/study`）。

---

同类命令行操作，可对照 [[用命令行操作-J-Link-烧录程序]] 里把命令写进脚本、模型化的思路（弱关联，仅作延伸）。

[[Linux期末复习-总览]] · [[systemd服务与定时器]]
