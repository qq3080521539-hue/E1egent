---
title: 药片与 PCB 检测算法词条笔记
aliases: [检测算法词条, detect_pill, detect_pcb]
tags: [数字图像处理, OpenCV, 算法, 词条]
created: 2026-12-16
source: main.py / DefectDetector
up: "[[缺陷检测系统-总览]]"
---

# 药片与 PCB 检测算法词条笔记

> [!abstract]
> 只记**判定知识**：判定原理、公式（判定用法）、中间量含义、数据结构字段、参数与成立条件。算子本身见 [[OpenCV图像处理词条笔记]]。

## 1 判定原理总览

| | 药片检测 | PCB 漏焊检测 |
|---|---|---|
| 本质 | 单图内找**形状异常** | 两图**模板比对 / 差分检测** |
| 物理依据 | 完整药片近圆且面积一致；破片/半片不再圆或面积减半 | 焊锡亮且低饱和；绿油基板偏暗且高饱和 |
| 分离难题 | 药片粘连 → 距离变换 + 分水岭 | 分辨率不一致 → 统一尺寸 |
| 判据 | 圆形度 + 面积比双阈值 | 金属感退化量 + 焊点区域限定 + 面积下限 |

**规则式判定**：全部是人工设定阈值，不含训练、不含分类器。

## 2 核心判定公式

