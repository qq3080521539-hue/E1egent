---
title: Linux 期末速查
aliases: [Linux速查, 考前速览]
tags: [Linux, systemd, 速查, 期末复习]
created: 2026-12-29
source: Linux课程复习笔记.md
up: "[[Linux期末复习-总览]]"
---

# Linux 期末速查

> [!abstract]
> 考前最后翻的一页：口诀 + 命令速查 + 三实验对照 + 答题模板。详细讲解在 [[Linux命令行基础]] 与 [[systemd服务与定时器]]。

## 1 总口诀

> [!important] 命令行
> pwd ls mkdir cd pwd；touch 建、nano/vim 写、cat 看；head 前 tail 后 wc 行 grep 找；cp 复制 mv 改名 rm 删 rmdir 删空；find 找名 chmod 三数 ls -l 验。

> [!important] systemd
> 写 service 写 timer，三节字段不落空；oneshot 指绝对，timer 三参数记心中；reload - enable - start，status 见 SUCCESS 就通关；`$HOME` 靠不住，日志路径写死它；`>>` 追加别写 `>`。

> [!important] 答题
> 命令 + 返回成对写，无输出写"无输出"，每部分先 clear，时间按自己屏幕。

## 2 考前 5 分钟清单

1. `ls -l` / `grep -in` / `find ~ -type f -name "*.txt"` / `chmod 640` / `systemctl list-timers`
2. 小测 7 部分命令链走一遍，重点 `cp ../backup/` → `mv` → `cd ../temp` → `rmdir`
3. time-logger 两个文件 + 三参数 + 4 条命令 + 两行日志
4. task_C 五步按分值默（命令写正确形式 `chmod +x`、`task_C.service`；日志是 `Wed Dec ... CST 2026`）
5. 两个 WantedBy 别写反：timer → `timers.target`，service → `multi-user.target`

## 3 命令速查表

| 需求 | 命令 | 关键参数 |
|---|---|---|
| 当前路径 / 进目录 | `pwd` / `cd` | `cd ..` 上一级，`cd ~` 回主目录 |
| 列目录 | `ls` / `ls -l` | `-l` 长格式，`-a` 含隐藏 |
| 建目录 | `mkdir` | 一次多个：`mkdir notes backup temp` |
| 建空文件 | `touch` | `touch a.txt b.txt` |
| 看全文 | `cat` | 可同时看多个文件 |
| 看前几行 / 后几行 | `head -n 2` / `tail -n 1` | 等价 `head -2` / `tail -1` |
| 统计行数 | `wc -l` | 返回「行数 文件名」 |
| 按内容找行 | `grep` | `-i` 忽略大小写，`-n` 行号 |
| 按名字找文件 | `find ~ -type f -name "*.txt"` | `-type f` 只要普通文件 |
| 复制 / 移动改名 | `cp` / `mv` | 目标带 `/` 表示目录 |
| 删文件 / 删空目录 | `rm` / `rmdir` | `rm -r` 可删非空目录 |
| 改权限 | `chmod 640` | r=4 w=2 x=1 相加 |
| 看定时器 | `systemctl list-timers` | `NEXT` = 下次触发，`--all` 含未激活 |
| 看服务状态 | `systemctl status xxx` | 加载/启用/运行状态 |
| 重载单元 | `systemctl daemon-reload` | 改 `.service`/`.timer` 后必做 |
| 开机自启 / 立即启用 | `systemctl enable` / `enable --now` | 成功返回 `Created symlink` |

## 4 三个实验速记

| 实验 | 单元文件 | 核心参数 | 日志与时间格式 |
|---|---|---|---|
| time-logger | `.service` + `.timer` | `OnBootSec=1min`、`OnUnitActiveSec=3min`、`Persistent=true` | `/var/log/system-time-record.txt`，`date "+%Y-%m-%d %H:%M:%S"` |
| timer-test | `.service` + `.timer` | `OnBootSec=5s`、`OnUnitActiveSec=10s`、`Unit=`、无 Persistent | `/tmp/timer-output.txt`，`echo` 固定串 |
| task_C | 只有 `.service` | `Type=oneshot`、`After=network.target`、`ExecStart=/root/sysC/task_C.sh` | `/root/sysC/runC.log`，`date` 默认 |

> [!tip] 一句话区分
> 有 `[Timer]` = 周期；只有 `[Service]` = 一次性。

## 5 答题模板

```text
$ 命令
终端返回内容
```

> [!note] 格式要点
> - 一条命令一行 `$`，返回另起一行；**无返回写「无输出」**。
> - 目录类题目先写 `clear`（截图要求能看到上方命令时尤其必要）。
> - 涉及路径的结果（`pwd`、`ls -l`）按自己机器的真实用户名与大小写，不抄样例。
> - 报错题：写命令 + 报错原文 + 一句原因，比只写"出错了"得分高。

---

[[Linux期末复习-总览]] · [[Linux命令行基础]] · [[systemd服务与定时器]]
