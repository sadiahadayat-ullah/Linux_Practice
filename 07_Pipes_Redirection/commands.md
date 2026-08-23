# Linux Pipes and Redirection

This section contains Linux commands and operators used to redirect output and connect commands.

## 1. >

Redirects command output to a file.


### Syntax

```bash
command > filename
```

### Example

```bash
echo "Hello Linux" > notes.txt
```

This writes the text to `notes.txt`. If the file already contains content, `>` replaces it.


---

## 2. >>

Appends command output to a file.

### Syntax

```bash
command >> filename
```

### Example

```bash
echo "Hello Linux" >> notes.txt
```

This adds the text to the end of `notes.txt` without replacing its existing content.


---

## 3. | (Pipe)

Sends the output of one command to the other.

### Syntax

```bash
command1 | command2
```

### Example

```bash
ls | less
```

This sends the output of `ls` to `less` allowing you to view the output one screen at a time. 


---

## 4. Pipe with wc

Uses a pipe to send command output to `wc`.

### Example

```bash
ls | wc -l
```

This count the number of entries displayed by `ls`.


---
