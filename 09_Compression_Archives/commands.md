# Linux Compression & Archives

This section contains Linux commands used to compress and extract files and directories.

## 1. zip

Creates a compressed ZIP archive.

### Syntax

```bash
zip archive_name.zip file_name
```

### Example

```bash
zip backup.zip notes.txt
```

This creates a ZIP archievd name `backup.zip` containing `notes.txt`.

---

## 2. unzip

Extracts files from a ZIP archive.

### Syntax

```bash
unzip archive_name.zip
```

### Example

```bash
unzip backup.zip
```

This extracts the files from `backup.zip` into the current directory.

---

## 3. tar

Creates and extracts `.tar` archives.

### Syntax

```bash
tar [options] archive_name.tar files
```

### Create an Archive

```bash
tar -cf archive.tar notes.txt
```

This creates an archive named `archive.tar` containing `notes.txt`.

### Extract an Archive

```bash
tar -xf archive.tar
```

This extracts the content of `archive.tar`.

---

## 4. tar.gz

Creates and extracts compressed `tar.gz` archives.

### Create a Compressed Archive

```bash
tar -czf backup.tar.gz folder/
```

This creates a compressed archive named `backup.tar.gz`.

### Extract a Compressed Archive

```bash
tar -xzf backup.tar.gz
```

This extracts the content of `backup.tar.gz`.

---
