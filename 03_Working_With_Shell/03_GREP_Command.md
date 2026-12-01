
This command is used to search pattern and print matching lines within a file

**We have a file called `sample.txt` with following content**
```bash
cat sample.txt
```

Output
```txt
This is the first line.
Followed by the second line.
And the third line.
The fourth line has CAPITAL LETTERS
The fifth line does not want to be printed
```

**Syntax**
```bash
grep search_text file_name
```

Example 1: Search the word `second` in the `sample.txt` file
```bash
grep second sample.txt
```

Output
```bash
Followed by the second line.
```

### NOTE
> The `grep` command is case sensitive if you want to search use `-i` flag

```bash
grep -i capital sample.txt
```

Output
```txt
The fourth line has CAPITAL LETTERS
```

### `-r` flag for recursive

```bash
grep -r "third line" /home/dev
```

Output
```txt
/home/dev/sample.txt:And the third line.
```

### `-v` Flag for searching that this key does not exist

```bash
grep -v "printed" sample.txt
```

Output
```txt
This is the first line.
Followed by the second line.
And the third line.
The fourth line has CAPITAL LETTERS
```
It printed all the lines who does not have text `"printed"` in it

### `-w` For exact match

```bash
grep -w "fo" sample.txt
```

Output
```txt
```
It does not print as there is no but if we don't use this keyword then lets see

Without `-w`
```bash
grep "fo" sample.txt
```

Output
```txt
The fourth line has CAPITAL LETTERS
```
as `fourth` has `fo`

### `-A` and `-B` command is used to print before and after lines as specified

```bash
grep -A1 'third' sample.txt
```

Output
```txt
And the third line.
The fourth line has CAPITAL LETTERS
```
