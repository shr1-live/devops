## 1. View File Size

### Option 1

This command is used to determine the size of a file in `kb`
```bash
du -sk file_name
```

Output
```txt
10000
```

### Option 2

This command provides a better readable file size in `mb`
```bash
du -sh file_name
```

Output
```txt
10M file_name
```

### Option 3

This command is a familiar command in which we can provide a flag `-f` to see the file size in `mb`
```bash
ls -lh file_name
```

Output
```txt
-rw------- 1 root root 11M Oct 12 18:33 file_name
```

## 2. Archive Files

The **`tar -cf`** command creates a new, uncompressed archive file (commonly called a "tarball") from one or more files or directories. 
### 2.0 Syntax

```bash
tar -cf archive_name.tar file_one file_two file_three
```
We need to provide all file name in space separated format

### 2.1 Archive a single directory

```bash
tar -cf backup.tar /home/user/documents
```
Bundles the entire `documents` folder into `backup.tar`

### 2.2 Archive multiple files and folders at once

```bash
tar -cf project.tar index.html style.css images/
```
Combines two files and folder into `project.tar`

## 3. View list of files inside Tar

```bash
tar -tf file_name.tar
```

## 4. Extract files from Tar

```bash
tar -xf file_name.tar
```

## 5. Compression for tar

```bash
tar -zcf file_name.tar file_one file_two file_three
```

## 6. Different Compression

![[Pasted image 20261125005834.png]]
