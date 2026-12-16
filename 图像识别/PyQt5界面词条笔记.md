---
title: PyQt5 界面词条笔记
aliases: [PyQt5词条, 界面词条, ui_layout]
tags: [PyQt5, Python, GUI, 词条]
created: 2026-12-16
source: ui_layout.py
up: "[[缺陷检测系统-总览]]"
---

# PyQt5 界面词条笔记

> [!abstract]
> 概念、控件/API 词条、机制与易错点。算子细节见 [[OpenCV图像处理词条笔记]]，算法公式见 [[药片与PCB检测算法词条笔记]]，接口契约见 [[缺陷检测系统-总览]]。

## 1 三个基础概念

| 词 | 含义 | 例 |
|---|---|---|
| 控件 Widget | 可视元素 | `QPushButton` `QComboBox` `QLabel` `QTextEdit` |
| 布局 Layout | 管理位置与尺寸 | `QVBoxLayout` 竖排、`QHBoxLayout` 横排、`QFormLayout` 两列表单 |
| 信号与槽 | 事件 → 自动调用函数 | `btn_run.clicked.connect(self.run_detection)` |

**事件循环**：`QApplication`（一个进程只能有一个）+ `app.exec_()` 等待并分发事件；不用自己写鼠标监听循环。`setAttribute(Qt.AA_EnableHighDpiScaling, True)` 用于高分屏，老版本 Qt 无此属性故用 `try/except`。

`QMainWindow` 自带 `menuBar()` / `addToolBar()` / `statusBar()` / `setCentralWidget()`。

## 2 布局与容器词条

| 类 | 关键属性 |
|---|---|
| `QSplitter` | 可拖动分隔条；`setSizes([340,1000])`、`setStretchFactor(1,1)` |
| `QScrollArea` | 超高可滚动；`setWidgetResizable(True)`、`setFrameShape(QFrame.NoFrame)`、宽 315~360 |
| `QVBoxLayout` | `setAlignment(Qt.AlignTop)` |
| `QFormLayout` | `addRow(text, box)` |
| `QTabWidget` | `addTab` / `setCurrentIndex` / `setCurrentWidget` / `setTabText` / `count()` |
| `QSizePolicy.Expanding` | 尽量撑满可用空间；配合 `setMinimumSize(420,280)` |

## 3 控件词条

| 控件 | 关键 API |
|---|---|
| `QComboBox` | `addItems([...])`、`currentText()`、`currentTextChanged` |
| `QGroupBox` | `setTitle()`；可容纳自己的 `QVBoxLayout` |
| `QPushButton` | `setObjectName()`、`clicked`、`setEnabled()` |
| `QLabel` | `setText()`、`setWordWrap(True)`、`clear()` |
| `QSpinBox` | `setRange` `setValue` `setSingleStep` `value`（整数） |
| `QDoubleSpinBox` | 同上 + `setDecimals(decimals)`（小数） |
| `QTextEdit` | `setReadOnly(True)`、`append()` |
| `QTableWidget` | `setRowCount` `insertRow` `setItem` `scrollToBottom` `setHorizontalHeaderLabels` |
| `QHeaderView` | `ResizeToContents`、`Stretch`（详情列撑满剩余空间） |
| `QAbstractItemView` | `NoEditTriggers`、`SelectRows` |
| `QAction` | `setShortcut`、`triggered`、`setVisible`、`setEnabled` |

> [!note] 常量化
> `TASK_PILL` / `TASK_PCB` 既作下拉框选项又作分支判据；`IMAGE_FILTER` 统一文件对话框过滤器 —— 避免散落中文字符串。

## 4 QAction / 菜单 / 工具栏

```python
act = QAction(text, self)
act.setShortcut("F5")
act.triggered.connect(slot)
```
**QAction = 可复用动作**，同一对象可同时进菜单和工具栏，`setToolButtonStyle(Qt.ToolButtonTextOnly)` 让工具栏显示文字。菜单分隔线用 `addSeparator()`，直接动作可 `menu.addAction("文字", lambda: ...)`。

