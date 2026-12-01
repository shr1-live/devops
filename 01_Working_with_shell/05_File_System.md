# Understanding Root

![Root](./images/root.png)

## Understanding Linux file system Structure

![[Pasted image 20261123113559.png]]

## Personal Spaces

- The `root` user has its own personal space inside `/root` directory
- All the other regular user have there personal space inside `/home` followed by there username e.g. `/home/archit`

## File

- Everything in Linux is a file.
- Every object in Linux can be considered to be a type of file, for example even a `directory` is a special type of file.
- There are three types of file is Linux:
	1. **Regular File:** Contains data such as text, image, video, or any user created content.
		   Example: `notes.png` , `city.txt` 
	2. **Directory:** A special file that contains a list of other files and directories.
		   Example: `/home/user` , `/etc`
	3. **Special File:** Represents devices, pipes, sockets, terminals, and other system resources.
		   Example: `/dev/sda`, `/dev/null`

## Special File

![[Pasted image 20261123120946.png]]

### Note
- `-` is for regular files.
- `d` is for directories.

