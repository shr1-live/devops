# User Permissions

In Linux:

- Every **file** has an owner (a **user**).
- Every program that runs (a **process**) also runs as some user.
- Every user belongs to one or more **groups**.

Linux uses these three things (user, group, permissions) to decide **who can do what**.

![[Pasted image 20261123124059.png]]

> [!tip] Think of it like an office
> - **User** = one employee (e.g. `mayur`).
> - **Group** = a team (e.g. `developer`).
> - **Permissions** = which rooms each person or team is allowed to enter.

In the examples below we use one user `mayur` and one group `developer`.

## What is an Account

- Every person or program that uses Linux has a **user account**.
- The account stores the **username** and **password** used to log in.
- Each account also has a number called **UID** (User ID). No two users have the same UID.
- The `root` user (the admin) always has **UID 0**.
- All accounts are listed in the file `/etc/passwd`, **one line per user**.

![[Pasted image 20261123124914.png]]

![[Pasted image 20261123124941.png]]

```shell
cat /etc/passwd
```

Example line from `/etc/passwd`:

```txt
mayur:x:1002:1002:Mayur:/home/mayur:/bin/bash
```

| Part | Value | Meaning |
|---|---|---|
| 1 | `mayur` | Username |
| 2 | `x` | Password is stored in `/etc/shadow` (see below) |
| 3 | `1002` | UID (user ID) |
| 4 | `1002` | GID of the primary group |
| 5 | `Mayur` | Comment / full name |
| 6 | `/home/mayur` | Home directory |
| 7 | `/bin/bash` | Login shell |

### Types of Account

| Type | Who | UID (Ubuntu) | Example |
|---|---|---|---|
| **User account** | Real people who log in | `1000` and above | `mayur`, `fiftyfive` |
| **Superuser** | The admin, can do anything | `0` | `root` |
| **System account** | Created when Linux is installed, used by the OS itself | `1` to `999` | `sshd`, `mail` |
| **Service account** | Created when you install a service, so the service does not run as root | below `1000` | `nginx`, `mysql` |

- System and service accounts are not for humans. They usually have no home directory and cannot log in.
- The UID ranges are set in `/etc/login.defs`.

## Where passwords are stored: `/etc/shadow`

- Passwords are **not** kept in `/etc/passwd`. The `x` there means "look in `/etc/shadow`".
- `/etc/shadow` stores the password in a scrambled form (a **hash**), not as plain text.
- Everyone can read `/etc/passwd`, but **only root** can read `/etc/shadow`. This keeps passwords safe.
- Groups work the same way: `/etc/group` (everyone can read) and `/etc/gshadow` (root only).

```bash
ls -l /etc/passwd /etc/shadow   # compare who can read each file
sudo cat /etc/shadow            # needs root
```

Example line from `/etc/shadow`:

```txt
mayur:$y$j9T$abc...xyz:20415:0:99999:7:::
```

- First part: username. Second part: the hashed password.
- If the password part starts with `!`, the account is **locked** (password login is blocked).

## Groups

- A **group** is a collection of users, like a team.
- It lets you give permissions to many users at once. Example: give the `developer` group access to a project folder, and every developer gets it.
- Each group has a number called **GID** (Group ID).
- All groups are listed in `/etc/group`.

![[Pasted image 20261123125349.png]]

![[Pasted image 20261123125430.png]]

```shell
cat /etc/group
```

Example line from `/etc/group`:

```txt
developer:x:1001:mayur,archit
```

Meaning: group name `developer`, GID `1001`, members `mayur` and `archit`.

**Primary vs secondary group:**

| | Primary group | Secondary groups |
|---|---|---|
| How many | Exactly **one** per user | Zero or more |
| Where it is stored | GID field in `/etc/passwd` | Member list in `/etc/group` |
| Used for | Group owner of **new files** you create | Extra access (e.g. `sudo`, `docker`, `developer`) |

On Ubuntu, creating user `mayur` also creates a group called `mayur` and makes it the primary group of `mayur`.

