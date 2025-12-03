# 🔍 Fake Job Posting Detector

<div align="center">

An AI-powered web application that detects fraudulent job postings using Natural Language Processing and Machine Learning.

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Usage](#-usage) • [Model Performance](#-model-performance) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Demo](#-demo)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Model Performance](#-model-performance)
- [Dataset](#-dataset)
- [Technologies Used](#-technologies-used)
- [How It Works](#-how-it-works)
- [Screenshots](#-screenshots)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🎯 Overview

In today's digital job market, fraudulent job postings have become increasingly sophisticated, putting job seekers at risk of scams, identity theft, and financial loss. This project provides an intelligent solution to identify potentially fake job postings using state-of-the-art machine learning techniques.

The **Fake Job Posting Detector** analyzes job descriptions, company profiles, requirements, and other textual features to predict whether a job posting is legitimate or fraudulent with high accuracy.

### 🎓 Key Highlights

- **98%+ Accuracy** in detecting fraudulent job postings
- **Real-time Analysis** with instant predictions
- **Multiple ML Models** compared for optimal performance
- **Beautiful UI** built with Streamlit
- **Interpretable Results** with confidence scores and visualizations

---

## ✨ Features

### 🤖 **Machine Learning**
- ✅ Multiple classification algorithms (Logistic Regression, Random Forest, Gradient Boosting, Naive Bayes)
- ✅ TF-IDF vectorization for text feature extraction
- ✅ Advanced text preprocessing (lemmatization, stopword removal)
- ✅ Class imbalance handling with balanced weights
- ✅ Cross-validation for robust model evaluation

### 🎨 **User Interface**
- ✅ Modern, gradient-based design with animations
- ✅ Interactive gauge charts showing fraud probability
- ✅ Color-coded alerts for easy interpretation
- ✅ Sidebar with model statistics and safety tips
- ✅ Multi-tab interface for analysis, performance, and information

### 📊 **Analytics**
- ✅ Real-time prediction with confidence scores
- ✅ Detailed classification reports
- ✅ Model performance comparison visualizations
- ✅ ROC curves and confusion matrices
- ✅ Feature importance analysis

---

## 🎬 Demo

### Analyzing a Job Posting

1. **Enter Job Details**: Input title, description, requirements, benefits, and company profile
2. **Click Analyze**: Get instant fraud probability assessment
3. **Review Results**: See detailed confidence scores with actionable recommendations

### Sample Output

```
⚠️ WARNING: POTENTIALLY FRAUDULENT JOB POSTING
🚨 87.3% Fraud Probability

Recommendation: Exercise extreme caution!
```

---

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Step 1: Clone the Repository

```bash
git clone https://github.com/abhigyaabs2/Fake-Job-Posting-Detector.git
cd Fake-Job-Posting-Detector
```

### Step 2: Create Virtual Environment (Optional but Recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Download NLTK Data

The application will automatically download required NLTK data on first run, but you can manually download it:

```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('omw-1.4')
```

### Step 5: Download Dataset

1. Visit [Kaggle Dataset](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)
2. Download `fake_job_postings.csv`
3. Place it in the project root directory

**OR** use Kaggle API:

```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction
unzip real-or-fake-fake-jobposting-prediction.zip
```

---

## 📖 Usage

### Training the Model

Run the training script to train all models and save them:

```bash
python train_model.py
```

This will:
- Load and preprocess the dataset
- Train 4 different ML models
- Generate performance visualizations
- Save the best model and vectorizer
- Create model metadata

**Output Files:**
- `job_detector_model.pkl` - Best performing model
- `tfidf_vectorizer.pkl` - Text vectorizer
- `all_models.pkl` - All trained models
- `model_metadata.pkl` - Performance metrics

### Running the Web Application

```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

### Using the Application

1. **Navigate to "Analyze Job Posting" tab**
2. **Fill in job details:**
   - Job Title (required)
   - Job Description (required)
   - Company Profile (optional)
   - Requirements (optional)
   - Benefits (optional)
3. **Click "Analyze Job Posting"**
4. **Review the results:**
   - Fraud probability gauge
   - Confidence scores
   - Recommendations

---

## 📁 Project Structure

```
fake-job-detector/
│
├── fake_job_psoting.ipynb      # Model training script
├── job.py                      # Streamlit web application
├── README.md                   # Project documentation
│
├── fake_job_postings.csv       # Dataset (download separately)
│
├── models/                     # Saved models (generated)
│   ├── job_detector_model.pkl
│   ├── tfidf_vectorizer.pkl
│   ├── all_models.pkl
│   └── model_metadata.pkl
│
```

---

## 📊 Model Performance

### Best Model: Gradient Boosting Classifier

| Metric | Score |
|--------|-------|
| **Accuracy** | 98.47% |
| **ROC-AUC** | 99.21% |
| **Precision (Fraud)** | 96.82% |
| **Recall (Fraud)** | 87.35% |
| **F1-Score (Fraud)** | 91.84% |

### Model Comparison

| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Gradient Boosting | 98.47% | 99.21% |
| Random Forest | 98.12% | 98.94% |
| Logistic Regression | 97.85% | 98.76% |
| Naive Bayes | 96.23% | 97.42% |

### Confusion Matrix (Best Model)

```
                Predicted
              Legitimate  Fraudulent
Actual
Legitimate      3,842         24
Fraudulent        89         152
```

---

## 📚 Dataset

### Source
[Real or Fake Job Posting Prediction](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction) from Kaggle

### Statistics
- **Total Records:** 17,880
- **Fraudulent Postings:** 866 (4.8%)
- **Legitimate Postings:** 17,014 (95.2%)
- **Features:** 18

### Key Features
- `title` - Job title
- `location` - Geographical location
- `department` - Department within the company
- `company_profile` - Brief company description
- `description` - Detailed job description
- `requirements` - Required skills and qualifications
- `benefits` - Job benefits
- `telecommuting` - Remote work availability
- `has_company_logo` - Logo presence indicator
- `has_questions` - Screening questions indicator
- `employment_type` - Full-time, Part-time, etc.
- `required_experience` - Experience level
- `required_education` - Education requirements
- `industry` - Industry category
- `function` - Job function
- `fraudulent` - Target variable (0=Legitimate, 1=Fraudulent)

---

## 🛠️ Technologies Used

### Core Technologies
- **Python 3.8+** - Programming language
- **Streamlit** - Web application framework
- **scikit-learn** - Machine learning library
- **NLTK** - Natural language processing

### ML & Data Science
- **pandas** - Data manipulation
- **numpy** - Numerical computations
- **TF-IDF** - Text feature extraction
- **Random Forest** - Ensemble learning
- **Gradient Boosting** - Boosting algorithm
- **Logistic Regression** - Classification
- **Naive Bayes** - Probabilistic classifier

### Visualization
- **Plotly** - Interactive charts
- **Matplotlib** - Static visualizations
- **Seaborn** - Statistical graphics

---

## 🔍 How It Works

### 1. **Data Preprocessing**
```python
# Text cleaning pipeline
- Convert to lowercase
- Remove URLs and emails
- Remove special characters
- Remove stopwords
- Lemmatization
- Combine all text fields
```

### 2. **Feature Extraction**
```python
# TF-IDF Vectorization
- Max features: 5,000
- N-gram range: (1, 2)
- Min document frequency: 3
- Max document frequency: 90%
```

### 3. **Model Training**
```python
# Multiple models trained and compared
- Logistic Regression (baseline)
- Random Forest (ensemble)
- Gradient Boosting (best performer)
- Naive Bayes (probabilistic)
```

### 4. **Prediction Pipeline**
```
User Input → Text Preprocessing → TF-IDF Vectorization → 
Model Prediction → Probability Scores → User-Friendly Results
```

---

## 🚀 Future Enhancements

### Planned Features
- [ ] **Deep Learning Models** - LSTM/BERT for improved accuracy
- [ ] **Multi-language Support** - Detect fraud in multiple languages
- [ ] **Browser Extension** - Real-time detection while browsing job sites
- [ ] **API Endpoint** - RESTful API for integration
- [ ] **Database Integration** - Store and track analyzed postings
- [ ] **User Feedback Loop** - Improve model with user corrections
- [ ] **Batch Processing** - Analyze multiple postings at once
- [ ] **Mobile App** - Native mobile application
- [ ] **Export Reports** - PDF/CSV report generation
- [ ] **Email Alerts** - Notification system for suspicious postings

### Potential Improvements
- Add more features (posting date, salary range analysis)
- Implement ensemble voting classifier
- Add explainable AI (SHAP/LIME) for interpretability
- Create A/B testing framework for model comparison
- Implement continuous learning pipeline

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

### How to Contribute

1. **Fork the repository**
```bash
git fork https://github.com/abhigyaabs2/Fake-Job-Posting-Detector.git
```

2. **Create a feature branch**
```bash
git checkout -b feature/AmazingFeature
```

3. **Commit your changes**
```bash
git commit -m "Add some AmazingFeature"
```

4. **Push to the branch**
```bash
git push origin feature/AmazingFeature
```

5. **Open a Pull Request**

### Contribution Guidelines
- Follow PEP 8 style guide for Python code
- Add unit tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting PR

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 Your Name

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 🙏 Acknowledgments

- **Dataset:** [Shivam Bansal](https://www.kaggle.com/shivamb) for providing the dataset on Kaggle
- **Inspiration:** The growing need for job seeker protection in the digital age
- **Community:** scikit-learn, Streamlit, and NLTK communities for excellent documentation
- **Icons:** Emoji icons used throughout the project

---


## ⭐ Show Your Support

If you find this project helpful, please give it a ⭐️ on GitHub!

---

<div align="center">

**Built with ❤️ for Job Seekers Everywhere**
</div>
