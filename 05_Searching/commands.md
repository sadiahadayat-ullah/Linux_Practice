# Linux Searching

This section contains Linux commands used to search for files and directories.

## 1. find

Searches for files or directories based on specified conditions.

### Syntax

```bash
find path -name "filename"
```

### Example

```bash
find . -name "notes.txt"
```

This searches for `notes.txt` in the current directory and its subdirectories.

---

## 2. grep

Searches for a specific text pattern inside files. 

### Syntax

```bash
grep "pattern" filename
```

### Example

```bash
grep "Linux" notes.txt
```

This searches for the word `Linux` inside `notes.txt`and displays the matching lines.

---


