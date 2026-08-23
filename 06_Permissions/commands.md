# Linux Permissions

This section contains Linux commands used to manage file and directory permissions.

## 1. chmod

Changes the permission of a file or directory.

### Syntax 

```bash
chmod permissions filename
```

### Example

```bash
chmod 755 script.sh
```

This changes the permissions of `script.sh`.

### Add Execute Permission

```bash
chmod +x script.sh
```

This adds execute permission to `script.sh`.
### Remove Execute Permission

```bash
chmod -x script.sh
```

This removes execute permission from `script.sh`.

---

## 2. ls -l

Displays deatiled information about files and directories, including their permissions. 

### Syntax

```bash
ls -l
```

### Example

```bash
ls -l
```

### Output

```text
-rw-r--r-- 1 user user 120 Aug 15 11:00 notes.txt
```

The first part, `-rw-r--r--`, shows the file permission. 

---
