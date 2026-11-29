# deltaforce_crosshair_detect

《三角洲行动》(Delta Force) 的准星检测模型：**OKP-7** 与 **AP5000**。

可用于准星跟踪，以及在开火后坐力下的后坐力控制（recoil control）。

## 类别

| id | name | 说明 |
|---:|---|---|
| 0 | okp | OKP-7 准星（横条 + 上箭头） |
| 1 | ap | AP5000 准星（红圈 + 中心点） |

## 输入 / 输出

- 输入：`images` `[1, 3, 96, 96]` float32，RGB，值域 0~1（屏幕中心 96×96 截图）
- 输出：`output0` `[1, 189, 6]`，每行 `x1, y1, x2, y2, conf, cls`
  - 坐标是 96×96 输入图的像素
  - 已按 conf 降序，端到端（NMS-free），无需额外后处理

## 文件

| 路径 | 内容 |
|---|---|
| `models/crosshair_okp_ap_96.onnx` | 模型（YOLO26n，96×96） |
| `models/crosshair_okp_ap_96_fp16.onnx` | fp16 权重版（体积更小；输入/输出仍为 float32，适合 DirectML） |
| `dataset/` | 训练/验证集（YOLO 格式，类别 id 同上，含 `okp_ap.yaml`） |
| `assets/example_okp.png`、`assets/example_ap.png` | 验证集上的检测示例 |

> 数据集图片文件名沿用采集脚本的 `okp_*` 命名，**类别以标签文件为准**。

## 示例

![okp](assets/example_okp.png)
![ap](assets/example_ap.png)
