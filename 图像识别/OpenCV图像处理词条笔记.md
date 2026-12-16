---
title: OpenCV 图像处理词条笔记
aliases: [OpenCV词条, 图像处理词条]
tags: [数字图像处理, OpenCV, numpy, 词条]
created: 2026-12-16
source: main.py
up: "[[缺陷检测系统-总览]]"
---

# OpenCV 图像处理词条笔记

> [!abstract]
> 每条 = 是什么 → 关键写法 → 易错。算子在算法中的具体用法见 [[药片与PCB检测算法词条笔记]]。

## 1 图像即矩阵

彩色图 `ndarray` 形状 `(高, 宽, 3)`，通道 **BGR**，`uint8` 0~255；灰度图 `(高, 宽)`。
`img.shape[:2]` = `(高, 宽)`，坐标却是 `(x, y)` = `(列, 行)`；`rgb.strides[0]` 是每行字节数。

> [!warning] `shape[1]` 是宽、`shape[0]` 是高；`cv2.resize` 第二参却是 `(宽, 高)`，顺序相反。

## 2 中文路径读写

OpenCV（C++）在 Windows 遇中文路径常读失败 → 让 numpy 碰路径，OpenCV 只编解码。

```python
cv_imread:  data = np.fromfile(path, dtype=np.uint8); cv2.imdecode(data, cv2.IMREAD_COLOR)
cv_imwrite: ok, buf = cv2.imencode(ext, image, params); buf.tofile(path)
```

| 细节 | 说明 |
|---|---|
| `IMREAD_COLOR` | 强制三通道；失败返回 `None` |
| `IMWRITE_JPEG_QUALITY 95` | jpg 有损质量 0~100；png/bmp 无损，`params=[]` |
| 扩展名白名单 | `.jpg/.jpeg/.png/.bmp/.tif/.tiff`，无扩展名默认 `.jpg` |

## 3 颜色空间

```python
cv2.cvtColor(img, cv2.COLOR_BGR2HSV / COLOR_BGR2RGB / COLOR_BGR2GRAY)
ref_sat = ref_hsv[:, :, 1].astype(np.float32)      # 下标 1 = S 通道
```

| HSV | 含义 | 范围 |
|---|---|---|
| H | 色相 | **0~179**（非 0~360） |
| S | 饱和度（鲜艳度） | 0~255 |
| V | 亮度 | 0~255 |

RGB 受光照影响大；HSV 把"颜色种类/鲜艳度/亮度"拆开更稳。灰黑噪声 S 低，被 `S≥25` 挡掉。金属焊锡 S 低、绿油阻焊层 S 高 —— PCB 检测的物理依据。

> [!warning] Qt 的 `QImage.Format_RGB888` 要 RGB，缺 `COLOR_BGR2RGB` 会红蓝互换。

## 4 inRange 与掩膜

```python
mask = cv2.inRange(hsv, np.array([5, 25, 80]), np.array([35, 255, 255]))
cv2.countNonZero(mask) == 0                        # 分割失败自检
```

区间内置 255（白），否则 0；保留 `H 5~35`（黄橙）、`S≥25`、`V≥80`。**掩膜 = 二值图**，白 = 关心区域。

## 5 结构元素与形态学

```python
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (k, k))
cv2.morphologyEx(mask, cv2.MORPH_OPEN / cv2.MORPH_CLOSE, kernel, iterations=1/2)
```

| 运算 | 组合 | 效果 |
|---|---|---|
| 腐蚀 / 膨胀 | — | 白区缩小 / 扩大一圈 |
| **开** `MORPH_OPEN` | 先腐蚀后膨胀 | 去孤立噪点、细毛刺 |
| **闭** `MORPH_CLOSE` | 先膨胀后腐蚀 | 填内部小洞、连细缝 |

核 = 形态学"刷子"，须奇数（明确中心）；椭圆核贴合药片/焊点。`_odd()` 夹 1~31 并把偶数 `+1`。

## 6 模糊、缩放、dtype

```python
cv2.GaussianBlur(ref_gray, (0, 0), 2)              # (0,0)=核由 sigma 推导
cv2.resize(test, (ref.shape[1], ref.shape[0]), interpolation=cv2.INTER_AREA)
```

- sigma=2 轻模糊，削 JPEG 噪声与缩放毛刺；`INTER_AREA` 缩小不易出锯齿。
- **差分前必转 `float32`**：`uint8` 相减会溢出回绕（`10-20 → 246`）。
- 显示前 `.astype(np.uint8)`：`applyColorMap` / `QImage` 不吃浮点图。

## 7 距离变换

```python
dist = cv2.distanceTransform(mask, cv2.DIST_L2, 5)
core = (dist >= dist.max() * ratio).astype(np.uint8) * 255
```

每个白像素到**最近黑像素**的距离：药片中心最大（山峰）、粘连细脖最小（山谷）→ 把"粘成一团"变成"地形图找山峰"。`DIST_L2` 欧氏距离，`5` 掩膜尺寸。

**相对阈值** `dist.max()*ratio` 自适应图像尺度；`ratio` 小 → 核心多、易过分割；大 → 粘连分不开（欠分割）。

