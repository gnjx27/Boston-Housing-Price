# 🏘️ Deep Learning Regression Model for Boston Housing Prices

## 🎯 Project Goal
To develop, tune, and evaluate a Deep Neural Network (DNN) using **TensorFlow/Keras** to predict the Median Value of Owner-Occupied Homes (`MEDV`) in the Boston Housing dataset.

The primary objective was to minimize the Mean Absolute Error (MAE) while demonstrating robust model selection and regularization techniques to prevent overfitting.

## 🚀 Key Results
The final, optimized model achieved significantly better performance compared to the simple baseline established during the initial analysis.

| Metric | Baseline (Predicting Mean) | Final Model (Tuned DNN) | Improvement |
| :--- | :--- | :--- | :--- |
| **Test Mean Absolute Error (MAE)** | **6.53** | **2.43** | **62.8% Reduction in Error** |

---

## 🛠️ Methodology and Techniques

The project followed a standard Machine Learning workflow, with a focus on deep learning best practices:

1.  **Data Preparation:** The Boston Housing dataset was loaded and pre-processed, including **Feature Scaling (Normalization)** to ensure all features contributed equally to the model's training process.
2.  **Model Architecture:** A sequential DNN model was constructed using Keras, featuring two dense hidden layers and a final output layer with a linear activation function for the regression task.
3.  **Model Tuning & Regularization:** Overfitting was identified as a key challenge. To combat this, the following techniques were implemented:
    * **L2 Regularization** on the kernel weights.
    * **Dropout (15%)** layers were introduced to randomly deactivate a percentage of neurons during training, forcing the network to learn more robust features.
4.  **Evaluation:** **k-Fold Cross-Validation (k=4)** was used on the training data to provide a reliable and generalized estimate of the model's performance before final testing.
5.  **Optimization:** The model was compiled using the **RMSprop** optimizer and **Mean Squared Error (MSE)** as the loss function.

---

## 💻 How to Run the Project

This repository is designed to be easily reproducible.

### Prerequisites

You need **Python 3.8+** installed.

### Setup and Installation

1.  **Clone the Repository:**
    ```bash
    git clone [YOUR_GITHUB_REPO_URL_HERE]
    cd [your_project_folder_name]
    ```

2.  **Create and Activate a Virtual Environment (Recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On macOS/Linux
    # .venv\Scripts\activate  # On Windows
    ```

3.  **Install Dependencies:**
    Use the provided `requirements.txt` to install all necessary libraries:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Notebook:**
    Launch the Jupyter environment and open the analysis file:
    ```bash
    jupyter notebook "Boston_Housing_Price.ipynb"
    ```

---

## 📚 Technologies Used
* **Python**
* **TensorFlow/Keras** (For Deep Learning Model)
* **NumPy** (For Numerical Operations)
* **Pandas** (For Data Manipulation)
* **Matplotlib** (For Data Visualization)