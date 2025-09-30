# Face Recognition Pipeline

This project implements a **face recognition pipeline** combining the Viola-Jones algorithm for face detection with three feature extraction methods:

* **Local Binary Patterns (LBP)**
* **Histogram of Oriented Gradients (HOG)**
* **Dense SIFT**

The pipeline is evaluated on the **CelebA-HQ-small dataset** and analyzed using metrics such as **Intersection over Union (IoU)**, **Cumulative Match Characteristic (CMC) curves**, and **Rank-1 / Rank-5 recognition accuracies**.

---

## 📚 Overview

* **Face Detection**: Viola-Jones algorithm with optimized parameters (`scaleFactor=1.04`, `minNeighbors=10`, `minSize=(200, 200)`).
* **Feature Extraction**: Implemented LBP, HOG, and Dense SIFT descriptors.
* **Recognition Evaluation**: Compared performance on whole images vs. cropped faces detected by Viola-Jones.
* **Dataset**: CelebA-HQ-small with 857 images (475 training, 412 testing).

---

## ⚙️ Methodology

1. **Face Detection**

   * Viola-Jones algorithm used to locate faces.
   * Performance assessed using **IoU** metric.

2. **Feature Extraction**

   * **LBP**: radius = 1, sampling points = 8.
   * **HOG**: pixels per cell = (8, 8), block size = (2, 2), orientations = 9.
   * **Dense SIFT**: step size = 8, patch size = 16.

3. **Recognition**

   * Evaluated both **whole images** and **cropped face regions**.
   * Generated **CMC curves** to visualize recognition at different ranks.
   * Reported **Rank-1** and **Rank-5** accuracies.

---

## 📊 Results

### Face Detection (IoU)

| Split       | IoU [%] |
| ----------- | ------- |
| Train Split | 68.3    |
| Test Split  | 67.7    |
| All         | 68.0    |

### Recognition on Whole Images

| Method     | Rank-1 [%] | Rank-5 [%] |
| ---------- | ---------- | ---------- |
| LBP        | 4.13       | 21.12      |
| HOG        | 14.81      | 37.62      |
| Dense SIFT | 28.88      | 53.64      |
| Merged     | 29.85      | 55.34      |

### Recognition on Full Pipeline (with Viola-Jones)

| Method     | Rank-1 [%] | Rank-5 [%] |
| ---------- | ---------- | ---------- |
| LBP        | 10.46      | 26.53      |
| HOG        | 18.11      | 43.88      |
| Dense SIFT | 36.73      | 59.69      |
| Merged     | 33.93      | 60.71      |

---

## 🔎 Discussion

* Viola-Jones achieved **consistent IoU (~68%)** across training and testing splits.
* **Dense SIFT** outperformed HOG and LBP in both whole-image and cropped-face evaluations.
* **Face detection significantly improved performance** across all feature extraction methods, especially LBP.
* The **merged approach** yielded competitive results but Dense SIFT remained the strongest individual method.

---

## 🏆 Conclusion

* The combination of **Viola-Jones detection + Dense SIFT features** provides the **highest recognition accuracy**.
* Cropping faces before recognition improves all methods, highlighting the importance of robust detection.
* This pipeline demonstrates the effectiveness of pairing **classical face detection** with **strong feature extraction methods**.

---

## 📂 Dataset

* **CelebA-HQ-small** ([CelebA dataset](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html))
* 857 images total (475 train / 412 test).

---

## 👤 Author

* **Blaž Grilj**
* IBB 2024/25, Faculty of Computer and Information Science, University of Ljubljana
* 📧 [bg8634@student.uni-lj.si](mailto:bg8634@student.uni-lj.si)

---
