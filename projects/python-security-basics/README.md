# Project 04: Python for Cybersecurity

## Project Overview

This project introduces Python programming concepts and demonstrates how Python can be used to support basic cybersecurity tasks.

Python is widely used in security automation, log analysis, threat detection, and incident response.

## 1. Python Fundamentals

Some important Python concepts include:

- Variables
- Data Types
- Conditional Statements
- Loops
- Functions
- Lists
- Dictionaries

## 2. Example: Failed Login Detection

The following Python script analyzes a fictional list of login attempts and identifies usernames with multiple failed attempts.

```python
login_attempts = [
    {"username": "admin", "status": "failed"},
    {"username": "john", "status": "success"},
    {"username": "admin", "status": "failed"},
    {"username": "mary", "status": "success"},
    {"username": "admin", "status": "failed"}
]

failed_logins = {}

for attempt in login_attempts:
    if attempt["status"] == "failed":
        username = attempt["username"]
        failed_logins[username] = failed_logins.get(username, 0) + 1

for username, count in failed_logins.items():
    if count >= 3:
        print(f"Suspicious activity detected: {username} - {count} failed attempts")
```

## 3. Expected Output

```text
Suspicious activity detected: admin - 3 failed attempts
```

## 4. Cybersecurity Applications

Python can help security professionals:

- Analyze authentication logs.
- Identify suspicious login patterns.
- Automate repetitive security tasks.
- Process security-related data.
- Support incident investigations.

## 5. Skills Demonstrated

- Python Fundamentals
- Conditional Statements
- Loops and Dictionaries
- Basic Security Automation
- Failed Login Analysis

## Conclusion

Python is a powerful programming language for cybersecurity professionals. Learning Python provides a foundation for building automation tools and analyzing security events.

**Author:** Francisco Maumbu  
**Project:** Cybersecurity Portfolio  
**Status:** Foundational Learning Project
