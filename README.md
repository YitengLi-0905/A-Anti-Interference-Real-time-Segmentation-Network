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
We are releasing the **Mandrel Surface Defect under Strong Industrial Interference (MSD-SII)** benchmark, the first industrial mandrel defect dataset collected under strong interference conditions.
* **Complexity:** Includes severe defect-like interferences (e.g., water droplets, graphite contamination, oxide scale) to reflect real-world manufacturing challenges.

🔗 **Dataset Download Links:** 
* **Zenodo:** https://zenodo.org/records/22605606
* **Google Drive (Full Categorized Dataset):** https://drive.google.com/file/d/1sw-GylMHFMpZgD5hljdP5D-Z0qyqGyT0/view?usp=sharing
* **Quark Netdisk / 夸克网盘 (Full Categorized Dataset, pwd: `y71b`):** https://pan.quark.cn/s/a1e43a37c396?pwd=y71b

### Directory Structure
After downloading the dataset, please organize it strictly according to the following structure:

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
