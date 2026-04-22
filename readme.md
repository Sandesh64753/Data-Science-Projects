# Data Science Projects

This workspace contains a set of data science and machine learning notebooks covering algorithms, neural networks, feature selection, hyperparameter tuning, and classification/regression tasks.

## Project Structure

- `Advanced Algorithm/Project.ipynb`
  - Telco customer churn classification.
  - Includes preprocessing, label encoding, scaling, SMOTE oversampling, and model comparison with Random Forest, XGBoost, and LightGBM.

- `Convolutional Neural Networks/Project.ipynb`
  - CIFAR-10 image classification using a PyTorch CNN.
  - Covers data augmentation, network definition, training, evaluation, and device selection (`cuda`/`cpu`).

- `Feature Selection/01_Project.ipynb`
  - Titanic survival prediction.
  - Demonstrates data cleaning, feature selection, preprocessing with scaling and one-hot encoding, and model evaluation for Logistic Regression and Random Forest.

- `Hyper Parameter Tuning/Project.ipynb`
  - Random Forest hyperparameter tuning.
  - Uses GridSearchCV on a preprocessed Titanic dataset to identify the best model settings.

- `Reural Neural Networks/08_RNN_Project.ipynb`
  - IMDB sentiment analysis with RNNs.
  - Builds and compares SimpleRNN, LSTM, and GRU models using TensorFlow/Keras, then trains and evaluates performance.

- `Telecorm Churn/01_Project.ipynb`
  - California housing regression.
  - Demonstrates exploratory data analysis, feature inspection, train/test splitting, and Linear Regression modeling.

- `Telecorm Churn/02_Project.ipynb`
  - Telco churn classification.
  - Includes preprocessing of the Telco dataset, SMOTE balancing, and training/evaluating Random Forest, XGBoost, and LightGBM.

## Getting Started

### Recommended tools

- Jupyter Notebook / JupyterLab
- Visual Studio Code with Python extension

### Dependencies

Common Python packages used across the notebooks include:

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- imblearn
- xgboost
- lightgbm
- torch
- torchvision
- tensorflow

### Running the notebooks

1. Open the desired notebook in your editor.
2. Install the required packages into your Python environment.
3. Run each cell in sequence.

## Notes

- Some notebooks reference external datasets such as the Telco Customer Churn dataset and the Titanic dataset.
- The repository appears to contain only notebooks, so dataset files may need to be downloaded separately if not already present.

## License

This workspace is a personal collection of data science notebooks and does not include a formal license.
