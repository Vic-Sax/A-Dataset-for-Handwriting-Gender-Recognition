# A Dataset for Handwriting Gender Recognition

This repository provides a **handwritten Chinese character dataset** created for machine learning research on **gender recognition through handwriting analysis**. The dataset was compiled with the participation of multiple classmates and friends, covering diverse demographic backgrounds.

---

## 📂 Dataset Description

- **Language & Script**: Simplified Chinese (handwritten characters).  
- **Participants**:  
  - **38 individuals** in total.  
  - **19 male** and **19 female** participants.  
- **Characters**:  
  - Each participant wrote **54 designated common Chinese characters**.  
  - There may be occasional **missing or incorrectly written characters** due to natural writing conditions.  

---

## 🔀 Dataset Split

To enable fair training and evaluation, we split the dataset as follows:

- **Training / Validation Set**  
  - **14 males + 14 females** were selected.  
  - For each of these participants’ handwriting:  
    - **80%** of the characters → **training set**  
    - **20%** of the characters → **validation set**  

- **Test Set**  
  - The remaining **5 males + 5 females** (who were not in train/val).  
  - From each gender group’s handwriting, we randomly sampled **100 characters** to form the **test set**.  

- **Total Data**  
  - The complete collection of handwriting samples from **all 38 participants** is provided in the `total/` directory for reference and potential alternative dataset construction.

---

## 📊 Summary

- **Total participants**: 38 (19M / 19F)  
- **Characters per participant**: 54  
- **Total characters**: up to *38 × 54 = 2052* (with minor missing cases)  
- **Train/Val participants**: 28 (14M / 14F)  
- **Test participants**: 10 (5M / 5F)  
- **Split ratio**: Train 80% / Val 20% / Test (separate individuals)  

---

## 🚀 Usage

This dataset can be used for:  
- Gender classification from handwriting  
- Handwriting style analysis across demographics  
- Chinese handwritten character recognition research  

Researchers can apply machine learning or deep learning models (e.g., CNNs, Transformers) on this dataset for handwriting-based gender identification tasks.

---

## ⚠️ Notes

- The dataset is **for academic and research use only**.  
- Please acknowledge the contributors if you use this dataset in your research.  
