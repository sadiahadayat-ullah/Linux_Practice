# Linux Viewing Files

This section contains commands used to view the contents of files.

## 1. head

Displays the beginning of a file.

### Syntax

```bash
head filename
```

### Example

```bash
head notes.txt
```

### Displays Specific Number of Lines

```bash
head -5 notes.txt
```

This displays the first five lines of a file.

---

## 2. tail

Displays the end of a file.

### Syntax

```bash
tail filename
```

### Example

```bash
tail notes.txt
```

### Displays Specific Number of Lines

```bash
tail -5 notes.txt
```

This displays the last five lines of a file.

---

## 3. less

Displays the contents of a file one screen at a time. 

### Syntax

```bash
less filename
```

### Example

```bash
less notes.txt
```

Use the arrow keys to scroll through the file.

Press `q` to exit. 
