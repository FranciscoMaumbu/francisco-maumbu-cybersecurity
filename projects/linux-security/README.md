# Project 02: Linux Security and File Permissions

## Project Overview

This project explores basic Linux security concepts, focusing on file permissions, user access, and command-line operations.

Linux is widely used in cybersecurity, system administration, and security operations.

## 1. Linux Commands

The following commands are commonly used to manage files and directories:

| Command | Description |
|---|---|
| pwd | Displays the current directory |
| ls | Lists files and directories |
| cd | Changes directories |
| mkdir | Creates a directory |
| touch | Creates an empty file |
| cat | Displays file contents |
| chmod | Changes file permissions |
| whoami | Displays the current user |

## 2. File Permissions

Linux uses three main permission categories:

- Owner: The user who owns the file.
- Group: Users belonging to the file's group.
- Others: All other users.

The three basic permissions are:

- Read (r)
- Write (w)
- Execute (x)

## 3. Security Example

The command below gives the file owner read and write permissions, while removing all permissions from the group and other users:

```bash
chmod 600 confidential.txt
```

This helps restrict access to sensitive files.

## 4. Security Best Practices

- Apply the principle of least privilege.
- Avoid unnecessary administrator privileges.
- Use strong authentication.
- Review file permissions regularly.
- Protect sensitive information.

## 5. Skills Demonstrated

- Linux Fundamentals
- Command-Line Operations
- File Permissions
- Access Control
- Basic System Security

## Conclusion

Understanding Linux permissions is an important foundation for protecting files, managing access, and maintaining secure systems.

**Author:** Francisco Maumbu  
**Project:** Cybersecurity Portfolio  
**Status:** Foundational Learning Project
