# Linux Wildcards

This section contains Linux wildcards used to match files or directories.

## 1. *

Matches zero or more characters.

### Syntax

```bash
command*.extension
```

### Example

```bash
ls*.txt
```

This displays all files ending with `.txt`.

---

## 2. ?

Matches exactly one character.

### Syntax

```bash
command?.extension
```

### Example

```bash
ls file?.txt
```

This can match files such as `file1.txt` or `file2.txt`.

---
