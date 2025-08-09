# Automated Surface Defect Classification using Classical CV & ML

![Sample Defect Images](assets/sample_images.png)

An end-to-end computer vision pipeline for classifying surface defects on hot-rolled steel strips, demonstrating the power of classical feature engineering and machine learning to achieve high-performance results in an industrial inspection task.

---

## Abstract

This project implements an automated system for classifying surface defects on hot-rolled steel strips using the Northeastern University (NEU) Surface Defect Database. A multi-modal feature extraction approach was employed, combining global texture features (Local Binary Patterns and Gray-Level Co-occurrence Matrix) with defect-specific geometric features derived from image segmentation (adaptive thresholding and morphological operations). A Support Vector Machine (SVM) classifier trained on these engineered features achieved a high accuracy of **98.61%** on the validation set, demonstrating the effectiveness of classical computer vision techniques for this industrial inspection task.

---

## The Multi-Modal Feature Extraction Pipeline

The core of this project is a carefully designed feature extraction strategy that creates a rich, 40-dimensional feature vector for each image. This approach combines two distinct modes of analysis to capture both the overall texture of the surface and the specific shape of the defect.

**1. Global Texture Features:** To characterize the material's surface properties, two powerful texture descriptors were extracted from the entire image:
*   **Local Binary Patterns (LBP):** A 26-bin histogram of 'uniform' LBP features captures the micro-patterns and textural signature of the defect.
*   **Gray-Level Co-occurrence Matrix (GLCM):** Six statistical properties (Contrast, Correlation, Energy, Homogeneity, Dissimilarity, ASM) were calculated and averaged across multiple distances and angles to provide a robust description of the image texture.

**2. Defect-Specific Geometric Features:** To quantify the shape and size of the defect itself, a segmentation pipeline was implemented to isolate it from the background.

![Segmentation Pipeline](assets/segmentation_pipeline.png)
*   **Segmentation:** Adaptive thresholding was used to create a binary mask robust to changes in illumination.
*   **Refinement:** Morphological operations (opening and closing) were applied to remove noise and refine the shape of the segmented defect.
*   **Geometric Feature Extraction:** Eight geometric features (including Area, Perimeter, Eccentricity, and Solidity) were calculated from the largest connected component in the refined mask.

---

## Model Performance

A Support Vector Machine (SVM) model with a Radial Basis Function (RBF) kernel was trained on the comprehensive 40-dimensional feature vectors. The model demonstrated excellent performance on the validation set, correctly classifying the vast majority of defects.

*   **Overall Accuracy:** **98.61%**
*   **Performance:** High precision, recall, and F1-scores were achieved across all six defect classes, with only minor confusion between the visually similar 'Inclusion' and 'Scratches' classes.

![SVM Confusion Matrix](assets/confusion_matrix.png)

---

## Repository Contents

*   `automated_surface_defect_classification.ipynb`: The main Jupyter Notebook containing the complete, executable pipeline from data loading and feature extraction to model training and evaluation.
*   `Automated_Surface_Defect_Classification_Report.pdf`: The official project report providing a detailed academic overview of the methodology and results.
*   `assets/`: A folder containing the images and diagrams used in this README.

---

## Author

**Anouar Adel**
*   **GitHub:** [@AnouarAdel](https://github.com/AnouarAdel)
*   **LinkedIn:** [Anouar Adel](https://www.linkedin.com/in/anouar-adel-0a4928323/)
*   **Email:** [adelanouar60@gmail.com](mailto:adelanouar60@gmail.com)

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.