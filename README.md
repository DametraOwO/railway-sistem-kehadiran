# Sistem Kehadiran Madrasah Digital (Madrasah Digital Attendance System)

A comprehensive web-based application designed for madrasahs to manage student attendance, academic data, class schedules, and school announcements. The system features a modern, responsive UI and a robust admin dashboard with role-based access control.

![Banner](https://img.shields.io/badge/Status-Active-success) ![Python](https://img.shields.io/badge/Python-3.x-blue) ![Flask](https://img.shields.io/badge/Framework-Flask-green) ![MySQL](https://img.shields.io/badge/Database-MySQL-orange)

## 🌟 Key Features

### 🔐 Authentication & Security
- **Role-Based Access Control (RBAC)**: Distinct permissions for **Admin** (Full Access), **Guru** (Teacher), and **Ketua Murid** (Head Student).
- **Secure Login**: Password hashing using `pbkdf2:sha256`.
- **CSRF Protection**: All forms and AJAX requests are protected against Cross-Site Request Forgery.
- **Client-Side Deterrents**: Disables right-click and common developer tool shortcuts to discourage tampering.

### 📊 Admin Dashboard
- **Real-Time Statistics**: View total students, attendance percentages, and active classes.
- **Prayer Times**: Automatic integration with prayer time APIs.
- **Digital Clock & Calendar**: Essential tools for daily school operations.

### 🎓 Student & Class Management
- **CRUD Operations**: Add, Edit, Delete, and Search students easily.
- **Filtering**: Sort/Filter students by Gender, Class, or Name/NIS.
- **Class Schedules**: Manage weekly lesson timetables.

### 📝 Attendance System
- **Digital Attendance Sheet**: Mark students as *Hadir* (Present), *Izin* (Permitted), *Sakit* (Sick), or *Alpha* (Absent).
- **History & Reports**: Generate reports for specific classes or dates (Recapitulasi).
- **Validation**: Prevents duplicate daily entries while allowing updates.

### 📰 News & Announcements
- **Public Portal**: Publish school news and announcements visible on the landing page.
- **Rich Media**: Support for image uploads in news posts.

## 🛠 Technology Stack

- **Backend**: Python (Flask)
- **Database**: MySQL / MariaDB
- **Frontend**: HTML5, Jinja2 Templates, Vanilla JavaScript
- **Styling**: Tailwind CSS (CDN), Google Fonts (Plus Jakarta Sans), Material Symbols
- **Security**: Flask-WTF, Werkzeug Security

## 🚀 Installation & Setup

### Prerequisites
- Python 3.x installed.
- MySQL Server installed and running.
- Pip (Python Package Manager).

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/sistem-kehadiran.git
cd sistem-kehadiran
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Database Configuration
1.  Open your MySQL client (e.g., PHPMyAdmin, DBeaver).
2.  Create a new database named `sistem_kehadiran`.
3.  Import the schema (if provided in `database/`) or verify the table structure manually matches the queries in `app.py`.
4.  **Note**: The default credentials in `app.py` are:
    - Host: `127.0.0.1`
    - User: `root`
    - Password: `` (Empty)
    - DB: `sistem_kehadiran`

### 4. Environment Variables (Recommended)
For production security, set the following environment variables:
```bash
# Windows PowerShell
$env:SECRET_KEY = "your-super-long-random-secret-key"
$env:FLASK_DEBUG = "False"

# Linux/Mac
export SECRET_KEY="your-super-long-random-secret-key"
export FLASK_DEBUG="False"
```
*If not set, the app defaults to a dev key and `DEBUG=False`.*

### 5. Run the Application
```bash
python app.py
```
Access the application at: `http://127.0.0.1:5000`

## 📁 Project Structure

```text
KP Sistem kehadiran/
├── app.py                  # Main Application Logic
├── requirements.txt        # Python Dependencies
├── static/                 # CSS, JS, Uploaded Images
│   ├── css/
│   ├── js/                 # Feature-specific JavaScript
│   └── uploads/            # Dynamic content (News/Profiles)
└── templates/              # HTML Templates (Jinja2)
    ├── admin.html          # Dashboard
    ├── login.html          # Auth Page
    ├── catat_kehadiran.html# Attendance Form
    └── ...
```

## 🔒 Security Best Practices
- **Never** commit `app.py` with real production database passwords.
- **Always** use `HTTPS` in production.
- **Change** the `SECRET_KEY` env variable to a strong random string.

## 🤝 Contributing
1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.
