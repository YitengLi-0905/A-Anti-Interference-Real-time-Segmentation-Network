# A-Anti-Interference-Real-time-Segmentation-Network

This repository contains the official PyTorch implementation and the **MSD-SII** dataset for the paper:
> **An edge-based online mandrel surface defect inspection system under strong industrial interference**  
> Qing He, Yiteng Li, and Wen Peng  
> *Journal of Intelligent Manufacturing*, 2026  
> 📄 **Paper (DOI):** https://doi.org/10.1007/s10845-026-03026-8  
> 📦 **Dataset (Zenodo):** https://zenodo.org/records/22605606

## 🌟 Overview
This repository provides the code and dataset for automated mandrel surface defect inspection. 

Deployed on Jetson edge nodes, AIRSegNet achieves an inference speed of **371 FPS**, meeting real-time inspection demands, and attains a mean Intersection over Union (IoU) of **0.57**.

## 🏗️ Framework
The overall architecture of the proposed AIRSegNet is shown below:

![image](./Other/AIRSegNet.png)

## 🖼️ Mandrel Surface Defect Detection System
![Industrial Background](./Other/Background.png)

To address the aforementioned challenges, this study develops an automated detection and evaluation system for mandrel surface defects.

## 📷 360° Scanning Using an Annular Camera Array
![Annular Camera Acquisition](./Other/Imageacquisition.png)

This figure presents the design of the imaging and acquisition end for online detection. To ensure stable and high-quality acquisition results, the system adopts a uniform blue-light illumination subsystem, synchronized multi-camera line-scan imaging, and distributed cameras.

## 📊 MSD-SII Dataset & Preparation
We release the **Mandrel Surface Defect under Strong Industrial Interference (MSD-SII)** benchmark, the first industrial mandrel surface defect dataset collected on a real production line under strong interference conditions.

* **Scale & Composition:** **39,955** images (512×512 pixels; **32,088** train / **7,867** test), neatly pre-categorized into **12 industrial scene classes**: 1 target defect class (`Defect`, cropped from 2,287 original 2048×2048 high-resolution defect images split 1,830 train / 457 test at the source-image level), 1 normal surface class (`Normal`), and **10 strong industrial interference classes** (such as oxide scale, graphite contamination, water droplets, water stains, and illumination variation).
* **Category-wise Pre-organized Asset:** All normal and interference images have already been sorted into dedicated class folders, enabling fine-grained anti-interference evaluation and per-interference false-positive analysis in addition to binary defect segmentation.

### Category Statistics (512×512 Patches)

| # | Category | Group | Train | Test | Total | Share |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | `Defect` | Target Defect | 12,230 | 3,055 | **15,285** | 38.26% |
| 2 | `Normal` | Normal Surface | 4,713 | 767 | **5,480** | 13.72% |
| 3 | `Illumination_Variation` | Strong Interference | 2,245 | 584 | **2,829** | 7.08% |
| 4 | `Image_Blur` | Strong Interference | 2,277 | 518 | **2,795** | 7.00% |
| 5 | `Graphite_Contamination` | Strong Interference | 179 | 544 | **723** | 1.81% |
| 6 | `Oxide_Scale` | Strong Interference | 5,431 | 1,227 | **6,658** | 16.66% |
| 7 | `Water_Droplet` | Strong Interference | 410 | 122 | **532** | 1.33% |
| 8 | `Water_Stain` | Strong Interference | 1,101 | 258 | **1,359** | 3.40% |
| 9 | `Mandrel_Head_Area` | Strong Interference | 1,958 | 407 | **2,365** | 5.92% |
| 10 | `Empty_Image` | Strong Interference | 662 | 141 | **803** | 2.01% |
| 11 | `Non-working_Area_Boundary` | Strong Interference | 733 | 208 | **941** | 2.36% |
| 12 | `Non-working_Area` | Strong Interference | 149 | 36 | **185** | 0.46% |
| — | **Subtotal (10 Interference Classes)** | — | **15,145** | **4,045** | **19,190** | **48.03%** |
| — | **Subtotal (Normal + 10 Interferences)** | — | **19,858** | **4,812** | **24,670** | **61.74%** |
| — | **Total (All 12 Classes)** | — | **32,088** | **7,867** | **39,955** | **100.00%** |