## Who am I?

```bash
whoami          # mayur
id              # uid=1002(mayur) gid=1002(mayur) groups=1002(mayur),1001(developer)
id archit       # same info for another user
groups          # mayur developer
groups archit
```

`getent` also shows a user or group. It works even when users come from a company login server, not only from the local files:

```bash
getent passwd mayur   # mayur:x:1002:1002:Mayur:/home/mayur:/bin/bash
getent group developer
```

## List Logged in users

`who` shows who is logged in right now, from which terminal, and since when.

```bash
who
# mayur    pts/0    2026-11-23 10:15
```

## Logged in History

`last` shows the history of logins, and when the system was rebooted.

```shell
last
```

## Sudo Command

- `sudo` = "**s**uper**u**ser **do**". It runs **one command as root**.
- It asks for **your own** password, not root's password.
- Only users allowed in the file `/etc/sudoers` can use `sudo`.
- Because of `sudo`, nobody needs to log in as `root` directly. Root login can even be turned off.

```bash
apt update          # Permission denied
sudo apt update     # works, runs as root
```

> [!warning] Never edit `/etc/sudoers` with a normal editor
> Always use `visudo`. It checks for mistakes before saving. One typo in this file can stop **everyone** from using `sudo`.

```bash
sudo visudo                            # edit /etc/sudoers safely
sudo visudo -f /etc/sudoers.d/mayur    # edit a separate rules file safely
```

The easiest way to give a user sudo rights on Ubuntu is to add them to the `sudo` group:

```bash
sudo usermod -aG sudo mayur
sudo -l          # show what you are allowed to run with sudo
```

## Switching users

| Command | What it does | Whose password? |
|---|---|---|
| `su mayur` | Become `mayur`. You stay in the same folder. | mayur's |
| `su - mayur` | Become `mayur` **and** go to their home folder with their settings. Use this one. | mayur's |
| `su -` | Become `root` | root's |
| `sudo -u mayur whoami` | Run just **one** command as `mayur` | **yours** |
| `sudo -i` | Become `root` | **yours** |
| `sudo -iu mayur` | Become `mayur` | **yours** |
| `exit` | Go back to the previous user | - |

> [!note] su vs sudo
> `su` asks for the **other user's** password. `sudo` asks for **your own** password.
> That is why `sudo` is preferred: nobody has to share the root password.

## Create User

```bash
sudo useradd mayur
```

On Ubuntu, plain `useradd` does **not** create a home folder and gives the user the basic `/bin/sh` shell. So usually you add options:

```bash
sudo useradd -m -s /bin/bash -c "Mayur Sharma" mayur
sudo useradd -m -s /bin/bash -G developer,docker mayur   # also add to groups
```

| Option | Meaning |
|---|---|
| `-m` | Create home folder `/home/mayur` |
| `-s /bin/bash` | Login shell |
| `-c "text"` | Full name / comment |
| `-G g1,g2` | Secondary groups |
| `-g group` | Primary group |
| `-u 1500` | Choose the UID yourself |

**Easier way (interactive):** `adduser` asks you questions (password, full name, ...) and does the setup for you.

```bash
sudo adduser mayur
```

| | `useradd` | `adduser` |
|---|---|---|
| Style | You pass options yourself | Asks you questions |
| Home folder + bash | Only if you add `-m -s /bin/bash` | Done automatically |
| Available on | Every Linux | Ubuntu / Debian |
| Best for | Scripts | Typing by hand |

## Set or Change a Password

```bash
passwd                  # change your own password
sudo passwd mayur       # set or reset mayur's password
sudo passwd -S mayur    # status: P = has password, L = locked, NP = no password
sudo chage -l mayur     # when the password was changed and when it expires
```

## Create Group

```bash
sudo groupadd developer
```

## How to append user to a group

```bash
sudo usermod -aG developer mayur
```

- `-G` = the group(s) to set.
- `-a` = **append** (add to the groups the user already has).

