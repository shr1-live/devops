## 2.1 Locate

This command is used to locate a file in the Linux file system

**Syntax**
```bash
locate file_name.extension
```

**Example**
```bash
locate city.txt
```

#### Note
> This command uses a `db` from which it finds the file, if we have created a new file and trying to locate that file there is a high chance that we are not able to locate as the `db` is not updated in that case we can update the db using the below command

```bash
updatedb
```
This command can be executed by root

## 2.2 Find

This command is to find a file in a specific directory with a name

**Syntax**
```bash
find directory_path -name file_name
```

**Example**
```bash
find /home/archit -name city.txt
```

