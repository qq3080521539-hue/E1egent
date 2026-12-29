---
title: systemd 服务与定时器
aliases: [systemd, 服务与定时器, time-logger, task_C]
tags: [Linux, systemd, systemctl, 单元文件, 期末复习]
created: 2026-12-29
source: Linux课程复习笔记.md
up: "[[Linux期末复习-总览]]"
---

# systemd 服务与定时器

> [!abstract]
> 一个判据定全局：**单元文件里有 `[Timer]` 节 = 周期任务；只有 `[Service]` 节 = 一次性任务。**
> 服务由 `.service` 描述"做什么"，定时器由 `.timer` 描述"什么时候做"，timer 里**不写 ExecStart**。

## 1 三个实验一眼定位

| 实验 | 类型 | 单元文件 | 触发 | 日志路径 |
|---|---|---|---|---|
| time-logger | 周期 | `.service` + `.timer` | 开机 1 分后，之后每 3 分 | `/var/log/system-time-record.txt` |
| timer-test | 周期（课堂练手） | `.service` + `.timer` | 开机 5 秒后，之后每 10 秒 | `/tmp/timer-output.txt` |
| task_C | 一次性 | 只有 `.service` | 手动 / 开机一次 | `/root/sysC/runC.log` |

## 2 实验 A · time-logger 定时器（考试小题 · 标准格式）

### 2.1 文件 1 `/etc/systemd/system/time-logger.service`

```ini
[Unit]
Description=Log current system time to file

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'date "+%Y-%m-%d %H:%M:%S" >> /var/log/system-time-record.txt'
```

### 2.2 文件 2 `/etc/systemd/system/time-logger.timer`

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

### 2.3 三参数 ↔ 题干三条规则（必背）

| 题干说法 | 参数 |
|---|---|
| 开机 1 分钟后首次执行 | `OnBootSec=1min` |
| 每次执行完成后隔 3 分钟再触发 | `OnUnitActiveSec=3min` |
| 关机错过，开机自动补跑 | `Persistent=true` |

### 2.4 操作命令（依次写）

```bash
systemctl daemon-reload
systemctl enable --now time-logger.timer
systemctl start time-logger.service
cat /var/log/system-time-record.txt
```

输出样例：

```text
2026-12-04 11:24:46
2026-12-04 11:24:54
```

### 2.5 验证命令（加分项）

```bash
systemctl status time-logger.timer        # active (waiting)
systemctl list-timers time-logger.timer   # 看 NEXT
```

> [!warning] 三个致命细节
> 1. **timer 里不写 `ExecStart`** —— 执行什么由它对应的 `.service` 决定。
> 2. `WantedBy=timers.target` —— 定时器的开机自启挂在 `timers.target`，不是 `multi-user.target`。
> 3. `enable` 成功会返回 `Created symlink .../timers.target.wants/time-logger.timer → /etc/systemd/system/time-logger.timer.`

> [!note] 老版本 systemctl 不支持 `--now`（截图曾报错），拆成两条：
> `systemctl enable time-logger.timer` + `systemctl start time-logger.timer`。

## 3 课堂示例 · timer-test（练手用，骨架同 A）

```bash
# 1 建 service（heredoc 整段粘贴）
cat <<'EOF' > /etc/systemd/system/timer-test.service
[Unit]
Description=Timer Test Task
[Service]
Type=oneshot
ExecStart=/bin/bash -c "echo 'Timer triggered!' >> /tmp/timer-output.txt"
EOF

# 2 建 timer
cat <<'EOF' > /etc/systemd/system/timer-test.timer
[Unit]
Description=Run timer-test every 10 seconds
[Timer]
OnBootSec=5s
OnUnitActiveSec=10s
Unit=timer-test.service
[Install]
WantedBy=timers.target
EOF

# 3 检查文件
cat /etc/systemd/system/timer-test.service
cat /etc/systemd/system/timer-test.timer

# 4 重载 + 启动（每次改 .service/.timer 必须先 daemon-reload）
systemctl daemon-reload
systemctl start timer-test.timer

# 5 看状态
systemctl status timer-test.timer --no-pager     # active (waiting)
systemctl list-timers

# 6 等约 15 秒验证
cat /tmp/timer-output.txt                        # 一行或多行 Timer triggered!
```

> [!tip] 与 time-logger 的差异（骨架完全一样，按题干替换即可）
> 名字 `timer-test`、动作是 `echo`、间隔 `5s / 10s`、**没有 `Persistent`**、多一行 `Unit=`。
> 铁律：**每次新建或修改 `.service` / `.timer` 后，必须先 `daemon-reload`。**

## 4 实验 B · task_C 一次性服务（按分值五步默写）

> 分值 3 / 4 / 3 / 3 / 4。

### 4.1 建目录 + 脚本 + 赋权（3 分）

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

> 终端返回：无输出 / 无输出

### 4.2 单元文件（4 分）

```bash
vi /etc/systemd/system/task_C.service
```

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

> 终端返回：无输出

### 4.3 重载 + 开机自启 + 立即启动（3 分）

```bash
sudo systemctl daemon-reload          # 无输出
sudo systemctl enable task_C.service  # Created symlink .../multi-user.target.wants/task_C.service → /etc/systemd/system/task_C.service.
sudo systemctl start task_C.service   # 无输出
```

### 4.4 查状态（3 分）

```bash
sudo systemctl status task_C.service
```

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

```bash
sudo systemctl is-enabled task_C.service   # 返回：enabled
```

