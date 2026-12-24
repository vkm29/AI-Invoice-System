# 🤖 AI Invoice System

An AI-powered invoice processing application built with **Python**, **Flask**, **OCR**, and **Machine Learning** that automates invoice data extraction, validation, and storage. The system reduces manual data entry, improves accuracy, and streamlines invoice management.

---

# 📌 Project Overview

The AI Invoice System automatically extracts important information from invoice images and PDF files using Optical Character Recognition (OCR) and AI-based text processing.

Instead of manually entering invoice details, users can simply upload an invoice, and the system intelligently identifies and stores the extracted information.

---

# 🚀 Features

* 📄 Upload invoice images and PDF documents
* 🤖 AI-powered invoice data extraction
* 🔍 Optical Character Recognition (OCR)
* 💰 Extract invoice amount, vendor name, invoice number, and invoice date
* 🗂 Store extracted data in a database
* 🌐 User-friendly Flask web interface
* ⚡ Fast and automated invoice processing
* 📊 Structured invoice information display

---


## 📸 Project Screenshots

### 1. Application Interface
![Application Interface](screenshots/dashboard.png)

### 2. Invoice Management
![Invoice Management](screenshots/invoice-management.png)

### 3. Reports
![Reports](screenshots/reports.png)

### 4. Uploaded Invoice
![Uploaded Invoice](screenshots/upload-invoice.png)

# 🛠 Technology Stack

### Programming Language

* Python

### Backend

* Flask

### OCR

* EasyOCR

### Machine Learning / AI

* Natural Language Processing (NLP)
* Pattern-based Information Extraction

### Database

* SQLite

### Frontend

* HTML
* CSS
* JavaScript

---

# 📂 Project Structure

```
AI-Invoice-System/
│
├── app.py
├── config.py
├── database_service.py
├── extractor.py
├── models.py
├── ocr_service.py
├── requirements.txt
│
├── screenshots/
├── static/
├── templates/
├── instance/
│
└── README.md

```

---

# ⚙️ How It Works

### Step 1

Upload an invoice image or PDF.

### Step 2

OCR reads the invoice text.

### Step 3

AI extracts important invoice details.

### Step 4

Extracted data is validated.

### Step 5

The invoice information is stored in the database.

### Step 6

Results are displayed through the web interface.

---

# 📊 Extracted Invoice Fields

The system can identify:

* Invoice Number
* Invoice Date
* Vendor Name
* Company Name
* GST Number (if available)
* Total Amount
* Tax Amount
* Subtotal
* Currency
* Payment Details

---

# 💡 Applications

* Finance Departments
* Accounting Automation
* Small Businesses
* Enterprise Invoice Management
* Banking & Financial Services
* Accounts Payable Automation

---

# 🎯 Benefits

* Saves time
* Reduces manual effort
* Improves data accuracy
* Faster invoice processing
* Easy to use
* Cost-effective automation

---

# 📦 Installation

Clone the repository:

```bash
git clone https://github.com/vkm29/AI-Invoice-System.git
```

Move into the project directory:

```bash
cd AI-Invoice-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

# 🔮 Future Enhancements

* Multi-language invoice support
* AI model fine-tuning
* Invoice fraud detection
* Cloud database integration
* Dashboard and analytics
* Email invoice processing
* REST API integration
* Export to Excel and PDF
* User authentication

---

# 👨‍💻 Author

**Vansh Malviya**

Python | AI | Machine Learning | Flask | OCR | Automation

---

# ⭐ Support

If you found this project useful, consider giving it a **Star ⭐** on GitHub.

Contributions, suggestions, and feedback are always welcome.