快捷键对照：`Ctrl+O` 检测图、`Ctrl+T` 模板图、`Ctrl+B` 批量、`F5` 检测、`Ctrl+S` 导出图、`Ctrl+E` 导出 CSV、`Ctrl+Q` 退出、`F1` 帮助。

标签页循环：`tabs.setCurrentIndex((currentIndex()+1) % tabs.count())`。

## 5 信号槽机制

| 信号 | 触发条件 |
|---|---|
| `clicked` | 按钮点击 |
| `triggered` | QAction（含快捷键） |
| `currentTextChanged` | 下拉框文字变化 |
| `resizeEvent` | 控件尺寸变化（需**重写**，并先 `super().resizeEvent(event)`） |

`connect` 可接普通函数或 `lambda`（用于带参槽，如 `lambda: self._open("image")`）。

## 6 ImageView 机制（`QLabel` 子类）

```python
rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)     # 灰度图走 COLOR_GRAY2RGB
qimg = QImage(rgb.data, w, h, rgb.strides[0], QImage.Format_RGB888).copy()
self._pixmap = QPixmap.fromImage(qimg)
self.setPixmap(self._pixmap.scaled(
    QSize(max(50, self.width()-8), max(50, self.height()-8)),
    Qt.KeepAspectRatio, Qt.SmoothTransformation))
```

| 知识点 | 说明 |
|---|---|
| BGR vs RGB | `QImage.Format_RGB888` 需 RGB，缺转换则红蓝互换 |
| `rgb.strides[0]` | 每行字节数，Qt 靠它正确换行 |
| `.copy()` | QImage 默认借用 numpy 内存，数组可能被回收 → 必须独立拷贝 |
| `QPixmap` | Qt 用于屏幕绘制的对象 |
| `Qt.KeepAspectRatio` / `SmoothTransformation` | 等比不变形 / 平滑插值 |
| `_placeholder` / `_pixmap` | 占位文字与当前图像，`clear_image()` 恢复占位 |

## 7 QSS 与参数控件

语法接近 CSS；`#runButton` 按 `objectName` 选中单个控件（对应 `btn_run.setObjectName("runButton")`）。常用：`:hover`、`::title`（QGroupBox）、`QTabBar::tab`。

**布局清理**：`_clear_layout()` 用 `layout.takeAt(0)` 逐个取出，`item.widget().deleteLater()` 删除控件，嵌套布局需递归 —— Qt 不会自动释放所有权。

**参数框**：`decimals` 决定用 `QDoubleSpinBox` 还是 `QSpinBox`；`setToolTip` 提供悬停提示；`_collect_params()` 把 `.value()` 打包成字典，键名与算法 `params.get()` 完全一致（接口约定见总览）。

## 8 文件对话框 API

| 方法 | 返回 |
|---|---|
| `QFileDialog.getOpenFileName` | 单个路径 |
| `QFileDialog.getOpenFileNames` | 路径列表 |
| `QFileDialog.getExistingDirectory` | 目录 |
| `QFileDialog.getSaveFileName` | 保存路径 |

辅助：`os.path.basename` 短文件名、`os.path.dirname` 默认目录、`os.path.expanduser("~")` 默认保存位置、`os.path.splitext` 补扩展名。
消息框：`QMessageBox.warning` / `information` / `critical`。

## 9 报告与编码知识

- 表格 7 列：`文件名 / 任务 / 判定 / 数量说明 / 详情 / 耗时(ms) / 时间`；`NoEditTriggers` + `SelectRows`，第 4 列 `Stretch`。
- 报告行字典字段：`file / task / verdict / count / detail / elapsed_ms / time`。
- `csv.writer(file)` + `writerow`；文件名带时间戳防覆盖。

