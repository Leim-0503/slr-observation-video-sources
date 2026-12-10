<div align="center">

# 🛰️ Satellite Laser Ranging Observation Videos

**卫星激光测距观测视频与示例**  
*Source observation videos and visual examples for SLR weak small object detection research*

[![GMF-Net](https://img.shields.io/badge/GMF--Net-Sensors%202026-2563eb?style=flat-square)](https://doi.org/10.3390/s26020407)
[![SLR-Net](https://img.shields.io/badge/SLR--Net-Sensors%202026-0891b2?style=flat-square)](https://doi.org/10.3390/s26020732)
[![ATI 2026](https://img.shields.io/badge/STVF-ATI%202026-7c3aed?style=flat-square)](https://doi.org/10.3724/ati2026010)
[![Baidu Netdisk](https://img.shields.io/badge/Source%20Videos-Baidu%20Netdisk-16a34a?style=flat-square)](https://pan.baidu.com/s/13dhOhTkKUQzYA0Qc1tY0Sg?pwd=5vdk)

[🎥 视频示例](#video-clips) · [🖼️ 静态样本](#static-examples) · [☁️ 来源视频](#source-videos) · [📄 相关论文](#related-papers) · [📚 引用](#citation)

</div>

> [!IMPORTANT]
> **数据范围说明 / Scope Notice**  
> 本仓库提供下列论文相关数据集的**观测视频来源及视觉示例**，不包含论文中使用的原始标注数据集。  
> This repository shares **source observation videos and visual examples** associated with the papers below. The original paper datasets themselves are **not** included.

---

<a id="video-clips"></a>
## 🎥 视频片段 / Video Clips

> 下方动图由原 640×480 @ 30 fps 视频生成的实时预览，可直接在线查看；如需原始高清视频，请点击下方 **Download MP4** 直链。

<table>
  <thead>
    <tr>
      <th align="center" width="33%">HY-2C 入镜<br/><sub>Target Entry (8s)</sub></th>
      <th align="center" width="33%">AJISAI 目标闪烁<br/><sub>Target Flashing (6s · <code>blk_tgt</code>)</sub></th>
      <th align="center" width="33%">CRYOSAT-2 相机残影<br/><sub>Camera Afterimage (6s · <code>ccd_RI</code>)</sub></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="show/01-hy2c-entry.gif" alt="HY-2C Target Entry" width="100%" />
      </td>
      <td align="center">
        <img src="show/05-ajisai-flashing.gif" alt="AJISAI Target Flashing" width="100%" />
      </td>
      <td align="center">
        <img src="show/06-cryosat2-afterimage.gif" alt="CRYOSAT-2 Camera Afterimage" width="100%" />
      </td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://raw.githubusercontent.com/Leim-0503/slr-observation-video-sources/main/show/01-hy2c-entry.mp4">⬇️ Download MP4 (19 MB)</a>
      </td>
      <td align="center">
        <a href="https://raw.githubusercontent.com/Leim-0503/slr-observation-video-sources/main/show/05-ajisai-flashing.mp4">⬇️ Download MP4 (15 MB)</a>
      </td>
      <td align="center">
        <a href="https://raw.githubusercontent.com/Leim-0503/slr-observation-video-sources/main/show/06-cryosat2-afterimage.mp4">⬇️ Download MP4 (14 MB)</a>
      </td>
    </tr>
  </tbody>
</table>

---

<a id="static-examples"></a>
## 🖼️ 静态样本 / Static Examples

<table>
  <thead>
    <tr>
      <th align="center" width="33%">Class 0 · 未见目标<br/><sub>Target Absent</sub></th>
      <th align="center" width="33%">Class 1 · 可见目标<br/><sub>Target Visible</sub></th>
      <th align="center" width="33%">Class 2 · 无法判定<br/><sub>Uncertain</sub></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="show/02-class-0-absent.png" alt="未见目标 / Target absent" width="100%" />
      </td>
      <td align="center">
        <img src="show/03-class-1-visible.png" alt="可见目标 / Target visible" width="100%" />
      </td>
      <td align="center">
        <img src="show/04-class-2-uncertain.png" alt="无法判定 / Uncertain" width="100%" />
      </td>
    </tr>
  </tbody>
</table>

<details>
<summary>📋 查看示例来源索引 / View Source Index (<code>show/sources.csv</code>)</summary>

<br/>

| 展示文件 | 展示内容 | 源 AVI（相对于 `cut`） | `all_list` 行 | 帧范围（从 0 起） | 起点 (s) | 时长 (s) |
|:---|:---|:---|:---:|:---:|:---:|:---:|
| `01-hy2c-entry.mp4` | HY-2C 入镜 | `1/HY-2C_250829_040044_cut_ss23.166666667_t51.666666667.avi` | 82 | 0 – 239 | 0.0 | 8.0 |
| `02-class-0-absent.png` | 未见目标 | `0/HY-2C_250829_040044_cut_ss0.000000000_t23.166666667.avi` | 81 | 30 | 1.0 | — |
| `03-class-1-visible.png` | 可见目标 | `1/HY-2C_250829_040044_cut_ss23.166666667_t51.666666667.avi` | 82 | 210 | 7.0 | — |
| `04-class-2-uncertain.png` | 无法判定 | `2/LARETS_250830_044919_cut_ss81.666666667_t17.233333333.avi` | 47 | 210 | 7.0 | — |
| `05-ajisai-flashing.mp4` | 目标闪烁 (`blk_tgt`) | `1/AJISAI_250830_043958_cut_ss63.633333333_t12.366666667.avi` | 25 | 30 – 209 | 1.0 | 6.0 |
| `06-cryosat2-afterimage.mp4` | 相机残影 (`ccd_RI`) | `1/CRYOSAT-2_250829_052117_cut_ss21.700000000_t40.766666667.avi` | 76 | 180 – 359 | 6.0 | 6.0 |

完整原始 CSV 文件见 [`show/sources.csv`](show/sources.csv)。

</details>

---

<a id="source-videos"></a>
## ☁️ 来源视频 / Source Videos

| 平台 / Platform | 下载链接 / Link | 提取码 / Access Code |
|:---|:---|:---:|
| **百度网盘 / Baidu Netdisk** | [点击获取源观测视频 / Open Baidu Netdisk](https://pan.baidu.com/s/13dhOhTkKUQzYA0Qc1tY0Sg?pwd=5vdk) | **`5vdk`** |

---

<a id="related-papers"></a>
## 📄 相关论文 / Related Papers

1. **GMF-Net: A Gaussian-Matched Fusion Network for Weak Small Object Detection in Satellite Laser Ranging Imagery**  
   Wei Zhu, Weiming Gong, Yong Wang, Yi Zhang, and Jinlong Hu. *Sensors*, 2026, 26(2), 407.  
   [![DOI](https://img.shields.io/badge/DOI-10.3390%2Fs26020407-blue?style=flat-square)](https://doi.org/10.3390/s26020407)

2. **SLR-Net: Lightweight and Accurate Detection of Weak Small Objects in Satellite Laser Ranging Imagery**  
   Wei Zhu, Jinlong Hu, Weiming Gong, Yong Wang, and Yi Zhang. *Sensors*, 2026, 26(2), 732.  
   [![DOI](https://img.shields.io/badge/DOI-10.3390%2Fs26020732-blue?style=flat-square)](https://doi.org/10.3390/s26020732)

3. **SLR video weak target detection based on spatio-temporal variance fusion**  
   Jinlong Hu, Yi Zhang, and Tong Zou. *Astronomical Techniques and Instruments*, 2026.  
   [![DOI](https://img.shields.io/badge/DOI-10.3724%2Fati2026010-blue?style=flat-square)](https://doi.org/10.3724/ati2026010)

---

<a id="citation"></a>
## 📚 引用 / Citation

如果这些观测视频或相关论文对您的研究有帮助，欢迎引用对应工作：  
If these source videos or related papers are helpful for your research, please consider citing:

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
