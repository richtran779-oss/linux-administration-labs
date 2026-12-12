
# Day 1 – Command Reference

## 1. pwd

```bash
pwd
```

Purpose: Display the current working directory.

My observation:
My current directory was `/home/linuxrichtran`.

## 2. ls -la

```bash
ls -la
```

Purpose: List files and directories, including hidden entries and permissions.

## 3. find

```bash
find /etc -name "*.conf" 2>/dev/null | head -20
```

Purpose: Find configuration files ending in `.conf`.

## 4. df -h

```bash
df -h
```

Purpose: Display filesystem capacity, used space and available space.

## 5. du -sh

```bash
du -sh /var/log
```

Purpose: Display the total disk usage of `/var/log`.

Important distinction:

- `df` → Filesystem capacity.
- `du` → Directory and file usage.