| 写法 | 原因 |
|---|---|
| `encoding="utf-8-sig"` | 带 BOM，Excel 打开中文不乱码 |
| `newline=""` | 防 Windows 上写出空行 |
| 自动补 `.csv` | 用户漏写扩展名 |

## 10 计时、光标与异常分层

```python
start = time.perf_counter(); (time.perf_counter()-start)*1000     # 毫秒
time.strftime("%H:%M:%S")                                        # 日志前缀
datetime.now().strftime("%Y-%m-%d %H:%M:%S")                     # 报告时间戳
```

| 机制 | 知识点 |
|---|---|
| `setOverrideCursor(Qt.WaitCursor)` / `restoreOverrideCursor()` | 耗时操作的等待光标，必须在 `finally` 恢复 |
| `QApplication.processEvents()` | 长循环中让界面继续刷新，避免"假死" |
| `setEnabled(False)` | 跑批期间禁用面板防重复触发，`finally` 恢复 |
| `finally` | 无论成败都恢复光标 / 面板状态 |
| 异常分层 | 算法 `raise ValueError` → 界面 `except` 接住 → `log()` + `QMessageBox.critical`；缺文件用 `warning` |

`log(text)` = `[HH:MM:SS]` 追加日志框 + `statusBar().showMessage(text, 4000)`（4 秒）。

---

## 易错清单

> [!warning]
> 1. `QImage` 要 RGB：`COLOR_BGR2RGB`；灰度图 `COLOR_GRAY2RGB`。
> 2. `.copy()` 不能省，否则 numpy 内存被回收导致花屏。
> 3. `"result"` 键不在 `inter` 里，`_show_result` 单独取 `result`。
> 4. `_clear_layout` 需 `deleteLater()` 并递归处理嵌套布局。
> 5. `decimals` 决定 SpinBox 类型；小数位别填 0。
> 6. `params` 键名与算法 `params.get` 一致（接口约定见总览）。
> 7. `QApplication` 只能有一个，`exec_()` 进事件循环。
> 8. `finally` 恢复光标 / `setEnabled(True)`，否则界面卡在禁用态。
> 9. `processEvents()` 在长循环不可省。
> 10. CSV 用 `utf-8-sig` + `newline=""`。
> 11. `setObjectName` 与 QSS `#runButton` 配对。
> 12. 切任务会清路径；换文件会清旧结果（状态失效）。
> 13. `stats["verdict"]` 两种任务取值不同（药片 `OK`/`NG`，PCB `PASS`/`NG`）。

## 词条命令回忆卡

> [!question]- 信号槽绑定 / QAction
> `widget.signal.connect(slot)`；`QAction(text,self)` + `setShortcut` + `triggered.connect`。

> [!question]- numpy → Qt 显示
> `COLOR_BGR2RGB` → `QImage(rgb.data,w,h,rgb.strides[0],QImage.Format_RGB888).copy()` → `QPixmap.fromImage` → `scaled(..., Qt.KeepAspectRatio, Qt.SmoothTransformation)`。

> [!question]- 四个文件对话框方法
> `getOpenFileName` / `getOpenFileNames` / `getExistingDirectory` / `getSaveFileName`。

> [!question]- 长任务不假死
> `QApplication.processEvents()` + `setOverrideCursor(Qt.WaitCursor)` + `finally` 恢复。

> [!question]- CSV 不乱码
> `open(path,"w",newline="",encoding="utf-8-sig")` + `csv.writer`。

> [!question]- 报告行字段
> `file/task/verdict/count/detail/elapsed_ms/time`。

> [!question]- QSS 选中单个控件
> `setObjectName("runButton")` + `QPushButton#runButton { … }`。

> [!question]- 界面与算法的汇合处
> `_detect(path)` 是唯一调用点；能力由构造参数注入（依赖注入）。

[[缺陷检测系统-总览]] · [[OpenCV图像处理词条笔记]] · [[药片与PCB检测算法词条笔记]]