# Satellite Laser Ranging Observation Videos

**卫星激光测距观测视频与示例** | Source observation videos and examples for SLR imagery research

本仓库提供下列论文相关数据集的观测视频来源及示例；仓库分享的是来源视频，不包含论文数据集。

This repository shares source observation videos and examples for the datasets related to the papers below. The paper datasets themselves are not included.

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

- **SLR video weak target detection based on spatio-temporal variance fusion.** Jinlong Hu, Yi Zhang, and Tong Zou. *Astronomical Techniques and Instruments*, 2026. [Paper](https://doi.org/10.3724/ati2026010)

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

@article{hu2026slrvideo,
  title   = {SLR video weak target detection based on spatio-temporal variance fusion},
  author  = {Hu, Jinlong and Zhang, Yi and Zou, Tong},
  journal = {Astronomical Techniques and Instruments},
  year    = {2026},
  doi     = {10.3724/ati2026010}
}
```
