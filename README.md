#  **House Price Prediction using PyTorch**

This project implements a **Deep Learning model** to predict house prices using the **Housing Dataset**. The model is built from scratch using **PyTorch**, featuring a fully connected neural network with hyperparameter tuning and robust data preprocessing.

---

##  **Key Features**

* **Data Preprocessing:** Includes missing value checks, categorical encoding, and feature scaling using `StandardScaler`.
* **Exploratory Data Analysis (EDA):** Detailed feature correlation analysis using `Seaborn` heatmaps.
* **Architecture:** 3-layer MLP (**128 -> 64 -> 32**) with **Batch Normalization**, **LeakyReLU** activation, and **Dropout** for better generalization.
* **Optimization:** Trained using **SGD with Momentum** and automated hyperparameter tuning.
* **Evaluation:** Performance is strictly tracked via **RMSE** and **R² Score**.

---

##  **Results**

The model achieved the following performance on the test set:

* **R² Score:** `0.6976`
* **RMSE:** `1,057,982.50`

---

##  **Installation & Usage**

### 1. **Clone the repository:**
```bash
git clone https://github.com/MilenAyvazyan/house-price-prediction.git
```

### 2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

### 3. **Run the Notebook:**
Open `nn.ipynb` in **Jupyter Notebook** or **Google Colab** and run all cells to see the training process and evaluation metrics.

---

##  **Project Structure**

* **`nn.ipynb`**: Main Jupyter notebook containing data analysis, preprocessing, model training, and evaluation.
* **`Housing.csv`**: The dataset used for training and testing.
* **`housing_final_model.pth`**: The saved weights and scalers of the trained model for future inference.
* **`requirements.txt`**: List of all required Python libraries to run this project.

---

##  **Model Architecture Detail**

The neural network consists of:
1.  **Input Layer:** Matches the number of features after preprocessing.
2.  **Hidden Layer 1:** 128 units + Batch Normalization + LeakyReLU.
3.  **Hidden Layer 2:** 64 units + LeakyReLU.
4.  **Hidden Layer 3:** 32 units + LeakyReLU.
5.  **Output Layer:** 1 unit (Linear) for price prediction.

---
