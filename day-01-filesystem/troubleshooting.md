
# Day 1 – Troubleshooting Scenarios

## Scenario 1: Linux filesystem is almost full

### Problem

A production server has 98% disk usage.

### Investigation

```bash
df -h
du -sh /var/log
```

### Findings

In this hypothetical scenario:

- Filesystem capacity: 100 GB
- Used space: 98 GB
- Available space: 2 GB
- `/var/log`: 65 GB

### Possible Root Cause

Excessive log generation.

### Next Actions

1. Identify the largest log files.
2. Investigate which application generates them.
3. Check log rotation and retention policies.
4. Apply an appropriate fix.
5. Verify disk usage and application health.

### Lesson Learned

Never delete log files without understanding why they are growing.

Note: These figures are a hypothetical training scenario, not measured results from my WSL machine.