> [!warning] Never forget `-a`
> `sudo usermod -G developer mayur` (without `-a`) **replaces** all of mayur's groups with only `developer`.
> If mayur was in the `sudo` group, that is silently lost.
>
> ```bash
> # Before: mayur is in groups: mayur sudo docker
> sudo usermod -G developer mayur    # WRONG
> # After:  mayur is in groups: mayur developer   (sudo and docker are gone!)
> ```

Another way to add a user to a group:

```bash
sudo gpasswd -a mayur developer
```

> [!note] Group changes need a new login
> If `mayur` is already logged in, they do **not** get the new group until they log out and log in again (or runs `newgrp developer`).
> `id mayur` shows the new group right away, but plain `id` inside the old session does not.

## Modify a User

All of these use `usermod`:

| Command | What it does |
|---|---|
| `sudo usermod -aG docker mayur` | Add to a secondary group |
| `sudo usermod -g developer mayur` | Change the primary group |
| `sudo usermod -s /bin/zsh mayur` | Change the login shell |
| `sudo usermod -c "Mayur S" mayur` | Change the full name |
| `sudo usermod -d /data/mayur -m mayur` | Change home folder and move the files there |
| `sudo usermod -l mayank mayur` | Rename user `mayur` to `mayank` |
| `sudo usermod -L mayur` | **Lock** the account |
| `sudo usermod -U mayur` | **Unlock** the account |

About locking:

- `sudo passwd -l mayur` and `sudo passwd -u mayur` also lock and unlock.
- Locking only blocks **password** login. Mayur can still log in with an SSH key.
- To block **every** kind of login:
  - Change the shell to `nologin`: `sudo usermod -s /usr/sbin/nologin mayur`, or
  - Expire the account: `sudo usermod -e 1 mayur`

## Remove a User from a Group

```bash
sudo gpasswd -d mayur developer   # works on any Linux
sudo deluser mayur developer      # Ubuntu / Debian
```

Only the membership is removed. The user `mayur` and the group `developer` both still exist.

## Delete a User

```bash
sudo userdel mayur                     # deletes the account, KEEPS /home/mayur
sudo userdel -r mayur                  # also deletes /home/mayur
sudo deluser --remove-home mayur       # Ubuntu / Debian version of -r
```

- `userdel` fails if `mayur` is logged in or has programs running. Check with `ps -u mayur` and stop them first.
- Files mayur created **outside** the home folder are not deleted. In `ls -l` they now show a number (the old UID) instead of a name. Find them with `sudo find / -nouser`.

## Modify and Delete a Group

```bash
sudo groupmod -n devs developer   # rename group developer to devs
sudo groupdel developer           # delete the group
```

`groupdel` will not delete a group that is still some user's **primary** group. Change that user's primary group (or delete the user) first.

## Exercise

Create a group `developer` and a user `mayur`, then add `mayur` to `developer`. Use interactive mode to set the password and other details, and check that everything worked.

Step 1: Create the group
```bash
sudo groupadd developer
```

Step 2: Check the group was created
```bash
grep developer /etc/group # Output: developer:x:1001:
```

Step 3: Create the user
```bash
sudo adduser mayur
```

Step 4: Check the user was created
```bash
grep mayur /etc/passwd
```
Output
```txt
mayur:x:1002:1002:Mayur,404,9898123123,Kalindi:/home/mayur:/bin/bash
```

Step 5: Add the user to the group
```bash
sudo usermod -aG developer mayur
```

Step 6: Check the user is in the group. Secondary groups are shown in `/etc/group`, **not** in `/etc/passwd` (`/etc/passwd` only shows the primary group GID, `1002` above).
```bash
grep developer /etc/group # Output: developer:x:1001:mayur
id mayur                  # Output: ... groups=1002(mayur),1001(developer)
```

## Check Permissions of a file

`ls -l` shows the details of files, including their permissions.

![[Pasted image 20261123145328.png]]

Example:

```bash
ls -l notes.txt
# -rw-r----- 1 mayur developer 120 Nov 23 10:30 notes.txt
```

Reading it piece by piece:

| Part | Value | Meaning |
|---|---|---|
| File type | `-` | Regular file (`d` = directory) |
| Owner permissions (`u`) | `rw-` | mayur can read and write |
| Group permissions (`g`) | `r--` | members of developer can only read |
| Others permissions (`o`) | `---` | everyone else: nothing |
| Links | `1` | Number of hard links |
| Owner | `mayur` | User who owns the file |
| Group | `developer` | Group that owns the file |
| Size | `120` | Size in bytes |
| Date | `Nov 23 10:30` | Last modified |
| Name | `notes.txt` | File name |

![[Pasted image 20261123151522.png]]

Use `ls -ld folder` to see the permissions of the folder **itself** instead of the files inside it.

## Permission Types

![[Pasted image 20261123151922.png]]

### `r`, `w`, `x` mean different things on a folder

| | On a file | On a folder |
|---|---|---|
| `r` | Read what is inside the file | See the file names inside (`ls`) |
| `w` | Change the file | Create, delete or rename files inside it |
| `x` | Run it as a program | Go inside it (`cd`) and open files in it |

Examples:

- A folder with `r` but no `x`: `ls` shows the names, but you cannot `cd` into it or open the files.
- To **delete** a file you need `w` on the **folder**, not on the file. So if you have `w` on a folder, you can even delete other people's files in it (unless the sticky bit is set, see below).

## What Order Linux checks permissions

![[Pasted image 20261123152240.png]]

Linux checks in this order and **stops at the first match**:

1. Are you the **owner**? Use the owner bits. Stop.
2. Are you in the file's **group**? Use the group bits. Stop.
3. Otherwise use the **others** bits.

Example: file `----r--r--` owned by `mayur`. Mayur **cannot** read it, even though everyone else can, because mayur matches "owner" first and the owner bits are `---`.

`root` skips these checks completely and can read or change any file.

## Change File Permissions

Permissions can be written as numbers. Each letter has a value:

| Letter | Value |
|---|---|
| `r` | 4 |
| `w` | 2 |
| `x` | 1 |
| `-` | 0 |

Add them up for each part (owner, group, others):

```txt
rwx = 4+2+1 = 7
r-x = 4+0+1 = 5
--- = 0+0+0 = 0

rwx r-x ---  =  750
```

![[Pasted image 20261123152706.png]]

> [!warning] Mistake in the image
> The second `644` row is wrong. `rw-rw----` is `660`, not `644`.

```bash
chmod 750 app.sh     # rwxr-x---
chmod 644 notes.txt  # rw-r--r--
chmod 600 secret.txt # rw------- (only the owner can read and write)
```

**Symbolic mode** (letters instead of numbers):

- Who: `u` owner, `g` group, `o` others, `a` all
- Action: `+` add, `-` remove, `=` set exactly
- What: `r`, `w`, `x`

```bash
chmod u+x script.sh          # owner can now run it
chmod g-w notes.txt          # group can no longer write
chmod o= notes.txt           # others get nothing
chmod u=rwx,g=rx,o= app.sh   # same as chmod 750
chmod a+r notes.txt          # everyone can read
chmod -R g+w project/        # folder and everything inside it
```

> [!tip] Which one to use?
> - **Numbers** set all permissions at once: `chmod 644 notes.txt`
> - **Letters** change just one thing and keep the rest: `chmod u+x script.sh`

## Change Ownership

![[Pasted image 20261123153110.png]]

> [!warning] Correction to the image
> The image says "only the owner can change the ownership". That is not true on Linux.
> - Only **root** (with `sudo`) can change the **owner** of a file.
> - The owner can change only the **group**, and only to a group they are a member of.

```bash
sudo chown archit notes.txt               # change owner only
sudo chown archit:developer notes.txt     # change owner and group
sudo chown :developer notes.txt           # change group only
chgrp developer notes.txt                 # change group only (another command)
sudo chown -R mayur:developer project/    # folder and everything inside it
```

