 House Price Prediction using PyTorch
This project implements a Deep Learning model to predict house prices using the Housing Dataset. The model is built from scratch using PyTorch, featuring a fully connected neural network with hyperparameter tuning and robust data preprocessing.

 Key Features
Data Preprocessing: Includes missing value checks, categorical encoding, and feature scaling using StandardScaler.

Exploratory Data Analysis (EDA): Feature correlation analysis using Seaborn heatmaps.

Architecture: 3-layer MLP (128 -> 64 -> 32) with Batch Normalization, LeakyReLU activation, and Dropout.

Optimization: Trained using SGD with momentum and automated hyperparameter tuning.

Evaluation: Performance tracked via RMSE and R² Score.

 Results
The model achieved the following performance on the test set:

R² Score: 0.6976

RMSE: 1,057,982.50

🛠️ Installation & Usage
Clone the repository:

Bash
git clone https://github.com/MilenAyvazyan/house-price-prediction.git
Install dependencies:

Bash
pip install -r requirements.txt
Run the Notebook:
Open nn.ipynb in Jupyter or Google Colab and run all cells.

📂 Project Structure
nn.ipynb: Main Jupyter notebook containing data analysis, model training, and evaluation.

Housing.csv: The dataset used for training.

housing_final_model.pth: The saved weights of the trained model.

requirements.txt: List of required Python libraries.
