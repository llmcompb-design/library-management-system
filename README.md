# Library Management System

A comprehensive library management system with three distinct user roles: Student, Author, and Librarian.

## 📋 Project Overview

This Library Management System is designed to streamline library operations with role-based access control. The system allows students to borrow books, authors to submit books, and librarians to manage the entire collection.

## 🎯 Features

### 🎓 Student Role
- Browse available books in the catalog
- Search books by title, author, or category
- Borrow books with automatic due date assignment
- View borrowing history and current loans
- Return books
- Renew borrowed books (if eligible)
- Check and pay fines for overdue books
- Reserve books that are currently unavailable

### ✍️ Author Role
- Submit new book proposals with metadata
- Upload book manuscripts and cover images
- Track submission status (pending/approved/rejected)
- Receive notifications about book status changes
- View statistics on published books
- Update book information after publication
- Manage author profile

### 📚 Librarian Role
- Manage book inventory (add/edit/delete books)
- Approve or reject book submissions from authors
- Manage user accounts (students, authors)
- Process book borrowings and returns
- Generate reports (borrowing statistics, popular books, overdue books)
- Manage fines and penalties
- Set system configurations (borrowing limits, fine rates)
- Handle book reservations

## 🛠️ Tech Stack

- **Language**: Python 3.8+
- **Web Framework**: Flask / Django (TBD)
- **Database**: SQLite (dev) / PostgreSQL (prod)
- **Frontend**: HTML, CSS, JavaScript
- **Authentication**: JWT tokens with role-based access
- **Testing**: pytest, unittest
- **Version Control**: Git & GitHub

## 📁 Project Structure

```
library-management-system/
├── src/
│   ├── student/           # Student module (Member 1)
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── services.py
│   │   └── tests/
│   ├── author/            # Author module (Member 2)
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── services.py
│   │   └── tests/
│   ├── librarian/         # Librarian module (Member 3)
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── services.py
│   │   └── tests/
│   ├── shared/            # Shared components
│   │   ├── database.py
│   │   ├── auth.py
│   │   ├── utils.py
│   │   └── models.py
│   └── main.py            # Application entry point
├── docs/                  # Documentation
├── tests/                 # Integration tests
├── requirements.txt       # Python dependencies
├── .gitignore
├── README.md
└── CONTRIBUTING.md
```

## 🚀 Installation Instructions

### Prerequisites
- Python 3.8 or higher
- Git
- pip (Python package manager)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/llmcompb-design/library-management-system.git
   cd library-management-system
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scriptsctivate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up database**
   ```bash
   python src/shared/database.py --init
   ```

5. **Run the application**
   ```bash
   python src/main.py
   ```

6. **Access the system**
   - Open browser and go to: `http://localhost:5000`

## 👥 Team Member Responsibilities

| Member | Module | Responsibilities |
|--------|--------|-----------------|
| **Member 1** | Student | Student auth, book browsing/search, borrowing/returning, student dashboard, fine handling |
| **Member 2** | Author | Author registration, book submission, author dashboard, status tracking, notifications |
| **Member 3** | Librarian | Admin panel, inventory management, user management, reporting, system config |

### Detailed Responsibilities

#### Member 1: Student Module
- Develop student registration and authentication
- Implement book catalog browsing and search functionality
- Create borrowing and returning systems with due dates
- Develop student dashboard with current loans and history
- Handle fine calculations and payment processing
- Implement book reservation system

#### Member 2: Author Module
- Develop author registration and authentication
- Implement book submission workflow
- Create author dashboard with submission tracking
- Develop notification system for status updates
- Handle book statistics and analytics
- Manage author profile updates

#### Member 3: Librarian Module
- Develop librarian authentication and admin panel
- Implement book inventory management (CRUD)
- Create user management system (students/authors)
- Develop approval workflow for book submissions
- Create reporting and analytics dashboard
- Handle system configuration and settings

## 🌿 Branch Strategy

| Branch Pattern | Purpose | Owner |
|---------------|---------|-------|
| `main` | Production-ready code | All |
| `develop` | Integration branch | All |
| `feature/student-*` | Student module features | Member 1 |
| `feature/author-*` | Author module features | Member 2 |
| `feature/librarian-*` | Librarian module features | Member 3 |
| `bugfix/*` | Bug fixes | Any |
| `hotfix/*` | Critical fixes | Any |

## 🤝 Contribution Guide

Please read our [CONTRIBUTING.md](CONTRIBUTING.md) file for detailed contribution guidelines, including:
- Branch naming conventions
- Commit message format
- Pull request process
- Code review guidelines

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Contact

For questions or support, please open an issue in the GitHub repository.
