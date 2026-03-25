# 📧 Gmail Email Extractor

This project extracts **unique recipient email IDs** from Gmail Sent Mail using the Gmail API.

## 🚀 Features

* Extracts email IDs from **Sent Mail**
* Removes duplicates automatically
* Saves output as CSV
* Fast processing using metadata mode

## 🛠 Tech Stack

* Python
* Gmail API

## ⚙️ Setup

### 1. Clone repo

```bash
git clone https://github.com/your-username/repo-name.git
cd repo-name
```

### 2. Install dependencies

```bash
pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

### 3. Add credentials

* Download `credentials.json` from Google Cloud Console
* Place it in root folder

### 4. Enable Gmail API

* Go to Google Cloud Console
* Enable Gmail API

### 5. Run script

```bash
python3 main.py
```

## 📁 Output

* `unique_emails.csv` → contains all unique email IDs

## ⚠️ Notes

* Do NOT upload `credentials.json` or `token.json`
* Add your Gmail as test user in OAuth Consent Screen

## 👨‍💻 Author

Your Name
