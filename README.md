# 📈 Online Stock Trading Application

A desktop-based **Online Stock Trading Application** developed using **Electron.js**, **Node.js**, **SQLite**, **JavaScript**, **HTML**, and **CSS**. The application provides a simulated stock trading environment where users can register, manage funds, buy and sell stocks, and track their investment portfolio. All data is stored locally using a SQLite database.

---

# 🚀 Features

* User Registration and Login
* Secure User Authentication
* Stock Buy and Sell Operations
* Portfolio Management
* Fund Management
* Transaction History
* Responsive Desktop Interface
* Local SQLite Database Storage
* Backend API Modules for Database Operations

---

# 🛠️ Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Desktop Framework:** Electron.js
* **Backend:** Node.js
* **Database:** SQLite (sql.js)
* **Security:** bcrypt

---

# 📁 Project Structure

```text
Online_Stock_Trading_application_project_master
│
├── backend/                  # Backend modules and SQLite database
├── public/                   # Frontend UI files
├── playground/               # Development resources
├── project_documentation/    # Project documentation
├── main.js                   # Electron entry point
├── preload.js                # Secure bridge between frontend and backend
├── package.json              # Project configuration
└── README.md
```

---

# ⚙️ Backend Modules

The **backend** directory contains the application's business logic.

* **userApi.js** – User registration and authentication
* **orders.js** – Buy and sell stock transactions
* **funds.js** – Fund management
* **portfolioQueries.js** – Portfolio and investment details
* **queryCompanies.js** – Company and stock information
* **database.sqlite** – Local SQLite database

---

# ▶️ Installation

## Clone the Repository

```bash
git clone https://github.com/RavuriSalmanRaju/Online-Stock-Trading-Application.git
```

## Navigate to the Project Folder

```bash
cd Online-Stock-Trading-Application
```

## Install Dependencies

```bash
npm install
```

## Run the Application

```bash
npm start
```

---

# 💾 Database

The application uses a **SQLite** database (`database.sqlite`) to store:

* User Information
* Company Details
* Stock Data
* Portfolio Information
* Transaction History
* Fund Details

---

# 🔒 Authentication

* User Registration
* Secure Login
* Password Encryption using **bcrypt**
* Session-based Authentication

---

# 📌 Future Enhancements

* Live Stock Market API Integration
* Real-Time Stock Price Updates
* Interactive Stock Price Charts
* Email Notifications
* Admin Dashboard
* Watchlist Feature

---

# 👨‍💻 Author

**Ravuri Salman Raju**

GitHub: https://github.com/RavuriSalmanRaju
