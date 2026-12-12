
# Day 1 – Linux Filesystem & Navigation

## 1. Learning Objectives

- Understand the Linux filesystem hierarchy.
- Navigate directories using Linux commands.
- Locate configuration files and system logs.
- Investigate disk usage.
- Understand basic Linux troubleshooting.

## 2. Key Concepts

| Directory | Purpose |
|---|---|
| / | Root directory |
| /home | Personal directories for users |
| /etc | System and application configuration |
| /var | Variable data |
| /var/log | System and application logs |
| /tmp | Temporary files |
| /usr | Applications and system utilities |
| /root | Home directory of the root user |

## 3. Important Commands

- `pwd` – Print Working Directory.
- `ls -la` – List directory contents, including hidden files.
- `cd /` – Navigate to the root directory.
- `find` – Search for files and directories.
- `journalctl` – Query systemd journal logs.
- `df -h` – Check filesystem capacity and available space.
- `du -sh` – Check total disk usage of a directory.

## 4. Security Concepts

- `/etc/passwd` contains user account information.
- `/etc/shadow` contains password hashes and related information.
- `/etc/group` contains group information.
- `/etc/sudoers` defines sudo authorization policies.

Authentication = Verify identity.

Authorization = Determine access permissions.

## 5. Troubleshooting Workflow

When a Linux server runs out of disk space:

1. Check filesystem capacity using `df -h`.
2. Investigate directory usage using `du`.
3. Identify large files.
4. Investigate the root cause.
5. Apply an appropriate fix.
6. Verify that the system works correctly.

## 6. What I Learned

- Linux uses a hierarchical filesystem.
- `/etc` stores important configuration files.
- `/var/log` contains system and application logs.
- `df` and `du` have different purposes.
- Engineers should investigate before deleting files.

## 7. Technical English Vocabulary

| English | Vietnamese |
|---|---|
| Filesystem | Hệ thống tập tin |
| Configuration | Cấu hình |
| Authentication | Xác thực |
| Authorization | Phân quyền |
| Disk usage | Dung lượng đã sử dụng |
| Available space | Dung lượng còn trống |
| Root cause | Nguyên nhân gốc rễ |
| Troubleshooting | Xử lý sự cố |

## 8. Environment

- OS: Ubuntu on WSL
- Shell: Bash
- Learning topic: Linux Administration

## 9. Reflection

What did I understand well?

What do I need to practise more?

What questions do I still have?

