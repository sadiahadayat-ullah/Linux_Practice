# Linux File Operations

This section contains commands used to view and work with file contents.

## 1. cat

Displays the contents of a file.

### Syntax

```bash
cat filename
```

### Example

```bash
cat notes.txt
```

### Output

```text
This is an example of text file.
```

---

## 2. echo

Displays text in the terminal.

### Syntax

```bash
echo "text"
```

### Example

```bash
echo "Hello Linux"
```

### Output

```text
Hello Linux
```

### Writing to a file

```bash
echo "Hello Linux" > notes.txt
```

This writes the text into `notes.txt`. If the file already contains content, `>` replaces it.

---

## 3. wc

Counts lines, words and bytes in a file.

### Syntax

```bash
wc filename
```

### Example

```bash
wc notes.txt
```

### Count Lines

```bash
wc -l notes.txt
```

### Count Words

```bash
wc -w notes.txt
```

### Count Characters

```bash
wc -m notes.txt
```

---

