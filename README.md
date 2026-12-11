# Applied ML Projects

A collection of machine learning, NLP, and deep learning projects covering the standard modeling workflow: preprocessing, training, evaluation, error analysis, and deployment. Each project lives in its own folder with a README covering the problem, method, results, and limitations.

**Author:** [Itisha Maheshwari](https://github.com/itishacodes) | [LinkedIn](https://linkedin.com/in/itisha-maheshwari) | [Portfolio](https://itisha-maheshwari.netlify.app/)

## Featured Projects

| Project | Task | Highlight |
|---|---|---|
| [Employee Attrition Prediction](./employee-attrition-prediction) | Classification | Random Forest beats Decision Tree on accuracy (82.7% vs. 75.9%) but has far lower recall on the attrition class (6.4% vs. 36.2%), showing why accuracy misleads on imbalanced data |
| [Heart Disease Prediction API](https://github.com/itishacodes/Heart-Disease-Deployment) | Deployment | Random Forest served through a Flask REST API, deployed on Render with Gunicorn and GitHub-based continuous deployment |
| [Sentiment Analysis on IMDB](./sentiment-analysis-imdb) | NLP | Compares TF-IDF, Word2Vec, and DistilBERT embeddings with a fixed Logistic Regression classifier |

## All Projects

### Classification
| Project | Model | Dataset |
|---|---|---|
| [Employee Attrition Prediction](./employee-attrition-prediction) | Decision Tree, Random Forest | IBM HR Analytics |
| [Telco Customer Churn](./telco-churn-prediction) | Logistic Regression | Telco Customer Churn |
| [Breast Cancer Classification](./breast-cancer-knn-classification) | K-Nearest Neighbors | Breast Cancer Wisconsin |
| [Weather Classification](./weather-classification-svm) | SVM (RBF kernel) | Open-Meteo API |

### Regression
| Project | Model | Dataset |
|---|---|---|
| [Medical Insurance Cost](./medical-insurance-cost-prediction) | Multiple Linear Regression | Medical Cost Personal Datasets |
| [Position Salary](./position-salary-polynomial-regression) | Polynomial Regression | Position Salaries |

### Clustering
| Project | Model | Dataset |
|---|---|---|
| [Customer Segmentation](./customer-segmentation-kmeans-pca) | K-Means, PCA | Mall Customers |

### NLP
| Project | Method | Dataset |
|---|---|---|
| [Sentiment Analysis on IMDB](./sentiment-analysis-imdb) | TF-IDF, Word2Vec, DistilBERT + Logistic Regression | IMDB Reviews |

### Deep Learning
| Project | Model | Dataset |
|---|---|---|
| [Handwritten Digit Recognition](./mnist-digit-recognition-ann) | ANN (Keras) | MNIST |
| [Cat vs. Dog Classification](./cats-dogs-cnn-classification) | CNN (Keras) | Dog and Cat Classification |

### Deployment
| Project | Stack | Link |
|---|---|---|
| Heart Disease Prediction API | Flask, Gunicorn, Render | [Repository](https://github.com/itishacodes/Heart-Disease-Deployment) |

## Skills Demonstrated

Data preprocessing, feature engineering, supervised and unsupervised learning, model evaluation (precision, recall, F1, confusion matrices), handling class imbalance, neural networks (ANN, CNN), NLP text representations, and model deployment.

## Tech Stack

Python, scikit-learn, TensorFlow/Keras, Hugging Face Transformers, pandas, NumPy, Matplotlib, Seaborn, Flask

## Running a Project

```bash
git clone https://github.com/itishacodes/applied-ml-projects.git
cd applied-ml-projects/<project-folder>
pip install -r requirements.txt
jupyter notebook
```
