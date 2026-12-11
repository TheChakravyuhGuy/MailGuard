# 📧 MailGuard – Intelligent Email Spam Detection System

<p align="center">
  <b>Machine Learning Based Email Spam Detection Web Application</b>
</p>

MailGuard is a machine learning-powered web application designed to identify and classify spam and legitimate emails. It uses Natural Language Processing (NLP) and machine learning algorithms to analyze email content and help users identify potentially unwanted or suspicious messages.

The application also integrates with the Gmail API, allowing users to connect their Gmail accounts and analyze their emails through a simple web interface.

---

## 🚀 Features

- **Email Spam Detection:** Classifies messages as Spam or Likely Legitimate.
- **Gmail Integration:** Connects to Gmail using the official Gmail API.
- **Machine Learning:** Uses trained machine learning models for email classification.
- **NLP Processing:** Processes and analyzes email text.
- **TF-IDF Vectorization:** Converts text into numerical features for machine learning.
- **Web Interface:** Simple and user-friendly interface built with Flask, HTML, and CSS.
- **OAuth 2.0 Authentication:** Securely authorizes Gmail access.
- **Read-Only Gmail Access:** Reads emails for classification without modifying or deleting them.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Flask | Web application framework |
| Scikit-learn | Machine learning |
| NLP | Text processing and analysis |
| TF-IDF | Text feature extraction |
| Logistic Regression | Email classification |
| Multinomial Naive Bayes | Email classification |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| Gmail API | Gmail integration |
| OAuth 2.0 | Authentication |
| Joblib | Model serialization |

---

## 🧠 Machine Learning Algorithms

MailGuard uses two machine learning algorithms:

### 1. Logistic Regression
A supervised machine learning algorithm used to classify email messages into spam and legitimate categories.

### 2. Multinomial Naive Bayes
A probabilistic classification algorithm commonly used for text classification tasks.

### Text Feature Extraction

TF-IDF (Term Frequency-Inverse Document Frequency) is used to convert email text into numerical features that machine learning algorithms can understand.

---

## ⚙️ How It Works

1. The user enters an email message or connects their Gmail account.
2. The application retrieves the email content when Gmail integration is used.
3. The email text is preprocessed.
4. TF-IDF converts the text into numerical features.
5. The trained machine learning model analyzes the features.
6. The application displays the classification result.

**Output:**
- Spam
- Likely Legitimate

---

## 📂 Project Structure

```text
MailGuard/
│
├── app.py
├── train_email_model.py
├── train_model(1).py
│
├── model/
│   ├── spam_model.joblib
│   └── metrics.json
│
├── dataset/
│   └── email/
│       ├── ham/
│       └── spam/
│
├── templates/
│   └── HTML files
│
├── static/
│   └── CSS and other static files
│
├── requirements.txt
├── credentials.json
├── token.json
├── .gitignore
└── README.md
```

*Note: The structure above is illustrative. Actual files may vary. Gmail credentials and tokens must remain private and should not be uploaded to GitHub.*

---

## 💻 Installation and Setup

Follow these steps to run MailGuard locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/TheChakrayvuhGuy/Project-01.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Project-01
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
.venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Gmail API (Optional)

To use Gmail integration:

1. Create a project in Google Cloud Console.
2. Enable the Gmail API.
3. Configure OAuth consent screen.
4. Create OAuth 2.0 Desktop or Web application credentials, matching the configuration expected by the application.
5. Save the downloaded credentials as `credentials.json` in the project directory.
6. Configure the authorized redirect URI as required by the application.

The application uses Gmail read-only access.

### Step 7: Run the Application

```bash
python app.py
```

### Step 8: Open in Browser

```text
http://127.0.0.1:5000
```

---

## 📊 Model Performance

During one held-out test evaluation, the Logistic Regression model achieved:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 98.4% |
| Spam Precision | 95.4% |
| Spam Recall | 98.5% |
| Spam F1-Score | 96.9% |

**Note:** These results represent the evaluation performed on the available test split. Performance on real-world Gmail messages may differ depending on the dataset and email content.

---

## 🔐 Security and Privacy

- Gmail authentication uses OAuth 2.0.
- Gmail access is read-only.
- The application does not send or delete emails.
- OAuth credentials and access tokens should never be committed to a public repository.
- Users should configure their own Google Cloud credentials.

---

## 🔮 Future Enhancements

- Improve phishing and malicious email detection.
- Expand the training dataset with modern email samples.
- Reduce false-positive classifications.
- Implement probability-based classification and a review category.
- Improve the user interface and dashboard.
- Explore deep learning approaches for email classification.

---

## 🎯 Project Objective

The primary objective of MailGuard is to demonstrate how machine learning and Natural Language Processing can be used to develop an intelligent email spam detection system.

It aims to provide a simple and accessible platform for analyzing email content and identifying potentially unwanted messages.

---

## 👨‍💻 Developer

Developed as an academic engineering project.

**Project Name:** MailGuard  
**Domain:** Machine Learning / Natural Language Processing  
**Application Type:** Web Application

---

## 📜 License

This project is intended for educational and academic purposes.
