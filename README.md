# Satellite Laser Ranging Observation Videos

**卫星激光测距观测视频与示例** | Source observation videos and examples for SLR imagery research

本仓库展示两篇 *Sensors* 论文相关数据集的观测视频来源和示例。这里提供的是**数据来源素材**，论文使用的原始数据集及标注请参照各论文的数据可用性声明向通讯作者申请。

This repository presents source observation videos and examples related to the datasets in the two papers below. For the original datasets and annotations, please refer to the data availability statements in the respective papers.

## 观测示例 / Observation Examples

| 未见目标 / Target absent | 可见目标 / Target visible | 无法判定 / Uncertain |
|:---:|:---:|:---:|
| ![未见目标](show/02-class-0-absent.png) | ![可见目标](show/03-class-1-visible.png) | ![无法判定](show/04-class-2-uncertain.png) |

### 视频片段 / Video Clips

- **HY-2C 入镜** — [观看视频 / Watch video](show/01-hy2c-entry.mp4)（8 秒）
- **AJISAI 目标闪烁** — [观看视频 / Watch video](show/05-ajisai-flashing.mp4)（6 秒；原片段标记 `blk_tgt`）
- **CRYOSAT-2 相机残影** — [观看视频 / Watch video](show/06-cryosat2-afterimage.mp4)（6 秒；原片段标记 `ccd_RI`）

示例对应的源视频路径、帧号和时间记录见 [来源索引 / Source index](show/sources.csv)。

## 来源视频 / Source Videos

[百度网盘 / Baidu Netdisk](https://pan.baidu.com/s/13dhOhTkKUQzYA0Qc1tY0Sg?pwd=5vdk)  
提取码 / Access code: **5vdk**

## 相关论文 / Related Papers

- **GMF-Net: A Gaussian-Matched Fusion Network for Weak Small Object Detection in Satellite Laser Ranging Imagery.** Wei Zhu, Weiming Gong, Yong Wang, Yi Zhang, and Jinlong Hu. *Sensors*, 2026, 26(2), 407. [Paper](https://doi.org/10.3390/s26020407)
- **SLR-Net: Lightweight and Accurate Detection of Weak Small Objects in Satellite Laser Ranging Imagery.** Wei Zhu, Jinlong Hu, Weiming Gong, Yong Wang, and Yi Zhang. *Sensors*, 2026, 26(2), 732. [Paper](https://doi.org/10.3390/s26020732)

## 引用 / Citation

如果这些论文对您的研究有帮助，请引用相关论文：

```bibtex
@article{zhu2026gmfnet,
  title   = {GMF-Net: A Gaussian-Matched Fusion Network for Weak Small Object Detection in Satellite Laser Ranging Imagery},
  author  = {Zhu, Wei and Gong, Weiming and Wang, Yong and Zhang, Yi and Hu, Jinlong},
  journal = {Sensors},
  year    = {2026},
  volume  = {26},
  number  = {2},
  pages   = {407},
  doi     = {10.3390/s26020407}
}

@article{zhu2026slrnet,
  title   = {SLR-Net: Lightweight and Accurate Detection of Weak Small Objects in Satellite Laser Ranging Imagery},
  author  = {Zhu, Wei and Hu, Jinlong and Gong, Weiming and Wang, Yong and Zhang, Yi},
  journal = {Sensors},
  year    = {2026},
  volume  = {26},
  number  = {2},
  pages   = {732},
  doi     = {10.3390/s26020732}
}
```