### 圆形度（用于判定形状）
```python
circularity = 4 * np.pi * area / (perimeter ** 2)
```
几何定义见 [[OpenCV图像处理词条笔记#9 轮廓与几何量]]。**判定阈值**：默认 `0.75`，圆=1，半片/碎块 <0.75 被拦。

### 面积比（用于判定大小）
```python
full_area = max(obj["area"] for obj in objects)   # 当前图最大片
ratio = obj["area"] / full_area                    # 完整片≈1，半片≈0.5
```
拿最大片作参照 → 免相机标定、自适应图像尺度。**判定阈值**：默认 `0.75`。

### 判定条件（必须同时满足）
```python
obj["ok"] = obj["ratio"] >= area_th and obj["circularity"] >= circ_th
```
`ratio` 拦半片（≈0.5），`circularity` 拦缺口与变形；整批有 1 片 BAD 即 `NG`。

### 金属感与退化量（PCB 核心判据）
```python
金属感 = 灰度 + 0.6 * (255 - 饱和度)
diff   = 金属感(模板) - 金属感(测试)
diff   = np.maximum(diff, 0)
```

| 位置 | 灰度 | 饱和度 | 金属感 |
|---|---|---|---|
| 正常焊锡（亮、灰白金属） | 高 | 低 | **高** |
| 漏焊处露出的绿油基板 | 偏暗 | **高** | **低** |

`diff` = **金属感退化程度**，正值越大表示"原本该有焊锡、现在没了"；`0.6` 是人工权重；`np.maximum(...,0)` 把"测试图更亮更金属"处归零（不算缺陷）。

### 相对阈值
`core = dist >= dist.max() * ratio` —— 用相对量而非固定像素数，换不同尺寸图像仍自适应。

## 3 中间量词条

| 变量 | 定义 | 关键点 |
|---|---|---|
| `mask` | HSV `inRange` + 开闭运算后的二值掩膜 | 白 = 药片；`countNonZero==0` 即分割失败 |
| `dist` | `distanceTransform` 结果 | 白像素到最近黑像素的距离；中心=山峰、粘连=山谷 |
| `core` | `dist >= max*ratio` 的核心区 | 每片留一小块，作分水岭种子来源 |
| `markers` | `np.int32` 标记图 | `0` 未知、`1` 背景、`≥2` 种子（详见 OpenCV 笔记） |
| `ws` | `watershed` 返回 | `-1` = 分水岭边界线；`np.unique(ws)` 需跳过 `<=1` |
| `region` | `np.where(ws==label, mask, 0)` | 按编号剪出单片 |
| `objects` | 每片几何量字典 | `contour/area/circularity/bbox/center` + 后补 `ratio/ok` |
| `diff` | 金属感退化图（float32） | 非负 |
| `board` | `(模板S>35)` → 15×15 闭运算 → 9×9 腐蚀 | 圈出板内范围，避开板边缘 |
| `expected` | `rs<170 & rg>70 & board>0` | 模板中"亮的低饱和焊锡"像素 = 该查的位置 |
| `raw` | `diff>=diff_th & expected>0` | 初步漏焊二值图 |
| `binary` | `raw` 经开 + 大核闭（2 遍） | 去噪并连成完整焊点 |
| `defects` | 轮廓面积 ≥ `min_area` 的候选 | 按 `(y, x)` 排序 |

> [!note] `expected` 是抑制误报的核心
> 只在"模板里本来是焊锡、且位于板内"的像素上检查变化，背景、板外、丝印一概不理。用的是**模板**统计量 `rs / rg`，不是测试图的。

## 4 结果数据结构

接口契约见 [[缺陷检测系统-总览#2 接口契约：四件套]]。

### `inter` 三键（固定）
`binary` / `distance` / `contour`。`_show_result()` 遍历 `[(view, key), ...]`，其中 `"result"` 键**不在 `inter` 里**，结果图单独提供。

> [!warning] PCB 的 `inter["distance"]` 装的是 `diff` 热图，不是距离变换。界面用 `setTabText` 把页名改为"差分二值图 / 差分热图 / 候选轮廓"，靠统一键名 + 动态标题实现一套界面服务两种任务。

### `stats` 字段（两种任务不同）

| 任务 | 字段 | 判定取值 |
|---|---|---|
| 药片 | `ok_count` `bad_count` `total` `details` | `verdict`: `OK` / `NG` |
| PCB | `missing_count` `details` | `verdict`: `PASS` / `NG` |

`details` 被拼成报告"详情"列：药片 `#1.OK 面积… 圆形度… 面积比…`；PCB `#1 @(x,y) w×h`，无漏焊时 `"未发现漏焊"`。

### 可视化约定
- BGR 绿 `(0,200,0)` = OK，红 `(0,0,230)` = BAD，红框 `(0,0,255)` = MISSING。
- 标签位置用 `cv2.moments` 算的重心（药片）/ `max(50, x+w/2), max(22, y-20)`（PCB，防越界）。
- JET 伪彩：药片红 = 中心山峰；PCB 红 = 退化大。

## 5 参数词条

参数键名界面与算法一字不差（接口约定见总览）。

| 键 | 默认 | 界面范围 | 算法兜底 |
|---|---|---|---|
| `morph_kernel` | 药片 5 / PCB 3 | 1~21，步长 2 | `_odd()` 夹 1~31 取奇数 |
| `foreground_ratio` | 0.30 | 0.05~0.95 | `float()` |
| `circularity_thresh` | 0.75 | 0.30~0.99 | `float()` |
| `area_ratio_thresh` | 0.75 | 0.30~1.00 | `float()` |
| `diff_thresh` | 30 | 5~200 | `int()` |
| `min_area`（药片） | 3000 | 100~500000 | `max(100, …)` |
| `min_area`（PCB） | 120 | 10~5000 | `max(10, …)` |

| 现象 | 调整方向 |
|---|---|
| 粘连药片没分开 / 一片被拆成几片 | 调小 / 调大 `foreground_ratio` |
| 碎渣被当药片 / 小药片被丢 | 调大 / 调小 `min_area` |
| 好片被判 BAD | 调小 `circularity_thresh` |
| 漏焊检不出 / 误报太多 | 调小 / 调大 `diff_thresh` |

## 6 成立条件与局限

> [!note]
> - 两任务对**光照、拍摄角度**敏感。
> - 药片分割依赖**固定 HSV 区间**（`H 5~35, S≥25, V≥80`），换颜色药片需改阈值。
> - PCB 只统一分辨率，**未做旋转/平移配准**；板子偏移会误检。前提：两图是同一块板同一位置。
> - 判定是**规则式阈值**，不是学习式。

| 局限 | 改进方向 |
|---|---|
| PCB 未配准 | ORB 特征匹配 + 透视变换先对齐 |
| 固定 HSV 区间 | 颜色采样 / 自适应阈值 |
| 规则式判定 | 传统特征 + 分类器，或轻量 CNN |
| 参数靠手调 | 标注样本上做阈值搜索 |

---

## 易错清单

> [!warning]
> 1. `inter["distance"]` 在 PCB 里是 `diff` 热图；`"result"` 不在 `inter` 里。
> 2. `ok` 是双条件 `and`，只满足圆形度不够。
> 3. `full_area` 是当前图最大片，非预先标定值。
> 4. `np.unique(ws)` 跳过 `<=1`：`1` 是背景、`-1` 是边界。
> 5. `np.maximum(diff, 0)` 不能省，否则负差值干扰。
> 6. `expected` 用模板统计量 `rs / rg`，不是测试图的。
> 7. `board` 用 `np.ones((15,15))` 方形核闭运算 + `9×9` 腐蚀，与 `open_k` 椭圆核不是一套。
> 8. PCB 的 `result` 基于**缩放后**的测试图副本。
> 9. `(self._odd(k*2+1),) * 2` 是元组乘法，需逗号。
> 10. `stats["verdict"]` 取值不同：药片 `OK`/`NG`，PCB `PASS`/`NG`。
> 11. `params` 键名界面与算法一字不差。

## 词条命令回忆卡

> [!question]- 判定 OK 的条件
> `ratio >= area_th and circularity >= circ_th`（默认均 0.75）；圆形度公式 `4πA/P²`（定义见 OpenCV 笔记）。

> [!question]- 面积比参照物及其好处
> `max(obj["area"])` 当前图最大片；免标定、自适应尺度；半片≈0.5。

> [!question]- 金属感公式与 diff 含义
> `灰度 + 0.6*(255-饱和度)`；`模板 - 测试` = 退化程度，再 `np.maximum(diff,0)`。

> [!question]- board / expected / raw 三级限定
> `board=(S>35)`→闭运算补洞→腐蚀缩边；`expected=rs<170 & rg>70 & board>0`；`raw=diff>=diff_th & expected>0`。

> [!question]- markers 四种值 / ws 边界
> `0` 未知、`1` 背景、`≥2` 种子、`-1` 分水岭边界；dtype 须 `np.int32`（详见 OpenCV 笔记）。

> [!question]- inter 三键与 PCB 差异
> `binary`/`distance`/`contour`；PCB 的 `distance` 装 `diff` 热图，界面改页名为"差分热图"。

> [!question]- 两种 stats 字段
> 药片 `ok_count/bad_count/total/details/verdict(OK|NG)`；PCB `missing_count/details/verdict(PASS|NG)`。

> [!question]- PCB 的前提假设
> 同一块板同一位置；只统一分辨率，未做旋转/平移配准。

[[缺陷检测系统-总览]] · [[OpenCV图像处理词条笔记]] · [[PyQt5界面词条笔记]]