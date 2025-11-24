# Breast Cancer Dataset ML Project

This project focuses on building and evaluating machine learning models using the Breast Cancer dataset. The workflow includes data preprocessing, model training, evaluation, and experiment tracking.

## Project Structure

- `breast-cancer.csv`: The main dataset used for model building.
- `model_building.ipynb`: Jupyter notebook containing the code for data analysis, model training, and evaluation.
- `mlruns/`: Directory containing MLflow experiment tracking artifacts, including model parameters, metrics, and artifacts for different runs.

## Features

- Data preprocessing and exploratory data analysis
- Model training with various algorithms (e.g., SVM, Random Forest)
- Model evaluation using metrics such as accuracy, precision, recall, F1-score, ROC AUC, and log loss
- Experiment tracking with MLflow, including model parameters, metrics, and artifacts

## How to Run

1. **Install Dependencies**
   - Ensure you have Python 3.x installed.
   - Install required packages (e.g., pandas, scikit-learn, matplotlib, mlflow, etc.).

2. **Run the Notebook**
   - Open `model_building.ipynb` in Jupyter Notebook or VS Code.
   - Execute the cells sequentially to preprocess data, train models, and evaluate results.

3. **View MLflow Experiments**
   - MLflow logs are stored in the `mlruns/` directory.
   - You can launch the MLflow UI with:
     ```powershell
     mlflow ui
     ```
   - Then open [http://localhost:5000](http://localhost:5000) in your browser to explore experiment runs.

## Results

- Model performance metrics and artifacts are tracked in MLflow.
- Visualizations and evaluation results are available in the notebook and MLflow UI.

## License

This project is for educational purposes.
