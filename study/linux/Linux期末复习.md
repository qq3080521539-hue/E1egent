---
title: Linux 期末复习
aliases: [Linux复习, Linux期末]
tags: [Linux, systemd, 命令行, 期末复习]
created: 2026-12-29
source: Linux课程复习笔记.md
---

# Linux 期末复习：命令行 + systemd

> [!info] 先记住三件事
> **考试**：[U0202279] Linux 操作系统基础应用，2027-01-13（周三）09:00-11:00，**躬行楼 501**（自然语言处理实验室），8 号座，2.0 学分。
> **两条主线**：命令行操作（在目录树里走、建、看、移、删、给权限）与 systemd（用单元文件描述"做什么"和"什么时候做"）。
> **一种答法**：全程写成「输入的命令 + 终端返回」；没有输出就写"无输出"。

## 目录

- [[#一、答题规矩]]
- [[#二、命令行]]
- [[#三、systemd 服务与定时器]]
- [[#四、考前速览]]

## 一、答题规矩

1. 每部分先 `clear`，一段操作只在一个终端里做。
2. 命令和返回**成对写**；没有输出就写「无输出」，别留空。
3. 截屏要能看到上方刚运行的那条命令，不能只截返回。
4. 用户名、日期、文件大小、行数一律**照自己屏幕写**，不抄样例。

## 二、命令行

### 1. 上机环境（可能考填空）

| 步骤 | 命令 / 动作 |
|---|---|
| 解压 VM 压缩包 | 依次执行 `INST.cmd`、`INST.Net.cmd` |
| 运行虚拟机本体 | 往下翻找到 VM 本体运行，装老师给的系统 |
| 允许 root 远程登录 | `vi /etc/ssh/sshd_config`，把 `PermitRootLogin` 改成 `PermitRootLogin yes`（找不到就在文件末尾加一行） |
| 保存退出 | `Esc` → `:wq` 回车 |
| 重启 SSH 生效 | `systemctl restart sshd` |
| 设密码 | `passwd`，设为 `123123` |
| 查虚拟机 IP | `ip a` |
| Windows 连接 | CMD 里 `ssh root@192.168.128.128` → 输 `yes` → 输密码 |

前提是**已用 root 登录，或在命令前加 sudo**；`192.168.128.128` 只是样例地址，实机以 `ip a` 里 `inet` 后面的地址为准。

### 2. 常用命令，按用途记

**定位与目录**：`pwd`、`cd`、`ls`、`mkdir`

- `pwd` 输出当前完整路径；`cd study` 进子目录，`cd ..` 回上一级，`cd ~` 回主目录。
- `ls` 默认不显示隐藏文件；`ls -l` 是长格式，依次给出权限、链接数、属主、属组、大小、修改时间、文件名。
- `mkdir notes backup temp` 可一次建三个目录。

**创建、写入、查看**：`touch`、`nano`、`vim`、`cat`、`head`、`tail`、`wc`、`grep`

- `touch linux.txt python.txt` 建空文件。nano 保存按 `Ctrl+O` 回车、退出按 `Ctrl+X`；vim 按 `i` 进插入模式，写完 `Esc` 再 `:wq`。
- `cat` 看全文，还能一次看多个文件；`head -n 2` 前两行、`tail -n 1` 最后一行、`wc -l` 统计行数（返回如 `3 linux.txt`）。
- `grep "Linux" linux.txt` 找包含该词的行；`-i` 忽略大小写，`-n` 显示行号，可合写 `-in`。

**复制、移动、删除**：`cp`、`mv`、`rm`、`rmdir`

- `cp` 的目标带 `/` 表示"放进这个目录"；跨目录要用相对路径，如 `cp linux.txt ../backup/`。
- `mv linux.txt linux_copy.txt` 在同一目录里就是改名。
- `rm` 删文件，`rmdir` 只能删**空**目录。

**查找与权限**：`find`、`chmod`

- `find ~/study -type f -name "*.txt"`：从 study 递归找所有普通文件里的 `.txt`，`-type f` 就是"只要普通文件"。
- `chmod` 用三位八进制：`r`=4、`w`=2、`x`=1，相加。所有者读写、组只读、其他无权限 = `rw-`/`r--`/`---` = **640**。改完用 `ls -l` 验证，应显示 `-rw-r-----`。

### 3. 五个必背单句题

- **`ls -l /home`** —— 以长格式显示 `/home` 目录下的内容，包含权限、属主、属组、大小、时间与文件名；`-l` 即 long。
- **`grep -i -n "error" /var/log/syslog`** —— 忽略大小写（`-i`）在 `/var/log/syslog` 中查找 `error`，并显示匹配行行号（`-n`）。
- **找主目录下所有 `.txt`** —— `find ~ -type f -name "*.txt"`。
- **report.txt 改权限** —— `chmod 640 report.txt`。
- **列出定时器及下次触发时间** —— `systemctl list-timers`，看 `NEXT` 列（下次触发）和 `UNIT` 列（定时器名），加 `--all` 连未激活的一起列。

### 4. 第三章小测全流程（7 部分）

一条路径贯穿全题：`~ → ~/study → ~/study/notes → ~/study/backup → ~/study/temp`。记住这条链，`cd` 与 `../` 就不会走错。

**第一、二部分：认清位置，搭出目录结构**

```bash
clear
# 第一部分 认识当前位置
pwd                           # /root（或 /home/用户名）
ls                            # 无输出（初始为空）
mkdir study                   # 无输出
ls                            # study
cd study                      # 无输出
pwd                           # /root/study

# 第二部分 建子目录
clear
mkdir notes backup temp       # 一次建三个
ls                            # backup  notes  temp
cd notes                      # 无输出
pwd                           # /root/study/notes
```

**第三部分：创建文件并写入**

```bash
clear
touch linux.txt python.txt    # 无输出
ls                            # linux.txt  python.txt
```

用 nano 写 `linux.txt`（三行）：

```text
Linux is an operating system.
Ubuntu is a Linux distribution.
Command line is powerful.
```

用 vim 写 `python.txt`（两行）：

```text
Python is a programming language.
Python is easy to learn.
```

```bash
cat linux.txt                 # 显示 linux.txt 全部内容
cat linux.txt python.txt      # 一次显示两个文件
```

**第四到第七部分：查看、复制移动、删除、查找权限**

```bash
# 第四部分 查看内容
clear
head -n 2 linux.txt           # 前 2 行（等价 head -2）
tail -n 1 linux.txt           # 最后 1 行（等价 tail -1）
wc -l linux.txt               # 3 linux.txt
grep "Linux" linux.txt        # 含 Linux 的行

# 第五部分 复制与移动（当前在 notes）
clear
cp linux.txt ../backup/       # 复制到上一级的 backup
ls ../backup                  # linux.txt
cd ../backup                  # 无输出
pwd                           # /root/study/backup
mv linux.txt linux_copy.txt   # 重命名
ls                            # linux_copy.txt

# 第六部分 删除文件与目录（当前在 backup）
clear
cd ../temp                    # /root/study/temp
touch a.txt b.txt c.txt       # 无输出
ls                            # a.txt  b.txt  c.txt
rm a.txt                      # 无输出
ls                            # b.txt  c.txt
cd ..                         # 回到 study
rm temp/b.txt temp/c.txt      # 删掉剩下的两个文件
rmdir temp                    # 空目录才能删
ls                            # backup  notes（temp 已消失）

# 第七部分 查找与权限
clear
cd ~                                      # 回主目录
find ~/study -type f -name "*.txt"        # 找 study 下所有 .txt
cd ~/study/notes
chmod 700 linux.txt                       # 权限改 700
ls -l linux.txt                           # -rwx------ 1 root root 84 Dec  9 11:30 linux.txt
```

> [!warning] 第七部分的 `find` 实际会命中 **3 个** `.txt`：`notes/linux.txt`、`notes/python.txt`、`backup/linux_copy.txt`（第五部分把副本改名了）。题目问"找到几个"就答 3 个，排列顺序照屏幕写。

### 5. 三个最常见的坑

| 写法 | 后果与正确做法 |
|---|---|
| `cp linux.txt backup/` | 漏 `../`，会去当前目录找 backup；应写 `cp linux.txt ../backup/` |
| 目录里还有文件就 `rmdir` | 报 `Directory not empty`；先删空再 `rmdir`，删非空目录才用 `rm -r` |
| `chmod 700` 却写 `-rwxrwxrwx` | 700 只能对应 `-rwx------` |

## 三、systemd 服务与定时器

### 1. 先分清三个概念

- **单元文件**（`.service`、`.timer`）是 systemd 的配置载体，写在 `/etc/systemd/system/` 下。
- **`.service`** 描述"做什么"：`Type=oneshot` 表示跑一次就退出；`ExecStart=` 必须写**绝对路径**。
- **`.timer`** 描述"什么时候做"：里面**不写 `ExecStart`**，执行什么由同名 `.service` 决定。
- **target** 是启动分组：服务的开机自启挂 `multi-user.target`，定时器挂 `timers.target`。
- 一眼判类型：**有 `[Timer]` 节 = 周期任务；只有 `[Service]` 节 = 一次性任务。**

### 2. 周期任务：time-logger

两个文件。`/etc/systemd/system/time-logger.service`：

```ini
[Unit]
Description=Log current system time to file

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'date "+%Y-%m-%d %H:%M:%S" >> /var/log/system-time-record.txt'
```

`/etc/systemd/system/time-logger.timer`：

```ini
[Unit]
Description=Timer for logging system time

[Timer]
OnBootSec=1min
OnUnitActiveSec=3min
Persistent=true

[Install]
WantedBy=timers.target
```

三个参数与题干一一对应，这段是必背：

| 题干说法 | 参数 |
|---|---|
| 开机 1 分钟后首次执行 | `OnBootSec=1min` |
| 每次执行完成后隔 3 分钟再触发 | `OnUnitActiveSec=3min` |
| 关机错过，开机自动补跑 | `Persistent=true` |

操作四步，依次写：

```bash
systemctl daemon-reload
systemctl enable --now time-logger.timer
systemctl start time-logger.service
cat /var/log/system-time-record.txt
```

日志输出样例，一行一条时间：

```text
2026-12-04 11:24:46
2026-12-04 11:24:54
```

再加两条验证命令是加分项：`systemctl status time-logger.timer`（应显示 `active (waiting)`）、`systemctl list-timers time-logger.timer`（看 NEXT）。

> [!warning] 三个致命细节
> 1. timer 里不写 `ExecStart`；`WantedBy` 必须是 `timers.target`。
> 2. `enable` 成功会返回 `Created symlink .../timers.target.wants/time-logger.timer → /etc/systemd/system/time-logger.timer.`，没这行就是没生效。
> 3. 老版本 systemctl 不支持 `--now`，拆成 `systemctl enable time-logger.timer` 和 `systemctl start time-logger.timer` 两条。

### 3. 一次性任务：task_C（按分值五步）

**① 建目录 + 脚本 + 赋权（3 分）**

```bash
mkdir ~/sysC && cd ~/sysC && vi task_C.sh
```

```bash
#!/bin/bash
LOG="/root/sysC/runC.log"
date >> "$LOG"
```

```bash
chmod +x task_C.sh
```

> 返回：无输出 / 无输出

**② 单元文件（4 分）** `vi /etc/systemd/system/task_C.service`

```ini
[Unit]
Description=run taskC
After=network.target
[Service]
Type=oneshot
ExecStart=/root/sysC/task_C.sh
[Install]
WantedBy=multi-user.target
```

**③ 重载 + 开机自启 + 立即启动（3 分）**

```bash
sudo systemctl daemon-reload          # 无输出
sudo systemctl enable task_C.service  # Created symlink .../multi-user.target.wants/task_C.service → ...
sudo systemctl start task_C.service   # 无输出
```

**④ 查状态（3 分）** `sudo systemctl status task_C.service`

```text
● task_C.service - run taskC
   Loaded: loaded (/etc/systemd/system/task_C.service; enabled; vendor preset: enabled)
   Active: inactive (dead) since Wed 2026-12-09 11:14:45 CST; 3s ago
  Process: 366 ExecStart=/root/sysC/task_C.sh (code=exited, status=0/SUCCESS)
 Main PID: 366 (code=exited, status=0/SUCCESS)
Dec 09 11:14:45 ubuntu systemd[1]: Starting run taskC...
Dec 09 11:14:45 ubuntu systemd[1]: task_C.service: Deactivated successfully.
Dec 09 11:14:45 ubuntu systemd[1]: Finished run taskC.
```

再补 `sudo systemctl is-enabled task_C.service`，返回 `enabled`。

**⑤ 日志（4 分）** 路径 `/root/sysC/runC.log`，`cat /root/sysC/runC.log` 输出：

```text
Wed Dec  9 11:14:45 CST 2026
```

这里 `date` 不带格式参数，所以是上面这种默认写法；和 time-logger 题的 `2026-12-04 11:24:46` 不同，别混。oneshot 跑完显示 `inactive (dead)` 是正常的，看 `status=0/SUCCESS` 就算成功。

> [!note] 原卷/口述里的两处笔误
> `chmod+x`（少空格）、`task_C.servic`（少 e）。答题写正确形式 `chmod +x task_C.sh`、`task_C.service`，需要时在旁边注明原卷写法。

### 4. 课堂示例 timer-test：只记差异

骨架和 time-logger 完全相同（`cat <<'EOF' > 文件` 整段写入 → `daemon-reload` → 启动 → `status` / `list-timers` → 等十几秒 `cat` 日志验证），差别只在四处：名字是 `timer-test`、动作是 `echo 'Timer triggered!' >> /tmp/timer-output.txt`、间隔是 `OnBootSec=5s` + `OnUnitActiveSec=10s`、**没有 Persistent**，另外多一行 `Unit=timer-test.service`。有 `[Timer]` 就一定能照题干替换出来。

### 5. 三者对比

| 对比项 | time-logger（周期） | task_C（一次性） | timer-test（课堂） |
|---|---|---|---|
| 单元文件 | service + **timer** | 只有 service | service + timer |
| 触发时机 | 开机 1 分后 + 每 3 分 | 手动 / 开机一次 | 开机 5 秒后 + 每 10 秒 |
| 日志路径 | `/var/log/system-time-record.txt` | `/root/sysC/runC.log` | `/tmp/timer-output.txt` |
| 时间写法 | `date "+%Y-%m-%d %H:%M:%S"` | `date` 默认 | `echo` 固定串 |
| WantedBy | `timers.target` | `multi-user.target` | `timers.target` |
| 启用对象 | `enable time-logger.timer` | `enable task_C.service` | `start timer-test.timer` |
| 特殊参数 | OnBootSec / OnUnitActiveSec / Persistent | `After=network.target` | `Unit=`、无 Persistent |

### 6. 排错

| 现象 | 原因与修法 |
|---|---|
| `sudo: command not found` | 已经是 root（提示符 `#`），去掉 sudo |
| `/sysC/runC.log: No such file or directory` | systemd 里 **`$HOME` 为空**，脚本日志路径要写死 `/root/sysC/runC.log` |
| `Bad message` / `Assignment outside of section` | 单元文件有节外裸赋值或空字段，用 heredoc 整段覆盖重写 |
| `ExecStart` 写成 `/home/ubuntu/...` | root 机要用 `/root/sysC/...` 绝对路径 |
| `Permission denied` / `203/EXEC` | 脚本漏 `chmod +x`，或缺 `#!/bin/bash` |
| 一直 failed 起不来 | `systemctl reset-failed task_C.service` 再 start |
| 脚本报 `\r`（Windows 换行） | `sed -i 's/\r$//' 脚本` |

排错三板斧：`systemctl status xxx` → `journalctl -u xxx --no-pager -n 30` → `systemd-analyze verify /etc/systemd/system/xxx.service`。`journalctl` 里的 `Support: http://lists.freedesktop.org/...` 只是邮件列表链接，不用管。

## 四、考前速览

**命令行口诀**：pwd ls mkdir cd pwd；touch 建、nano/vim 写、cat 看；head 前 tail 后 wc 行 grep 找；cp 复制 mv 改名 rm 删 rmdir 删空；find 找名 chmod 三数 ls -l 验。

**systemd 口诀**：写 service 写 timer，三节字段不落空；oneshot 指绝对，timer 三参数记心中；reload - enable - start，status 见 SUCCESS 就通关；`$HOME` 靠不住，日志路径写死它；`>>` 追加别写 `>`。

**答题口诀**：命令 + 返回成对写，无输出写"无输出"，每部分先 clear，时间按自己屏幕。

考前最后过一遍：

- [ ] 五个单句题：`ls -l` / `grep -in` / `find ~ -type f -name "*.txt"` / `chmod 640` / `systemctl list-timers`
- [ ] 小测七部分的命令链，特别是 `cp ../backup/` → `mv` → `cd ../temp` → `rmdir`
- [ ] time-logger 两个文件 + 三参数 + 四条命令 + 两行日志
- [ ] task_C 五步按 3/4/3/3/4 默写，日志是 `Wed Dec ... CST 2026`
- [ ] 两个 WantedBy 别写反：timer → `timers.target`，service → `multi-user.target`
