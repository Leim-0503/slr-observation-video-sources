# Satellite Laser Ranging Observation Video Sources

**卫星激光测距（SLR）观测视频来源与示例**  
Source observations and illustrative examples related to the datasets described in GMF-Net and SLR-Net.

> **Important / 重要说明**  
> 本仓库展示的是用户提供的观测视频来源及示例素材，**不是两篇论文使用的原始数据集或其完整公开版本**。这里不提供论文的完整标注、数据划分或训练代码，也不声称与论文实验数据逐帧对应。  
> This repository presents source observation material and illustrative examples; it is **not the original dataset used in either paper**, nor a complete dataset release. Exact frame-level correspondence to the papers has not been established here.

## 观测视频 / Source videos

完整来源视频由用户通过百度网盘分享：

**[打开百度网盘视频分享](https://pan.baidu.com/s/13dhOhTkKUQzYA0Qc1tY0Sg?pwd=5vdk)** · 提取码：`5vdk`

网盘分享内容以实际页面为准；此仓库没有将其描述为论文数据集的下载地址。The shared videos are source material, not a download of either paper’s dataset.

## 示例一览 / Examples

| 类型 | 展示内容 | 文件 |
| --- | --- | --- |
| 视频 | HY-2C 入镜（8 秒） | [观看视频](show/01-hy2c-entry.mp4) |
| 图像 | 未见目标（展示标签 0） | [查看图片](show/02-class-0-absent.png) |
| 图像 | 可见目标（展示标签 1） | [查看图片](show/03-class-1-visible.png) |
| 图像 | 无法判定（展示标签 2） | [查看图片](show/04-class-2-uncertain.png) |
| 视频 | AJISAI 目标闪烁，原片段标记 `blk_tgt`（6 秒） | [观看视频](show/05-ajisai-flashing.mp4) |
| 视频 | CRYOSAT-2 相机残影，原片段标记 `ccd_RI`（6 秒） | [观看视频](show/06-cryosat2-afterimage.mp4) |

<details>
<summary><b>展开查看三个图像示例 / View the image examples</b></summary>

| 未见目标 · Absent | 可见目标 · Visible | 无法判定 · Uncertain |
|:---:|:---:|:---:|
| ![未见目标示例](show/02-class-0-absent.png) | ![可见目标示例](show/03-class-1-visible.png) | ![无法判定示例](show/04-class-2-uncertain.png) |

</details>

示例的展示标签用于说明素材内容，不应直接等同于论文检测数据集的类别定义。原 AVI 的相对路径、行号、帧号和时间见 [来源索引 / source index](show/sources.csv)；该表随用户提供的 `show.zip` 原样保留。视频可以点击文件链接在 GitHub 查看或下载。

## 与论文的关系 / Related papers

用户提供的这些视频是两篇论文相关数据集的来源材料。两篇文章各自描述了数据集构建，本文不推断它们使用了完全相同的样本或划分。

1. **GMF-Net: A Gaussian-Matched Fusion Network for Weak Small Object Detection in Satellite Laser Ranging Imagery.** Zhu et al., *Sensors* 26(2), 407, 2026. [论文 / Paper](https://doi.org/10.3390/s26020407)  
   论文说明从观测数据中选取 2,000 帧进行标注。论文数据可向通讯作者申请；论文同时说明数据因卫星观测数据敏感性及机构隐私政策而不公开。
2. **SLR-Net: Lightweight and Accurate Detection of Weak Small Objects in Satellite Laser Ranging Imagery.** Zhu et al., *Sensors* 26(2), 732, 2026. [论文 / Paper](https://doi.org/10.3390/s26020732)  
   论文报告其数据集包含 1,156 张图像和 2,162 个有效目标实例；论文数据可向通讯作者申请。

这些统计数字来自各自论文，**不描述本仓库或网盘视频的数量**。如需论文使用的原始数据、标注或实验划分，请参照相应论文的数据可用性声明联系通讯作者。For the paper datasets, annotations, and splits, consult each paper’s data availability statement and contact its corresponding author.

## 来源与使用 / Provenance and use

- 来源视频分享链接及 `show.zip` 示例包由仓库提供者提供；展示素材的逐项索引保留在 [`show/sources.csv`](show/sources.csv)。
- 仓库提供者已确认本仓库展示素材及网盘来源视频获准公开分享。具体再分发、衍生使用或论文数据集的权利条款尚未在此指定；请在复用前向权利持有人确认。
- 请在涉及论文方法或实验数据时引用对应论文。此仓库不提供模型实现或论文实验结果。
