# 🔐 Secure Login System

A modern cybersecurity web application demonstrating secure user authentication, password protection, input validation, session management, SQL injection protection, and optional Two-Factor Authentication (2FA).

---

## 📌 Project Overview

Authentication is one of the most important components of web security. Poorly implemented login systems can expose users to attacks such as:

- Password theft
- SQL Injection
- Brute-force attacks
- Session hijacking
- Unauthorized account access

This project demonstrates how a secure login system can be designed using common cybersecurity principles.

The application provides user registration, secure login, password-strength validation, session management, logout functionality, and optional 2FA.

---

## ✨ Features

### 👤 User Registration

Users can create an account using:

- Full Name
- Email Address
- Password
- Confirm Password

The system validates the submitted information before creating an account.

---

### 🔐 Password Security

The system demonstrates secure password handling.

Passwords should be stored using secure hashing algorithms such as:

- bcrypt
- Argon2

Passwords should **never be stored as plain text**.

The interface also includes a password-strength indicator:

- 🔴 Weak
- 🟡 Medium
- 🟢 Strong

---

### 🛡️ Input Validation

The application validates user input including:

- Email format
- Password length
- Password complexity
- Confirm-password matching
- Empty fields

Example:

```text
Password must contain at least 8 characters.
