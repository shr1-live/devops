IO Redirection means sending the **output** of a command somewhere other than the screen, usually into a file.

Every command in Linux has 3 data streams:

| Stream | Name | Number | Default |
|--------|------|--------|---------|
| Input | `stdin` (Standard Input) | `0` | Keyboard |
| Output | `stdout` (Standard Output) | `1` | Screen |
| Error | `stderr` (Standard Error) | `2` | Screen |

- **stdout** = the normal result of a command
- **stderr** = the error messages of a command

By default both are printed on the screen. With redirection we can send them to a file.

## 01. Rewrite `>`

This operator sends the output of a command into a file.

- If the file does not exist, it **creates** the file
- If the file already exists, it **removes the old content** and writes the new output

**Syntax**
```bash
command > file_name
```

**Example**
```bash
echo "Hello World" > greeting.txt
cat greeting.txt
```

Output
```txt
Hello World
```

Now run another `echo` command with the same file
```bash
echo "Good Morning" > greeting.txt
cat greeting.txt
```

Output
```txt
Good Morning
```
The old line `Hello World` is gone. The file was **rewritten**.

#### Note
> Be careful with `>`. If you use it on an important file by mistake, the old content is lost and cannot be recovered.

## 02. Append `>>`

This operator also sends the output of a command into a file, but it **adds the output at the end** of the file. The old content is kept.

- If the file does not exist, it **creates** the file
- If the file already exists, it **adds new lines at the bottom**

**Syntax**
```bash
command >> file_name
```

**Example**
```bash
echo "Line one" >> notes.txt
echo "Line two" >> notes.txt
echo "Line three" >> notes.txt
cat notes.txt
```

Output
```txt
Line one
Line two
Line three
```
All three lines are kept because `>>` **appends** and does not rewrite.

## 03. Rewrite Error `2>`

The `>` operator only saves the **normal output** (`stdout`). Error messages are still printed on the screen.

To save **error messages** (`stderr`) into a file we use `2>`. Here `2` is the number of the error stream.

- If the file does not exist, it **creates** the file
- If the file already exists, it **removes the old content**

**Syntax**
```bash
command 2> file_name
```

**Example**

Try to list a file that does not exist
```bash
ls missing_file.txt
```

Output
```txt
ls: cannot access 'missing_file.txt': No such file or directory
```

Now save this error into a file
```bash
ls missing_file.txt 2> error.txt
```

Output
```txt
```
Nothing is printed on the screen because the error went into `error.txt`

```bash
cat error.txt
```

Output
```txt
ls: cannot access 'missing_file.txt': No such file or directory
```

#### Note
> `>` and `1>` are the same thing. `1` is the number of the output stream and it is the default, so we usually skip it.

## 04. Append Error `2>>`

This operator saves **error messages** into a file and **adds them at the end**. The old errors are kept.

**Syntax**
```bash
command 2>> file_name
```

**Example**
```bash
ls file_one.txt 2>> error.txt
ls file_two.txt 2>> error.txt
cat error.txt
```

Output
```txt
ls: cannot access 'file_one.txt': No such file or directory
ls: cannot access 'file_two.txt': No such file or directory
```
Both errors are kept in the file.

### Save output and error in separate files

We can use both operators in the same command

```bash
ls sample.txt missing_file.txt > output.txt 2> error.txt
```

```bash
cat output.txt
```

Output
```txt
sample.txt
```

```bash
cat error.txt
```

Output
```txt
ls: cannot access 'missing_file.txt': No such file or directory
```

### Save output and error in the same file `2>&1`

`2>&1` means "send the errors (`2`) to the same place as the output (`1`)"

```bash
ls sample.txt missing_file.txt > all.txt 2>&1
cat all.txt
```

Output
```txt
ls: cannot access 'missing_file.txt': No such file or directory
sample.txt
```

#### Note
> The order matters. Write `> file 2>&1`, not `2>&1 > file`. The second one will still print errors on the screen.

### Hide errors with `/dev/null`

`/dev/null` is a special file that throws away everything written to it. It is useful when we do not want to see error messages.

```bash
find / -name city.txt 2> /dev/null
```
This searches the full system but hides all the `Permission denied` errors, so only the real results are shown.

## 05. Pipe `|`

A pipe sends the **output of one command** as the **input of the next command**. It connects commands together like a chain.

Redirection (`>`) sends output to a **file**. A pipe (`|`) sends output to **another command**.

**Syntax**
```bash
command_one | command_two
```

**Example 1:** Show only the lines with the word `line` from the output of `cat`
```bash
cat sample.txt | grep line
```

Output
```txt
This is the first line.
Followed by the second line.
And the third line.
The fourth line has CAPITAL LETTERS
The fifth line does not want to be printed
```

**Example 2:** Count the number of files in a directory
```bash
ls /etc | wc -l
```

Output
```txt
198
```
`ls` gives the list of files and `wc -l` counts the lines. (Your number may be different.)

**Example 3:** See a long output page by page
```bash
ls -l /etc | less
```
Press `q` to exit `less`.

**Example 4:** Use more than one pipe
```bash
cat sample.txt | grep line | wc -l
```

Output
```txt
5
```
`cat` reads the file, `grep` keeps the lines with `line`, and `wc -l` counts them.

### Pipe with redirection

We can use a pipe and redirection together

```bash
cat sample.txt | grep -i capital > result.txt
cat result.txt
```

Output
```txt
The fourth line has CAPITAL LETTERS
```

#### Note
> A pipe only passes the **normal output** (`stdout`). Error messages still go to the screen. To also pass the errors, use `2>&1` before the pipe: `command 2>&1 | grep text`

## Quick Summary

| Operator | What it does |
|----------|-------------|
| `>` | Save output to a file (rewrite) |
| `>>` | Save output to a file (append) |
| `2>` | Save errors to a file (rewrite) |
| `2>>` | Save errors to a file (append) |
| `> file 2>&1` | Save output and errors to the same file |
| `2> /dev/null` | Hide errors |
| `\|` | Send output of one command to another command |