### 4.5 日志（4 分）

```text
/root/sysC/runC.log
```

```bash
cat /root/sysC/runC.log
```

```text
Wed Dec  9 11:14:45 CST 2026
```

> [!important] 两个易混点
> - 这里 `date` **不带格式参数**，所以是 `Wed Dec  9 11:14:45 CST 2026`；和 time-logger 题的 `2026-12-04 11:24:46` 不同，别混。
> - oneshot 跑完显示 `inactive (dead)` 是正常的，看 `status=0/SUCCESS` 就算成功。

> [!note] 原卷/口述里出现过两处笔误：`chmod+x`（少空格）、`task_C.servic`（少 e）。
> 答题统一写正确形式 `chmod +x task_C.sh`、`task_C.service`，需要时在旁注明原卷写法。

## 5 通用必背

### 5.1 date 的两种输出

| 写法 | 输出 |
|---|---|
| `date "+%Y-%m-%d %H:%M:%S"` | `2026-12-04 11:24:46` |
| `date`（默认） | `Wed Dec  9 11:14:45 CST 2026` |

`%Y` 年 `%m` 月 `%d` 日 `%H` 时 `%M` 分 `%S` 秒；中间的 `-` `:` 原样输出；`>>` 追加、`>` 覆盖。

> [!warning] 日志一定用 `>>`。用 `>` 每次都覆盖，`cat` 只剩最后一行。

### 5.2 单元文件骨架

| 要点 | 内容 |
|---|---|
| 三节 | `[Unit]`、`[Service]`、`[Install]`（周期任务多一个 `[Timer]`） |
| 一次性任务 | `Type=oneshot` |
| `ExecStart=` | **必须绝对路径** |
| service 开机自启 | `WantedBy=multi-user.target` |
| timer 开机自启 | `WantedBy=timers.target` |
| `enable` 成功标志 | 返回 `Created symlink ...` |

### 5.3 三实验对比表（最易混）

| 对比项 | time-logger（周期） | task_C（一次性） | timer-test（课堂） |
|---|---|---|---|
| 文件数 | service + **timer** | 只有 service | service + timer |
| 触发 | 开机 1 分 + 每 3 分 | 手动 / 开机一次 | 开机 5 秒 + 每 10 秒 |
| 日志 | `/var/log/system-time-record.txt` | `/root/sysC/runC.log` | `/tmp/timer-output.txt` |
| 时间格式 | `+%Y-%m-%d %H:%M:%S` | `date` 默认 | `echo` 固定串 |
| WantedBy | `timers.target` | `multi-user.target` | `timers.target` |
| 特殊参数 | OnBootSec / OnUnitActiveSec / **Persistent** | `After=network.target` | `Unit=`、无 Persistent |
| 启用对象 | `enable time-logger.timer` | `enable task_C.service` | `start timer-test.timer` |

## 6 排错与踩坑

| 现象 | 真实原因 / 修法 |
|---|---|
| `sudo: command not found` | 已经是 root（提示符 `#`），去掉 sudo |
| `/sysC/runC.log: No such file or directory` | systemd 里 **`$HOME` 为空**，脚本日志路径要写死 `/root/sysC/runC.log` |
| `chmod+x: command not found` | 实际应写 `chmod +x` |
| `task_C.servic` | 实际应写 `task_C.service` |
| `Bad message` / `Assignment outside of section` | 单元文件有节外裸赋值或空字段 → 用 heredoc 整段覆盖重写 |
| `ExecStart` 写成 `/home/ubuntu/...` | root 机要用 `/root/sysC/task_C.sh` |
| `Permission denied` / `203/EXEC` | 脚本漏 `chmod +x`，或缺 `#!/bin/bash` |
| 一直 failed 起不来 | `systemctl reset-failed task_C.service` 再 start |
| 脚本报 Windows 换行 `\r` | `sed -i 's/\r$//' 脚本` |
| 目录名 `_sysC` / `sysC` 混用 | 统一为 `/root/sysC` |

> [!tip] 排错三板斧
> ```bash
> systemctl status task_C.service
> journalctl -u task_C.service --no-pager -n 30
> systemd-analyze verify /etc/systemd/system/task_C.service
> ```
> `journalctl` 输出里的 `Support: http://lists.freedesktop.org/...` 只是邮件列表链接，**不用管**。

## 7 回忆卡

> [!question]- ① 怎么一眼判断周期任务还是一次性任务？
> 看有没有 `[Timer]` 节：有 = 周期（service + timer 两份文件）；只有 `[Service]` = 一次性。

> [!question]- ② timer 里为什么没有 `ExecStart`？
> 定时器只负责"何时触发"，执行内容由它同名（或 `Unit=` 指定）的 `.service` 承担。

> [!question]- ③ 题干说"关机错过、开机补跑"，写哪个参数？
> `Persistent=true`。

> [!question]- ④ 改完 `.timer` 为什么必须先 `daemon-reload`？
> systemd 缓存了已加载的单元配置，不重载就按旧配置运行。

> [!question]- ⑤ timer 的 `enable` 成功长什么样？
> `Created symlink .../timers.target.wants/xxx.timer → /etc/systemd/system/xxx.timer.`

> [!question]- ⑥ 一次性服务状态显示 `inactive (dead)` 是失败吗？
> 不是。`Type=oneshot` 跑完即退出，看 `status=0/SUCCESS` 与 `Finished ...` 即为成功。

---

[[Linux期末复习-总览]] · [[Linux命令行基础]] · [[Linux期末速查]]
