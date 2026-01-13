# teeth
全景X光影像中牙齒(論文重現版)

## 研究重現說明與學術尊重聲明

原始論文與程式碼來源: [https://github.com/JiangAiping-527/Segmentation-of-Teeth-in-Panoramic-X-ray-Image-Using-U-Net-master](https://github.com/JiangAiping-527/Segmentation-of-Teeth-in-Panoramic-X-ray-Image-Using-U-Net-master)

本專案為學術研究與課程學習目的，重現以下論文所提出之牙齒分割方法：

> **Segmentation of Teeth in Panoramic X-ray Image Using U-Net**

原研究透過 U-Net 深度學習架構，針對牙科全景 X-ray（Panoramic Dental X-ray）影像進行像素層級的牙齒區域分割（Image Segmentation）。

本專案之目的在於：
- 理解論文所提出之模型架構與流程  
- 實際操作醫學影像分割的訓練與測試流程  
- 驗證模型方法在不同資料集下的可重現性  

⚠️ **本專案僅作為學術重現與學習用途**  
⚠️ **所有研究創意、方法與原始貢獻皆屬原作者所有**

------------------------------------------------------------------

# 牙齒全景X光影像分割專案 (Dental Panoramic X-ray Image Segmentation)

本專案旨在利用深度學習技術，對牙齒全景X光影像進行語意分割（Semantic Segmentation），以自動識別牙齒區域。專案包含完整的流程，從資料下載、預處理、資料增強、模型訓練到最終的預測與評估。

## 功能介紹

*   **自動化資料獲取**：自動從 GitHub 下載牙齒X光影像資料集。
*   **影像預處理**：包含影像與遮罩（Mask）的讀取、調整大小（Resize 至 512x512）與正規化（Normalization）。
*   **資料增強 (Data Augmentation)**：使用 `albumentations` 套件進行多樣化的資料增強，包括裁切、旋轉、模糊、高斯雜訊等，以提升模型泛化能力。
*   **模型訓練**：使用 Keras 框架建構並訓練深度學習模型（200個 Epoch）。
*   **效能評估**：計算 F1-Score 來評估模型分割的準確度。
*   **結果視覺化**：顯示原始影像、真實遮罩與預測結果的對比。

## 資料來源

*   **訓練集資料**：[https://dergipark.org.tr/tr/pub/dubited/issue/68307/950568](https://dergipark.org.tr/tr/pub/dubited/issue/68307/950568)
*   **測試集資料**：[https://www.kaggle.com/datasets/amitabhabu/panoramic-dental-x-ray-images](https://www.kaggle.com/datasets/amitabhabu/panoramic-dental-x-ray-images)
  
## 檔案說明

*   `牙齒專案.ipynb`：主要執行的 Jupyter Notebook 檔案。包含所有程式碼邏輯：
    1.  環境建置與套件安裝。
    2.  資料集下載與解壓縮。
    3.  資料讀取與預處理函式呼叫。
    4.  資料增強管線（Pipeline）設定。
    5.  模型編譯與訓練。
    6.  預測結果展示與評分。

## 安裝與操作方式

### 1. 環境需求
請確保您的執行環境安裝了以下 Python 套件（Notebook 中會自動安裝部分套件）：
*   Python 3.x
*   TensorFlow / Keras
*   OpenCV (`opencv-python-headless`)
*   Albumentations
*   Scikit-learn
*   Matplotlib
*   Numpy

### 2. 操作步驟

1.  **開啟專案**：使用 Jupyter Notebook 或 Google Colab 開啟 `牙齒專案.ipynb`。
2.  **執行程式碼**：從頭開始依序執行 Cell。
    *   **下載資料**：程式會自動 clone `Segmentation-of-Teeth-in-Panoramic-X-ray-Image` 儲存庫並下載資料。
    *   **資料準備**：程式會呼叫 `images_prepare` 和 `masks_prepare` 處理影像。
    *   **訓練模型**：模型將開始訓練（預設 200 Epochs），請耐心等待。
    *   **檢視結果**：訓練完成後，程式會顯示隨機樣本的預測結果並計算 F1 Score。

### 操作結果
<img width="1043" height="518" alt="image" src="https://github.com/user-attachments/assets/91f98036-fdd6-4cfb-bed1-253016ec2547" />

### 注意事項
*   本專案原始設計於 Google Colab 執行，若在本地端執行，請留意路徑設定（如 `/content/` 路徑可能需要修改為本地相對路徑）。
*   訓練過程需要較高算力，建議使用 GPU 加速。