> [!warning] `core` 要 `*255` 成 0/255 才能喂给 `connectedComponentsWithStats`。

## 8 连通域与分水岭

```python
n, seeds, seed_stats, _ = cv2.connectedComponentsWithStats(core, 8)
markers = np.zeros(mask.shape, np.int32)
markers[mask == 0] = 1                 # 背景
markers[seeds == i] = count + 2        # 种子
ws = cv2.watershed(img, markers)
```

`8` = 8 连通；面积取 `seed_stats[i, cv2.CC_STAT_AREA]`；从 `i=1` 遍历（0 是背景）。分水岭 = 从种子灌水，水相遇处筑坝，坝线即边界（返回 `-1`）。

| `markers` 值 | 含义 |
|---|---|
| `0` / `1` | 未知待分配 / 确定背景 |
| `≥2` / `-1` | 各物体种子 / 分水岭边界 |

> [!warning] dtype 必须 `np.int32`；`np.unique(ws)` 要跳过 `<=1`，否则背景/边界被当药片。

## 9 轮廓与几何量

```python
contours, _ = cv2.findContours(region, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
region = np.where(ws == label, mask, 0).astype(np.uint8)   # 按编号剪出单片
```

| API | 作用 |
|---|---|
| `RETR_EXTERNAL` / `CHAIN_APPROX_SIMPLE` | 只取最外圈 / 压缩直线冗余点 |
| `cv2.contourArea` / `cv2.arcLength(cnt, True)` | 面积 A / 周长 P（`True`=闭合） |
| `cv2.boundingRect` | `(x, y, w, h)` |
| `cv2.moments` | `m00`=面积，`m10/m00`、`m01/m00`=重心 |

**圆形度** `4πA/P²`：等周不等式（周长一定圆面积最大），圆取 `1`，细长/缺角 <1。具体如何用它做判定 → [[药片与PCB检测算法词条笔记]]。

## 10 归一化、伪彩色、绘图

```python
normal = cv2.normalize(dist, None, 0, 255, cv2.NORM_MINMAX).astype(np.uint8)
heat = cv2.applyColorMap(normal, cv2.COLORMAP_JET)          # 蓝→青→黄→红
```
- 药片：红=中心山峰；PCB：红=金属感退化大。

`_badge()` 标签：`getTextSize` 先算框 → `cv2.rectangle(..., -1)` 填充 → `putText` 起点是**文字左下角**（y 加 `th`）；`max(0, min(...))` 防越界。
`_summary()` 统计条：`addWeighted(overlay, 0.8, img, 0.2, 0, img)` 末参写回原图，故无需 `return`。
`cv2.cvtColor(mask, cv2.COLOR_GRAY2BGR)` 把单通道转三通道供统一显示；`drawContours(..., -1, ...)` 画全部轮廓。

**numpy 辅助**：`np.where` 条件选择、`np.unique` 取编号、`np.maximum(diff,0)` 截断负值、`.astype(np.uint8)*255` 转二值、`sort(key=lambda o:(center[1],center[0]))` 先上下后左右。

---

## 易错清单

> [!warning]
> 1. BGR ≠ RGB；进 Qt 前 `COLOR_BGR2RGB`。
> 2. `shape[:2]=(高,宽)` vs `resize(...,(宽,高))`。
> 3. `uint8` 相减溢出回绕 → 先 `float32`。
> 4. `markers` 须 `np.int32`；`0/1/≥2/-1` 含义不能混。
> 5. 核心图 `*255`；遍历 `np.unique(ws)` 跳过 `<=1`。
> 6. `putText` 起点是文字左下角；`rectangle` 线宽 `-1` = 填充。
> 7. 开去噪点、闭补洞，别反；核要奇数。
> 8. 伪彩色前 `astype(np.uint8)`；H 范围 0~179。
> 9. `_summary` 用 `addWeighted` 末参写回 `img`。
> 10. `ratio` 小 → 过分割；大 → 欠分割。

## 词条命令回忆卡

> [!question]- 中文路径读写
> `np.fromfile → cv2.imdecode(data, cv2.IMREAD_COLOR)`；`cv2.imencode(ext, image, params) → buf.tofile(path)`

> [!question]- HSV 分割 / 距离变换核心
> `cv2.inRange(hsv, [5,25,80], [35,255,255])`；`core = (dist >= dist.max()*ratio).astype(np.uint8)*255`

> [!question]- markers 四种值
> `0` 未知、`1` 背景、`≥2` 种子、`-1` 边界；dtype `np.int32`。

> [!question]- 圆形度 / 重心
> `4πA/P²`（等周不等式，圆=1）；`m=cv2.moments(cnt)`，`cx=m["m10"]/m["m00"]`。

> [!question]- 伪彩色热图
> `cv2.applyColorMap(cv2.normalize(d,None,0,255,cv2.NORM_MINMAX).astype(np.uint8), cv2.COLORMAP_JET)`

> [!question]- 形态学四运算
> 腐蚀=白区缩小；膨胀=扩大；`MORPH_OPEN` 去噪；`MORPH_CLOSE` 补洞。

[[缺陷检测系统-总览]] · [[药片与PCB检测算法词条笔记]] · [[PyQt5界面词条笔记]]