> *Note: Each defect patch is paired with pixel-level ground-truth annotations, and all non-defect images (normal and 10 interference categories) have all-zero masks for binary defect segmentation and false-positive rate (FPR) evaluation.*

🔗 **Dataset Download Links:** 
* **Zenodo:** https://zenodo.org/records/22605606
* **Google Drive (Full Categorized Dataset):** https://drive.google.com/file/d/1sw-GylMHFMpZgD5hljdP5D-Z0qyqGyT0/view?usp=sharing
* **Quark Netdisk / 夸克网盘 (Full Categorized Dataset, pwd: `y71b`):** https://pan.quark.cn/s/a1e43a37c396?pwd=y71b

### Directory Structure

The full categorized download organizes the 12 classes by train/test split (for per-category interference analysis):

```text
MSD-SII/
├── Defect/
│   ├── train/                      # 12,230 defect images + annotations
│   └── test/                       # 3,055 defect images + annotations
└── Normal_and_Interference/
    ├── train/                      # 19,858 images across 11 class folders
    │   ├── Normal/
    │   ├── Illumination_Variation/
    │   ├── Image_Blur/
    │   ├── Graphite_Contamination/
    │   ├── Oxide_Scale/
    │   ├── Water_Droplet/
    │   ├── Water_Stain/
    │   ├── Mandrel_Head_Area/
    │   ├── Empty_Image/
    │   ├── Non-working_Area_Boundary/
    │   └── Non-working_Area/
    └── test/                       # 4,812 images across the same 11 class folders
```

For binary segmentation training with `main.py`, organize the images and corresponding binary masks into `01Dataset/`:

```text
01Dataset/
├── images/
│   ├── train/
│   └── val/
└── labels/
    ├── train/
    └── val/
```

## ⚙️ Installation & Quick Start

**1. Clone the repository:**
```bash
git clone https://github.com/YitengLi-0905/A-Anti-Interference-Real-time-Segmentation-Network.git
cd A-Anti-Interference-Real-time-Segmentation-Network
```

**2. Install dependencies:**
```bash
pip install -r requirements.txt
```

**3. Data Preparation:**
Download the MSD-SII dataset and place it in the `01Dataset` directory.

**4. Execution (Training & Evaluation):**
This repository uses a unified script (`main.py`) for training and validation. You can adjust the configuration parameters at the top of `main.py` as needed.

* **To Train and Evaluate from scratch:**
    Open `main.py` and confirm the training settings:
    ```python
    epochs = 30                # Set to your desired number of epochs
    use_pretrained_model = 0   # Train from scratch
    ```
    Then run:
    ```bash
    python main.py
    ```
    *Note: The trained weights, predicted masks, and evaluation metrics will be saved in the `02Output/` directory.*

## 📄 License

The source code in this repository is released under the [MIT License](./LICENSE). The **MSD-SII** dataset is released for academic and non-commercial research purposes (see the [Zenodo record](https://zenodo.org/records/22605606) for details).

## 📖 Citation

If you find this repository or the **MSD-SII** dataset helpful in your research, please consider citing our paper (you can also use the **"Cite this repository"** button on the right sidebar of GitHub):

```bibtex
@article{he2026edge,
  title   = {An edge-based online mandrel surface defect inspection system under strong industrial interference},
  author  = {He, Qing and Li, Yiteng and Peng, Wen},
  journal = {Journal of Intelligent Manufacturing},
  year    = {2026},
  doi     = {10.1007/s10845-026-03026-8},
  url     = {https://doi.org/10.1007/s10845-026-03026-8}
}
```
