# MIS451_GroupD2NB_Clustering

**Customer Segmentation Analysis: Online Retail** - a clustering project built for MIS 451 - Machine Learning for Business.

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DuongvuBBS20/MIS451_GroupD2NB_Clustering/blob/main/Coding%20File/MIS451_GroupD2NB_Clustering.ipynb)
![Orange](https://img.shields.io/badge/Orange-Data%20Mining-yellow)
![Julius AI](https://img.shields.io/badge/Julius%20AI-tool-lightgrey)
![Status](https://img.shields.io/badge/status-completed-brightgreen)

## Course & Project
**Course:** MIS 451 - Machine Learning for Business  
**Project:** Customer Segmentation Analysis: Online Retail  
**Lecturers:** Ms. Huynh Gia Linh, Mr. Dang Thai Doan  
**Quarter:** Quarter 1, Academic Year 2026-2027  

## Group Information
**Group Name:** D2NB

| No. | Student's Name | Student's IRN | Notebook Part | GitHub Repository |
|---|---|---|---|---|
| 1 | Vu Dong Duong | 2032300044 | Part A - Business & Data Understanding | [View on GitHub](https://github.com/DuongvuBBS20/MIS451_GroupD2NB_Clustering/tree/main) |
| 2 | Van Vu Quynh Nhu | 2232300079 | Part B - Data Preparation | [View on GitHub](https://github.com/vvqnhu204/MIS-451---Machine-Learning-for-Business/tree/main/MIS451_GroupD2NB_Clustering) |
| 3 | Than Que Ngoc | 2232300060 | Part C - Model Development & Evaluation | [View on GitHub](https://github.com/thanquengoc/MIS451_GroupD2NB_Clustering) |
| 4 | Do Hoang Bao | 2232300071 | Part D - Insights & Recommendations | [View on GitHub](https://github.com/dohoangbao2004-maker/MIS451_GroupD2NB_Clustering) |

## Table of Contents
1. [Project Description](#project-description)
2. [Repository Structure](#repository-structure)
3. [Dataset](#dataset)
4. [Methods](#methods)
5. [Key Results](#key-results)
6. [Tools & Libraries](#tools--libraries)
7. [How to Run](#how-to-run)
8. [Source](#source)

---

## Project Description
**Business problem:** The retailer is a UK-based online business that sells gifts for different occasions. Many of its customers are wholesalers, and their purchasing frequency and spending vary. Understanding these differences can help the retailer allocate marketing resources more effectively.

**Objective:** Group customers by their purchasing behaviour using three clustering models, examine each group's contribution to sales, and turn each customer segment into business recommendations for retention, customer development and reactivation.

---

## Repository Structure
```
├── Coding File/
│   ├── MIS451_GroupD2NB_Clustering.ipynb             # full project notebook (Part A-D)
│   └── Tool Results/                                 # outputs from Orange and Julius AI, used in Section 10
│       ├── orange_kmeans_results.tab
│       ├── orange_hierarchical_results.tab
│       └── julius_kmeans_results.csv
│
├── Dataset/
│   └── online_retail_II.csv.gz                       # Online Retail II dataset (compressed)
│
├── Presentation File/
│   └── MIS451_GroupD2NB_Clustering_Presentation.pdf  # presentation slides
│
├── Report/
│   └── MIS451_GroupD2NB_Clustering_Report.pdf        # group report
│
└── README.md
```

> **Note:** The dataset is compressed (`.gz`) because of GitHub's file size limit. The notebook reads it directly, no need to unzip.

---

## Dataset
**Online Retail II** - [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

| | |
|---|---|
| Period | 01/12/2009 - 09/12/2011 |
| Raw data | 1,067,371 transactions, 8 columns |
| After cleaning | **5,851 customers**, **7 features** |

---

## Methods
| Step | Content |
|---|---|
| EDA | Explore sales, products, countries and customers |
| Data Cleaning | Remove missing Customer IDs, duplicates and invalid rows; match cancellations |
| Feature Engineering | Build 7 customer-level features, log transformation, standardization |
| Modeling | K-Means, Hierarchical Clustering (Ward), Autoencoder + K-Means (k = 4) |
| Evaluation | Silhouette Score, Calinski-Harabasz Index |
| Tool Comparison | Python vs Orange vs Julius AI (Silhouette, DBI, CHI, ARI) |

---

## Key Results

### Model Comparison (k = 4)
| Model | Silhouette ↑ | Calinski-Harabasz ↑ |
|---|:---:|:---:|
| **K-Means** ✅ final model | **0.25** | **2,542.24** |
| Hierarchical (Ward) | 0.21 | 2,040.83 |
| Autoencoder + K-Means | 0.23 | 2,296.08 |

### Customer Segments
| Segment | Customers | Revenue Share | Strategy |
|---|:---:|:---:|:---:|
| High-Value Loyal | 19.62% | **74.36%** | Retain |
| Established Regular | 32.70% | 18.49% | Grow |
| New and Developing | 22.77% | 4.27% | Develop |
| Inactive | 24.92% | 2.89% | Reactivate |

### Tool Comparison
- Python, Orange and Julius AI give similar K-Means results
- ARI vs Python: **Julius AI = 1.0000**, **Orange = 0.9567**
- Python is used for the main analysis because of its flexibility and reproducibility

---

## Tools & Libraries
| Tool | Used for |
|---|---|
| **Python (Google Colab)** | Data cleaning, feature engineering, modeling and evaluation |
| **Orange** | K-Means and Hierarchical Clustering for tool comparison |
| **Julius AI** | K-Means for tool comparison |

**Python libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn, scipy, tensorflow (keras)

---

## How to Run
1. Open `Coding File/MIS451_GroupD2NB_Clustering.ipynb` in **Google Colab** ([open directly](https://colab.research.google.com/github/DuongvuBBS20/MIS451_GroupD2NB_Clustering/blob/main/Coding%20File/MIS451_GroupD2NB_Clustering.ipynb))
2. Select **Runtime → Run all**
3. The notebook reads the dataset and the tool results directly from this repo, so no upload is needed

> **Note:** The Autoencoder results (epochs, loss, silhouette) can change slightly on a different computer or library version, even with a fixed random seed. The numbers in the notebook are from Google Colab.

---

## Source
Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D
