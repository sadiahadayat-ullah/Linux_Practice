# Linux File and Directory Management

This section contains Linux file and directory management commands used for management and working with the terminal.

## 1. cp

Copies files or directories.

### Syntax

```bash
cp source destination
```

### Example

```bash
cp file.txt backup.txt
```

This creates a copy of `file.txt` named `backup.txt`.

---

## 2. mv

Moves files or directories from one location to another. It can also rename files or directories.

### Syntax

```bash
mv source destination
```

### Move Example

```bash
mv file.txt Documents/
```

This moves `file.txt` into `Documents` directory.

### Rename Example

```bash
mv old_name new_name
```

This renames `old_name` to `new_name`.

---

## 3. rm

Remove files.

### Syntax

```bash
rm filename
```

### Example

```bash
rm notes.txt
```

This removes the `notes.txt` file.

---

## 4. rmdir

Removes an empty directory.

### Syntax

```bash
rmdir directory_name
```

### Example

```bash
rmdir test
```

This removes the `test` directory if it is empty.

---

## 5. rm -r

Removes a directory and its contents recursively.

### Syntax

```bash
rm -r directory_name
```

### Example

```bash
rm -r projects
```

This removes the `project` directory and the files or directories inside it.

---

## 6. rm -i

Removes a file after asking for confirmation.

### Syntax

```bash
rm -i filename
```

### Example

```bash
rm -i notes.txt
```

Linux will ask for confirmation before deleting the file.

---

## 7. rm -ri

Removes a directory and its content recursively while asking for confirmation.

### Syntax

```bash
rm -ri directory_name
```

### Example

```bash
rm -ri projects
```

Linux asks for confirmation before removing the files and directories inside `projects`.

---

## 8. cp -r

Copies a directory and its contents recursively.

### Syntax

```bash
cp -r source_directory destination_directory
```

### Example

```bash 
cp -r projects backup
```

This copies the `projects` directory and everything inside it into `backup`.

---

## 9. file

Determines the type of a file.

### Syntax

```bash
file filename
```

### Example

```bash
file notes.txt
```

### Output

```text
notes.txt: ASCII text
```

---


