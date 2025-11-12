# 🧩 Smart Background Remover using DeepLabV3 (PyTorch)

![Final Result](./Final%20Result.png)

---

## 🚀 Overview

This project demonstrates how to use **DeepLabV3 with a ResNet101 backbone** (from `torchvision`) to perform **semantic image segmentation** and automatically **remove image backgrounds**.

The model is pretrained on the **COCO dataset** and identifies 21 different object categories — including *person, dog, car, etc.*  
We isolate the **"person"** class and remove everything else, creating a clean, background-free image.

---

## 🧠 How It Works

| Step | Description |
|------|--------------|
| **1. Load Model** | DeepLabV3-ResNet101 pretrained on COCO (21-class segmentation). |
| **2. Preprocess Image** | Normalizes the image and converts it to a tensor. |
| **3. Predict Mask** | Generates a pixel-wise segmentation mask for all objects. |
| **4. Remove Background** | Keeps only pixels belonging to the “person” class (class ID = 15). |
| **5. Output** | Returns a clean version of the image with background removed. |

---

## 🧩 Example Result

### Original Image
![Original Image](https://images.unsplash.com/photo-1506794778202-cad84cf45f1d)

### Background Removed
Below is the **final output** stored in the repository:

![Final Result](./Final%20Result.png)

---

## 🧰 Tech Stack

- **Language:** Python  
- **Framework:** PyTorch  
- **Libraries:** torchvision, Pillow, NumPy, Matplotlib  
- **Runtime:** Google Colab / Jupyter Notebook

---

## 🧪 How to Run

1. Open the notebook in Google Colab:  
   ```bash
   background_remover.ipynb