## Default permissions: `umask`

When you create a new file, what permissions does it get? `umask` decides.

- New files start from `666` (`rw-rw-rw-`). Files never get `x` automatically.
- New folders start from `777` (`rwxrwxrwx`).
- `umask` lists the permissions to **take away**.

Example with the usual umask `022`:

```txt
umask 022 means: take away w from group (2) and w from others (2)

New file:    rw-rw-rw-  minus group w, others w  =  rw-r--r--  (644)
New folder:  rwxrwxrwx  minus group w, others w  =  rwxr-xr-x  (755)
```

```bash
umask        # 0022
umask -S     # u=rwx,g=rx,o=rx
touch a.txt && ls -l a.txt   # -rw-r--r--
```

| umask | New file | New folder |
|---|---|---|
| `022` | `644` `rw-r--r--` | `755` `rwxr-xr-x` |
| `002` | `664` `rw-rw-r--` | `775` `rwxrwxr-x` |
| `077` | `600` `rw-------` | `700` `rwx------` |

> [!note]
> Think of umask as "remove these permissions", not as normal subtraction. For example, umask `033` gives a file `644`, not `633`, because files never had `x` to remove.

Running `umask 077` only changes it for the current terminal. To make it permanent, put the line in `~/.bashrc` or `~/.profile`.

## Special permissions

There are 3 extra permissions. They show up in the place of `x` in `ls -l`.

### 1. setuid (`s` in owner part)

The program runs **as the file's owner**, not as you.

```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x 1 root root ... /usr/bin/passwd
```

Why: `/etc/shadow` can only be changed by root. When mayur runs `passwd` to change their password, setuid makes it run as root, so it can update `/etc/shadow`.

Number: `4000` (e.g. `chmod 4755 file`)

### 2. setgid (`s` in group part)

Most useful on a **shared folder**: every new file inside gets the **folder's group**, not the creator's own group.

```bash
sudo mkdir /project
sudo chown :developer /project
sudo chmod 2775 /project         # or: sudo chmod g+s /project
ls -ld /project
# drwxrwsr-x 2 root developer ... /project
```

Now when mayur creates a file in `/project`, its group is `developer` (not `mayur`), so the whole team can use it.

Number: `2000`

### 3. sticky bit (`t` in others part)

On a folder: everyone can create files, but you can **delete only your own** files.

```bash
ls -ld /tmp
# drwxrwxrwt ... /tmp
```

Why: everyone can write in `/tmp`, but mayur must not be able to delete archit's files there.

Number: `1000` (e.g. `chmod 1777 folder` or `chmod +t folder`)

> [!note]
> A capital `S` or `T` means the special permission is set but the normal `x` is **not**. This is usually a mistake.

## Quick reference

| Task | Command |
|---|---|
| Who am I / my groups | `whoami`, `id`, `groups` |
| Create user | `sudo useradd -m -s /bin/bash mayur` or `sudo adduser mayur` |
| Set password | `sudo passwd mayur` |
| Switch user | `su - mayur`, `sudo -iu mayur`, `sudo -u mayur cmd` |
| Add to group | `sudo usermod -aG developer mayur` |
| Remove from group | `sudo gpasswd -d mayur developer` |
| Change shell | `sudo usermod -s /bin/zsh mayur` |
| Rename user | `sudo usermod -l new_name mayur` |
| Lock / unlock | `sudo usermod -L mayur` / `sudo usermod -U mayur` |
| Delete user + home | `sudo userdel -r mayur` |
| Create / rename / delete group | `sudo groupadd g`, `sudo groupmod -n new old`, `sudo groupdel g` |
| Change permissions | `chmod 750 file`, `chmod u+x file` |
| Change owner / group | `sudo chown user:group file`, `chgrp group file` |
| Default permissions | `umask` |

Previous: [[05_File_System]] · Practice: [[00_Practice_Assignment]]
