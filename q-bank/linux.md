# Linux – 71 Interview Questions and Answers

**Simple English | Practical Commands | Real-World Use Cases**

---

# SECTION 1: BEGINNER-LEVEL QUESTIONS

## 1. What is the Linux Kernel?

The Linux Kernel is the core part of the Linux operating system.

It acts as a bridge between software and hardware.

**Main responsibilities:**
- Manages CPU scheduling.
- Manages memory.
- Controls hardware devices.
- Handles processes.
- Manages networking.
- Manages file systems.

**Real-world use case:**

When you run an application, the kernel manages the CPU and memory resources required by that application.

---

## 2. What is the difference between Linux and Unix?

Linux and Unix are operating systems with similar concepts, but they differ in their history, licensing and development.

| Linux | Unix |
|---|---|
| Open-source operating system. | Traditionally proprietary, although some Unix systems are open-source. |
| Generally free to use. | Often commercially licensed. |
| Community and company developed. | Historically developed by vendors and organizations. |
| Available in many distributions. | Available in different Unix variants. |
| Ubuntu, Debian, Fedora. | AIX, HP-UX, Solaris. |

**Real-world use case:**

Linux is widely used in cloud servers, DevOps environments and containers.

---

## 3. What is the root user?

The root user is the superuser in Linux.

It has administrative privileges and can perform almost all operations on the system.

**Example:**

```bash
sudo apt update
```

Here, `sudo` allows an authorized user to execute a command with administrative privileges.

**Real-world use case:**

A system administrator uses root privileges to install software, manage users and modify system configurations.

---

## 4. What is the difference between CLI and GUI?

CLI stands for Command Line Interface.

GUI stands for Graphical User Interface.

| CLI | GUI |
|---|---|
| Uses text commands. | Uses graphical elements. |
| Lightweight. | Usually consumes more resources. |
| Good for automation. | Easier for beginners. |
| Requires command knowledge. | Uses windows, buttons and menus. |
| Common in server administration. | Common in desktop environments. |

**Example:**

CLI:

```bash
mkdir projects
```

GUI: Right-click and select New Folder.

**Real-world use case:**

DevOps engineers commonly use CLI to manage remote Linux servers and automate deployments.

---

## 5. Explain the Linux File System Hierarchy.

Linux organizes files and directories in a tree structure.

The starting point is the root directory `/`.

Important directories:

| Directory | Purpose |
|---|---|
| `/` | Root directory of the entire file system. |
| `/bin` | Essential user commands. |
| `/etc` | System configuration files. |
| `/home` | User home directories. |
| `/var` | Variable data such as logs and cache. |
| `/tmp` | Temporary files. |
| `/usr` | Applications, libraries and user utilities. |
| `/root` | Home directory of the root user. |
| `/boot` | Files required for system booting. |
| `/dev` | Device files. |
| `/proc` | Virtual file system containing process and kernel information. |

**Real-world use case:**

When troubleshooting a Linux server, you may check `/var/log` to investigate application or system errors.

---

## 6. What is the difference between Absolute Path and Relative Path?

**Absolute Path:**

A complete path starting from the root directory `/`.

**Relative Path:**

A path defined relative to the current working directory.

| Absolute Path | Relative Path |
|---|---|
| Starts from `/`. | Starts from the current directory. |
| Independent of current location. | Depends on current location. |
| Example: `/home/arpit/file.txt` | Example: `Documents/file.txt` |

**Commands:**

```bash
pwd
cd /home/arpit/Documents
cd ../Downloads
```

**Real-world use case:**

Absolute paths are useful in scripts when you want to reference a file from a fixed location.

---

## 7. What is the difference between Hard Link and Soft Link?

Both are used to create links to files.

**Hard Link:**
- Shares the same inode as the original file.
- Remains accessible if the original filename is deleted.
- Normally cannot cross file system boundaries.
- Hard links to directories are generally restricted.

**Soft Link (Symbolic Link):**
- Has a separate inode.
- Stores the path of the target.
- Can point to files and directories.
- Can cross file system boundaries.
- Can become broken if the target is deleted.

**Commands:**

Create a hard link:

```bash
ln original.txt hardlink.txt
```

Create a soft link:

```bash
ln -s original.txt softlink.txt
```

**Real-world use case:**

Soft links are useful when you want multiple paths to point to the same application directory or configuration file.

---

## 8. What does the `pwd` command do?

`pwd` stands for Print Working Directory.

It displays the absolute path of your current directory.

**Command:**

```bash
pwd
```

**Example output:**

```text
/home/arpit/projects
```

**Use case:**

Useful when working with multiple directories in the terminal and you need to confirm your current location.

---

## 9. What is an Inode in Linux?

An inode is a data structure that stores metadata about a file.

It contains information such as:

- File permissions.
- File owner.
- File size.
- Timestamps.
- Disk block locations.

An inode does not store the filename itself.

**Command:**

```bash
ls -i file.txt
```

This displays the inode number.

**Real-world use case:**

Inodes help Linux manage files internally. If a filesystem runs out of inodes, you may be unable to create new files even when disk space is still available.

---

## 10. How do you check the Linux Kernel and OS version?

Linux provides different commands for checking system information.

**Check Kernel Version:**

```bash
uname -r
```

**Check Operating System Information:**

```bash
cat /etc/os-release
```

**Check complete system information:**

```bash
uname -a
```

**Use case:**

Before installing software or troubleshooting compatibility issues, check the kernel and operating system version.

---

## 11. How do you list all files, including hidden files?

Linux hidden files usually start with a dot (`.`).

Use:

```bash
ls -la
```

Explanation:

- `l` = Long listing format.
- `a` = Show all files, including hidden files.

**Example:**

```text
.bashrc
.profile
.config
Documents
Downloads
```

**Use case:**

Useful when checking hidden configuration files in a user's home directory.

---

## 12. What does `rm -rf` do?

The `rm` command removes files and directories.

Options:

- `r` = Recursive deletion.
- `f` = Force deletion without confirmation.

**Command:**

```bash
rm -rf directory_name
```

**Real-world use case:**

Removing an unwanted directory and all its contents.

**Important:** Be extremely careful with `rm -rf`, especially when using absolute paths or running as root. It can permanently delete important data.

---

## 13. How do you create a directory in Linux?

Use the `mkdir` command.

**Example:**

```bash
mkdir projects
```

Create nested directories:

```bash
mkdir -p projects/backend/api
```

**Real-world use case:**

Creating project directories while setting up a development or deployment environment.

---

## 14. How do you search for files in Linux?

Use the `find` command.

It searches for files and directories based on different conditions.

**Search by name:**

```bash
find /home -name "*.txt"
```

**Search for directories:**

```bash
find /home -type d
```

**Search for files:**

```bash
find /home -type f
```

**Real-world use case:**

Finding configuration files, log files or files with a particular extension on a server.

---

## 15. What is the `locate` command?

The `locate` command searches for files using a pre-built database.

It is generally faster than `find` because it searches the database instead of scanning directories every time.

**Command:**

```bash
locate passwd
```

Update the database:

```bash
sudo updatedb
```

**Difference:**

- `find` searches the filesystem directly.
- `locate` searches an existing database.

**Use case:**

Quickly locating a file when you already know part of its name.

---

## 16. What is Command History?

The `history` command displays previously executed commands.

**Command:**

```bash
history
```

Search command history:

```bash
history | grep docker
```

**Real-world use case:**

If you forget a command used earlier, you can search your command history instead of typing it again.

---

## 17. How do you clear the terminal?

Use:

```bash
clear
```

It clears the visible terminal screen without closing your session.

**Shortcut:**

```text
Ctrl + L
```

**Use case:**

Useful when working with long command outputs and you want a clean terminal.

---

## 18. How do you check the currently logged-in user?

Use:

```bash
whoami
```

It displays the username of the current user.

**Example output:**

```text
arpit
```

**Use case:**

Useful when working with multiple Linux accounts or switching between normal and administrative users.

---

## 19. How do you display system information?

Linux provides multiple commands.

**Kernel information:**

```bash
uname -a
```

**Hostname and OS information:**

```bash
hostnamectl
```

**CPU information:**

```bash
lscpu
```

**Memory information:**

```bash
free -h
```

**Operating system information:**

```bash
cat /etc/os-release
```

**Real-world use case:**

A DevOps engineer checks CPU, RAM and OS information before deploying an application on a server.

---

## 20. How do you check disk usage?

Linux provides two important commands.

**1. `df`**

Checks filesystem-level disk usage.

```bash
df -h
```

**2. `du`**

Checks the disk space used by a particular file or directory.

```bash
du -sh /home/arpit
```

| Command | Purpose |
|---|---|
| `df -h` | Shows available and used filesystem space. |
| `du -sh directory` | Shows the total size of a directory. |

**Real-world use case:**

When a server runs out of disk space, use `df -h` to identify the full filesystem and `du -sh` to find large directories.

---

## 21. What is the `grep` command?

`grep` searches for text or patterns inside files.

**Example:**

```bash
grep "error" logfile.txt
```

Search without case sensitivity:

```bash
grep -i "error" logfile.txt
```

Search recursively:

```bash
grep -r "database" /var/log/
```

**Real-world use case:**

Finding errors inside application logs during production troubleshooting.

---

## 22. What do `head` and `tail` commands do?

Both commands display specific parts of a file.

**head:**

Displays the first 10 lines by default.

```bash
head file.txt
```

**tail:**

Displays the last 10 lines by default.

```bash
tail file.txt
```

**Follow a log file continuously:**

```bash
tail -f application.log
```

**Real-world use case:**

DevOps engineers commonly use `tail -f` to monitor application logs while a service is running.

---

## 23. What is the difference between `cat`, `more` and `less`?

| Command | Purpose |
|---|---|
| `cat` | Displays the complete file content. |
| `more` | Displays content page by page, mainly forward. |
| `less` | Displays content page by page and supports moving forward and backward. |

**Commands:**

```bash
cat file.txt
more file.txt
less file.txt
```

**Useful `less` shortcuts:**

- `Space` = Next page.
- `b` = Previous page.
- `/word` = Search for a word.
- `q` = Quit.

**Real-world use case:**

Use `less` to inspect large application log files without printing the entire file on the terminal.

---

## 24. How do you check memory usage?

Use the `free` command.

```bash
free -h
```

It displays:

- Total memory.
- Used memory.
- Free memory.
- Available memory.
- Swap memory.

**Real-world use case:**

When a server becomes slow, check memory usage to identify whether RAM pressure is causing the problem.

---

## 25. A server is slow. Which command do you run first and why?

A good first command is:

```bash
top
```

It displays real-time information about:

- CPU usage.
- Memory usage.
- Running processes.
- System load.

You can also use:

```bash
htop
```

**Real-world use case:**

If a production server is slow, `top` helps identify whether a process is consuming too much CPU or memory.

**Interview tip:** Don't immediately kill a process. First identify what it does and why it is consuming resources.

---

## 26. How do you view all running processes?

Use:

```bash
ps aux
```

It displays information about active processes.

Important columns include:

- USER
- PID
- %CPU
- %MEM
- COMMAND

**Real-world use case:**

Checking whether Nginx, Docker or a Node.js application is running.

---

## 27. How do you terminate a process in Linux?

Use the `kill` command with the process ID (PID).

**Normal termination:**

```bash
kill PID
```

This sends the SIGTERM signal by default.

**Forceful termination:**

```bash
kill -9 PID
```

This sends SIGKILL.

**Example:**

```bash
ps aux
kill 1234
```

**Real-world use case:**

Stopping an unresponsive application process.

**Important:** Prefer normal termination first. Use `kill -9` only when necessary because the process cannot clean up before being terminated.

---

## 28. How do you create a new user in Linux?

Use `useradd` to create a user and `passwd` to set the password.

**Commands:**

```bash
sudo useradd username
sudo passwd username
```

On Ubuntu, another commonly used command is:

```bash
sudo adduser username
```

**Real-world use case:**

A system administrator creates separate accounts for developers so that each person can access the server using their own credentials.

---

## 29. What is stored in `/var`?

The `/var` directory contains variable data that changes during system operation.

Examples:

- Log files.
- Application cache.
- Mail data.
- Spool files.
- Some database files.

**Important location:**

```text
/var/log
```

**Real-world use case:**

When an application crashes, developers and DevOps engineers often inspect logs stored under `/var/log`.

---

## 30. How do you check system uptime and load average?

Use:

```bash
uptime
```

It displays:

- Current system time.
- How long the system has been running.
- Number of logged-in users.
- Load averages.

**Example:**

```text
up 5 days, 2 users, load average: 0.50, 0.70, 0.60
```

**Real-world use case:**

Checking whether a production server has been running continuously and whether its system load is high.

---

## 31. How do you check the IP address and network interfaces?

Use:

```bash
ip addr
```

It displays:

- Network interfaces.
- IP addresses.
- Interface status.

You can also use:

```bash
ip link
```

**Real-world use case:**

Checking the server IP address before connecting remotely or configuring network services.

---

## 32. How do you view system and application logs in Linux?

Linux stores many system logs under:

```text
/var/log
```

For systems using systemd, use `journalctl`.

**Commands:**

```bash
journalctl
```

View recent logs:

```bash
journalctl -n 50
```

Follow logs continuously:

```bash
journalctl -f
```

Check a service's logs:

```bash
journalctl -u nginx
```

On some distributions, you can also use:

```bash
less /var/log/syslog
```

**Real-world use case:**

If an Nginx service fails to start, check its system logs to identify the reason.

---

## 33. What is the `touch` command?

The `touch` command creates an empty file or updates the timestamps of an existing file.

**Example:**

```bash
touch file.txt
```

**Real-world use case:**

Creating an empty log file or a new file before adding application configuration.

---

## 34. What is the difference between `cp` and `mv`?

| `cp` | `mv` |
|---|---|
| Copies files or directories. | Moves or renames files or directories. |
| Original remains present. | Original location is changed. |

**Copy a file:**

```bash
cp file1.txt backup.txt
```

**Move a file:**

```bash
mv file1.txt /tmp/
```

**Rename a file:**

```bash
mv old.txt new.txt
```

**Real-world use case:**

Creating backups using `cp` and moving deployment files using `mv`.

---

## 35. What is the `cat` command?

The `cat` command displays, combines or writes file content.

**Display a file:**

```bash
cat file.txt
```

**Combine two files:**

```bash
cat file1.txt file2.txt
```

**Write content into a file:**

```bash
cat > file.txt
```

Press `Ctrl + D` to finish input.

**Real-world use case:**

Quickly viewing configuration files or combining text files.

---

# SECTION 2: INTERMEDIATE-LEVEL QUESTIONS

## 36. What is the difference between a User and a Group?

**User:**

An individual account used to access a Linux system.

**Group:**

A collection of users used to manage permissions more easily.

**Example:**

```bash
groups username
```

Create a group:

```bash
sudo groupadd developers
```

Add a user to a group:

```bash
sudo usermod -aG developers username
```

**Real-world use case:**

A company can create a `developers` group and give its members access to a shared project directory.

---

## 37. What are Linux File Permissions?

Linux uses file permissions to control who can access files and directories.

There are three main permissions:

| Permission | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

Permissions apply to three categories:

- Owner.
- Group.
- Others.

**Example:**

```bash
ls -l file.txt
```

**Real-world use case:**

A DevOps engineer restricts access to sensitive configuration files so that unauthorized users cannot modify them.

---

## 38. What do the permissions `rwxr-xr--` mean?

Linux permissions are divided into three sections.

```text
rwx    r-x    r--
Owner  Group  Others
```

Explanation:

| Category | Permission | Meaning |
|---|---|---|
| Owner | `rwx` | Read, write and execute. |
| Group | `r-x` | Read and execute. |
| Others | `r--` | Read only. |

**Numeric representation:**

```text
754
```

Because:

- Read = 4
- Write = 2
- Execute = 1

Therefore:

- Owner: 4 + 2 + 1 = 7
- Group: 4 + 0 + 1 = 5
- Others: 4 + 0 + 0 = 4

**Real-world use case:**

You can allow a script owner to modify and execute a file while allowing other users only to read it.

---

## 39. What is the difference between `chmod` and `chown`?

**chmod:**

Changes file or directory permissions.

**chown:**

Changes the owner or group of a file or directory.

**Commands:**

Change permissions:

```bash
chmod 755 file.txt
```

Change ownership:

```bash
sudo chown user:group file.txt
```

**Real-world use case:**

During deployment, you may need to change the ownership of application files and set the correct permissions.

---

## 40. What are SUID, SGID and Sticky Bit?

These are special Linux permission bits.

**1. SUID (Set User ID)**

When applied to an executable file, it allows the program to run with the file owner's effective privileges.

```bash
chmod u+s file
```

**2. SGID (Set Group ID)**

On executable files, it runs the program with the file's group privileges.

On directories, newly created files generally inherit the directory's group.

```bash
chmod g+s directory
```

**3. Sticky Bit**

Prevents ordinary users from deleting or renaming files owned by other users in a shared directory.

```bash
chmod +t directory
```

**Example:**

The `/tmp` directory commonly uses the sticky bit.

**Real-world use case:**

Multiple users can create files in `/tmp`, but one user cannot normally delete another user's files.

---

## 41. What is the difference between `/etc/passwd` and `/etc/shadow`?

Both files store user account information.

| `/etc/passwd` | `/etc/shadow` |
|---|---|
| Stores user account information. | Stores password hashes and password-aging information. |
| Generally readable by all users. | Restricted access. |
| Does not normally store actual password hashes. | Contains password hash information. |

**Commands:**

```bash
cat /etc/passwd
sudo cat /etc/shadow
```

**Real-world use case:**

Linux uses these files to manage user accounts and authentication.

---

## 42. What is the difference between a Process and a Thread?

**Process:**

An independent running program with its own virtual memory space.

**Thread:**

A smaller execution unit inside a process. Threads of the same process share memory and resources.

| Process | Thread |
|---|---|
| Has its own virtual memory space. | Shares process memory with other threads. |
| More isolated. | Less isolated. |
| Has its own process ID. | Has a thread ID. |
| Communication can require IPC. | Threads can communicate through shared memory. |

**Real-world use case:**

A web server can use multiple threads to perform work concurrently.

---

## 43. What are `nice` and `renice` commands?

These commands are used to manage process scheduling priority.

**nice:**

Starts a process with a specified nice value.

```bash
nice -n 10 command
```

**renice:**

Changes the nice value of an already running process.

```bash
renice 5 -p PID
```

**Important:**

A higher nice value generally means lower scheduling priority.

**Real-world use case:**

You can run a background backup process with lower CPU scheduling priority so it interferes less with important services.

---

## 44. What are `jobs`, `bg` and `fg`?

These commands manage shell jobs.

**jobs:**

Lists jobs started from the current shell.

```bash
jobs
```

**bg:**

Resumes a suspended job in the background.

```bash
bg
```

**fg:**

Brings a background job to the foreground.

```bash
fg
```

**Example workflow:**

1. Run a command.
2. Press `Ctrl + Z` to suspend it.
3. Run `bg` to continue it in the background.
4. Run `fg` to bring it back to the foreground.

**Real-world use case:**

Running a long-running command while continuing to use the same terminal session.

---

## 45. What is the `wget` command?

`wget` is used to download files from HTTP, HTTPS and FTP servers.

**Example:**

```bash
wget https://example.com/file.zip
```

Download with a custom filename:

```bash
wget -O backup.zip https://example.com/file.zip
```

**Real-world use case:**

Downloading software packages, installation files or backup archives on a Linux server.

---

## 46. How do you check open ports in Linux?

Use the `ss` command.

```bash
ss -tuln
```

Options:

- `t` = TCP.
- `u` = UDP.
- `l` = Listening sockets.
- `n` = Numeric addresses and port numbers.

Check a specific port:

```bash
ss -tuln | grep :80
```

**Real-world use case:**

Checking whether Nginx is listening on port 80 or whether a Node.js backend is listening on port 5000.

---

## 47. How do you remove a package in Linux?

The command depends on the Linux distribution.

**Ubuntu/Debian:**

```bash
sudo apt remove package_name
```

**Fedora/RHEL:**

```bash
sudo dnf remove package_name
```

**Arch Linux:**

```bash
sudo pacman -R package_name
```

**Real-world use case:**

Removing an outdated or unnecessary package from a server.

---

## 48. How do you update installed packages in Linux?

The command depends on the package manager.

**Ubuntu/Debian:**

```bash
sudo apt update
sudo apt upgrade
```

**Fedora/RHEL:**

```bash
sudo dnf update
```

**Arch Linux:**

```bash
sudo pacman -Syu
```

**Important:**

On Ubuntu and Debian:

- `apt update` refreshes package information.
- `apt upgrade` installs available package updates.

**Real-world use case:**

Regularly updating server packages helps keep the system maintained and receive security fixes.

---

## 49. What is SSH?

SSH stands for Secure Shell.

It is a secure protocol used to connect to remote machines over an encrypted connection.

It supports:

- Remote login.
- Remote command execution.
- Secure file transfer.

**Command:**

```bash
ssh username@192.168.1.10
```

**Real-world use case:**

A DevOps engineer uses SSH to connect to a remote AWS EC2 Linux instance and manage applications.

---

## 50. What is the difference between SCP and SFTP?

Both are used for secure file transfers over SSH.

**SCP (Secure Copy Protocol):**

Used to securely copy files between systems.

```bash
scp file.txt user@192.168.1.10:/home/user/
```

**SFTP (SSH File Transfer Protocol):**

Provides an interactive file transfer session.

```bash
sftp user@192.168.1.10
```

| SCP | SFTP |
|---|---|
| Mainly used for copying files. | Supports interactive file management. |
| Simple transfer workflow. | Supports commands such as `ls`, `cd`, `get` and `put`. |

**Real-world use case:**

Use SCP for a quick file transfer and SFTP when you need to browse and manage files on a remote server.

---

## 51. What is the `curl` command?

`curl` is used to transfer data between a client and a server.

It is commonly used for:

- Testing APIs.
- Sending HTTP requests.
- Downloading content.
- Checking server responses.

**Example:**

```bash
curl https://example.com
```

Test an API:

```bash
curl http://localhost:5000/api/users
```

Send a POST request:

```bash
curl -X POST http://localhost:5000/api/users
```

**Real-world use case:**

Testing whether a backend API is responding correctly after deployment.

---

## 52. What is the `netstat` command?

`netstat` is a networking command used to display:

- Active network connections.
- Listening ports.
- Routing tables.
- Network interface statistics.

**Example:**

```bash
netstat -tuln
```

**Important:**

On many modern Linux systems, `ss` is preferred as a replacement for common `netstat` operations.

**Real-world use case:**

Checking active connections and listening ports during network troubleshooting.

---

## 53. What is Dependency Management?

Dependency management is the process of managing the external libraries and packages required by software.

A package manager helps install, update and remove software along with its dependencies.

**Examples:**

- APT
- DNF
- Pacman
- npm
- pip

**Real-world use case:**

A Node.js application requires Express and other packages. npm manages these dependencies through `package.json` and the lock file.

---

## 54. How do you install software in Linux?

The command depends on the Linux distribution.

**Ubuntu/Debian:**

```bash
sudo apt install package_name
```

**Fedora/RHEL:**

```bash
sudo dnf install package_name
```

**Arch Linux:**

```bash
sudo pacman -S package_name
```

**Real-world use case:**

Installing Nginx on Ubuntu:

```bash
sudo apt update
sudo apt install nginx
```

---

## 55. How do you permanently mount a filesystem?

To mount a filesystem automatically during startup, configure the `/etc/fstab` file.

**Step 1:**

Find the disk or partition UUID.

```bash
sudo blkid
```

**Step 2:**

Open the configuration file.

```bash
sudo nano /etc/fstab
```

**Step 3:**

Add an appropriate entry using the device UUID, mount point, filesystem type and mount options.

Example format:

```text
UUID=your-uuid /data ext4 defaults 0 2
```

**Step 4:**

Test the configuration:

```bash
sudo mount -a
```

**Real-world use case:**

Automatically mounting a separate data disk whenever a Linux server starts.

**Important:** Incorrect `/etc/fstab` entries can cause boot problems. Verify the UUID, filesystem type and mount point before rebooting.

---

# SECTION 3: ADVANCED-LEVEL QUESTIONS

## 56. Explain the Linux Boot Process.

The Linux boot process describes how a computer starts and loads the operating system.

**Main steps:**

1. **BIOS/UEFI:** Initializes hardware and performs initial checks.
2. **Bootloader:** GRUB loads the Linux kernel.
3. **Kernel:** Initializes hardware and mounts the root filesystem.
4. **Init System:** systemd starts system services.
5. **Login:** The login prompt or graphical interface becomes available.

**Flow:**

```text
BIOS / UEFI
     |
     v
GRUB Bootloader
     |
     v
Linux Kernel
     |
     v
systemd (PID 1)
     |
     v
System Services
     |
     v
Login Screen / Terminal
```

**Real-world use case:**

Understanding the boot process helps troubleshoot a Linux server that fails to start.

---

## 57. What is the difference between BIOS and UEFI?

Both BIOS and UEFI are firmware interfaces that initialize hardware and start the boot process.

| BIOS | UEFI |
|---|---|
| Older firmware interface. | Modern firmware interface. |
| Commonly associated with MBR. | Commonly used with GPT. |
| More limited boot features. | Supports Secure Boot and additional boot features. |
| Older design. | More modern design. |

**Real-world use case:**

UEFI is commonly used on modern computers and servers.

---

## 58. What is GRUB?

GRUB stands for Grand Unified Bootloader.

It is a bootloader used by many Linux distributions.

Its responsibilities include:

- Loading the Linux kernel.
- Providing boot menu options.
- Allowing users to select operating systems.
- Passing boot parameters to the kernel.

**Command on many RHEL-based systems:**

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

**Important:** The exact command and GRUB configuration path depend on the Linux distribution and whether the system uses BIOS or UEFI.

**Real-world use case:**

Selecting a different installed kernel during system startup.

---

## 59. What is systemd?

systemd is an init system used by most modern Linux distributions.

It manages:

- System startup.
- Services.
- Background processes.
- Service dependencies.
- System targets.
- Logging integration.

It normally runs as PID 1.

**Check PID 1:**

```bash
ps -p 1
```

**Real-world use case:**

systemd starts services such as Nginx, SSH and Docker during system startup.

---

## 60. How do you manage services using `systemctl`?

`systemctl` is used to manage systemd services.

**Start a service:**

```bash
sudo systemctl start nginx
```

**Stop a service:**

```bash
sudo systemctl stop nginx
```

**Restart a service:**

```bash
sudo systemctl restart nginx
```

**Enable a service at startup:**

```bash
sudo systemctl enable nginx
```

**Disable a service at startup:**

```bash
sudo systemctl disable nginx
```

**Check service status:**

```bash
sudo systemctl status nginx
```

**Real-world use case:**

After installing Nginx, use `systemctl` to start it and configure it to start automatically when the server boots.

---

## 61. What is the difference between cron and at?

Both are used to schedule tasks in Linux.

**cron:**

Schedules recurring tasks.

**at:**

Schedules a one-time task.

| cron | at |
|---|---|
| Repeated execution. | One-time execution. |
| Used for regular automation. | Used for a specific future time. |

**Examples:**

Open the cron configuration:

```bash
crontab -e
```

Schedule a one-time task:

```bash
at 10:00
```

**Example cron job:**

```text
0 2 * * * /home/user/backup.sh
```

This runs the script every day at 2 AM.

**Real-world use case:**

Using cron to schedule daily database backups.

---

## 62. What is LVM?

LVM stands for Logical Volume Manager.

It provides flexible disk management in Linux.

It allows administrators to:

- Create logical volumes.
- Extend logical volumes.
- Reduce logical volumes where supported and safe.
- Manage storage more flexibly than fixed partitions.

**Basic structure:**

```text
Physical Volumes (PV)
        |
        v
Volume Group (VG)
        |
        v
Logical Volumes (LV)
```

**Simple explanation:**

LVM combines physical storage into a storage pool and allows logical volumes to be created from that pool.

**Real-world use case:**

When a server needs more storage, an administrator can extend a logical volume instead of redesigning the entire partition layout.

---

## 63. What is Swap Memory?

Swap is disk space used as virtual memory when physical RAM is under memory pressure.

It allows Linux to move less frequently used memory pages from RAM to disk.

**Commands:**

Check memory:

```bash
free -h
```

Check active swap:

```bash
swapon --show
```

**Real-world use case:**

Swap can help a server handle temporary memory pressure, but disk-based swap is much slower than RAM.

**Important:** Swap does not replace physical RAM.

---

## 64. What is SELinux? Explain its different modes.

SELinux stands for Security-Enhanced Linux.

It is a security system that uses Mandatory Access Control (MAC) policies to restrict what processes and users can access.

**Three modes:**

**1. Enforcing**

Security policies are actively enforced. Unauthorized actions are blocked.

**2. Permissive**

Policy violations are recorded, but actions are not blocked by SELinux.

**3. Disabled**

SELinux is turned off.

**Check current mode:**

```bash
getenforce
```

**Real-world use case:**

SELinux can prevent an application process from accessing files or services outside its permitted security policy.

---

## 65. How do you troubleshoot high CPU usage?

First, identify which process is consuming CPU resources.

**Useful commands:**

```bash
top
```

```bash
htop
```

Sort processes by CPU usage:

```bash
ps aux --sort=-%cpu
```

**Troubleshooting steps:**

1. Check overall CPU usage.
2. Identify the process consuming the most CPU.
3. Check application logs.
4. Understand why the process is consuming resources.
5. Take corrective action.

**Real-world use case:**

If a Node.js application consumes too much CPU, identify the process and investigate whether it is stuck in a loop or handling unusually heavy traffic.

---

## 66. What are Zombie and Orphan Processes?

**Zombie Process:**

A process that has finished execution, but its parent has not yet collected its exit status.

It remains as an entry in the process table.

**Orphan Process:**

A running process whose parent process has terminated.

It is adopted by an appropriate system process, commonly PID 1 or a configured subreaper.

| Zombie | Orphan |
|---|---|
| Already terminated. | Still running. |
| Waiting for its exit status to be collected. | Parent process has terminated. |
| Remains in process table. | Adopted by another process. |

**Real-world use case:**

Understanding these process states helps when troubleshooting unusual process-table entries on Linux servers.

---

## 67. What is the OOM Killer?

OOM stands for Out Of Memory.

The Linux OOM Killer is a kernel mechanism that may terminate processes when the system runs critically low on memory.

Its purpose is to prevent the entire system from becoming unusable due to memory exhaustion.

**Real-world use case:**

If a production server runs out of available memory, the OOM Killer may terminate a memory-heavy process.

**Useful command:**

```bash
dmesg | grep -i "out of memory"
```

Or:

```bash
journalctl -k | grep -i "oom"
```

---

## 68. A production Linux server is slow. How would you troubleshoot it?

I would follow a systematic approach instead of randomly restarting services.

**Step 1: Check CPU usage**

```bash
top
```

**Step 2: Check memory and swap**

```bash
free -h
```

**Step 3: Check disk space**

```bash
df -h
```

**Step 4: Find large directories**

```bash
du -sh /var/*
```

**Step 5: Check system load**

```bash
uptime
```

**Step 6: Check running processes**

```bash
ps aux
```

**Step 7: Check system logs**

```bash
journalctl -n 100
```

**Step 8: Check network connections**

```bash
ss -tuln
```

**Final approach:**

Identify the actual bottleneck, investigate its cause and apply the appropriate fix.

**Real-world use case:**

If an application hosted on AWS EC2 becomes slow, these checks help identify whether the issue is related to CPU, RAM, disk, network or the application itself.

---

## 69. How do you troubleshoot high memory usage?

First, check overall memory and swap usage.

**Step 1: Check memory**

```bash
free -h
```

**Step 2: Check processes**

```bash
top
```

**Step 3: Sort by memory usage**

```bash
ps aux --sort=-%mem
```

**Step 4: Investigate the process**

Check application logs and memory behaviour before taking action.

**Real-world use case:**

If a backend application has a memory leak, its memory usage may continuously increase until the server experiences memory pressure.

---

## 70. What is a Daemon in Linux?

A daemon is a background process that provides services without requiring direct user interaction.

Examples:

- `sshd` – Handles SSH connections.
- `crond` – Runs scheduled tasks.
- `rsyslogd` – Handles system logging.
- `httpd` – Apache web server daemon.

**Real-world use case:**

The SSH daemon runs in the background and allows users to connect to a Linux server remotely.

---

## 71. What is the difference between RAID 0, RAID 1 and RAID 5?

RAID stands for Redundant Array of Independent Disks.

It combines multiple physical disks to improve performance, provide redundancy or both.

| RAID Type | Working | Fault Tolerance |
|---|---|---|
| RAID 0 | Data striping across disks. | No fault tolerance. |
| RAID 1 | Data mirroring. | Can tolerate one disk failure in a two-disk mirror. |
| RAID 5 | Striping with distributed parity. | Can tolerate one disk failure. |

**RAID 0:**

- Focuses on performance.
- Data is split across multiple disks.
- If one disk fails, the array loses data.

**RAID 1:**

- Stores identical data on multiple disks.
- Provides redundancy.
- Usable capacity is typically 50% with two equal-sized disks.

**RAID 5:**

- Uses distributed parity.
- Requires at least three disks.
- Can tolerate one disk failure.

**Real-world use case:**

RAID 1 or RAID 5 may be used where storage redundancy is important. RAID 0 may be used where performance matters more than redundancy.

**Important:** RAID is not a replacement for backups.

---

# BONUS: IMPORTANT LINUX COMMANDS FOR DEVOPS

These are commands you should be comfortable using during practical interviews.

| Command | Purpose |
|---|---|
| `pwd` | Shows current directory. |
| `ls -la` | Lists all files, including hidden files. |
| `cd` | Changes directory. |
| `mkdir` | Creates a directory. |
| `touch` | Creates an empty file. |
| `cat` | Displays file content. |
| `less` | Reads large files page by page. |
| `cp` | Copies files. |
| `mv` | Moves or renames files. |
| `rm` | Removes files. |
| `find` | Searches files and directories. |
| `grep` | Searches text inside files. |
| `chmod` | Changes permissions. |
| `chown` | Changes ownership. |
| `ps aux` | Lists processes. |
| `top` | Monitors system processes. |
| `kill` | Sends a signal to a process. |
| `free -h` | Checks memory. |
| `df -h` | Checks filesystem disk usage. |
| `du -sh` | Checks directory size. |
| `ip addr` | Displays network interfaces and IPs. |
| `ss -tuln` | Checks listening ports. |
| `curl` | Tests HTTP requests and APIs. |
| `wget` | Downloads files. |
| `ssh` | Connects to remote machines. |
| `systemctl` | Manages systemd services. |
| `journalctl` | Reads systemd journal logs. |
| `crontab -e` | Edits scheduled cron jobs. |

---

# BONUS: PRACTICAL LINUX WORKFLOW FOR DEVOPS

Suppose you have deployed a Node.js application on an Ubuntu server.

Here is how you might work with it.

**1. Connect to the server**

```bash
ssh user@server-ip
```

**2. Check system information**

```bash
uname -a
free -h
df -h
```

**3. Navigate to the application**

```bash
cd /home/ubuntu/app
```

**4. Check application files**

```bash
ls -la
```

**5. Check running processes**

```bash
ps aux
```

**6. Check listening ports**

```bash
ss -tuln
```

**7. Check application logs**

```bash
journalctl -u myapp -f
```

**8. Check Nginx status**

```bash
sudo systemctl status nginx
```

**9. Restart Nginx if required**

```bash
sudo systemctl restart nginx
```

**10. Check the application API**

```bash
curl http://localhost:5000
```

This is a simple example of how Linux commands are used in real DevOps and backend deployment workflows.

---

# FINAL INTERVIEW REVISION CHECKLIST

Before your interview, make sure you can explain these topics without looking at notes.

### Linux Fundamentals
- [ ] Linux Kernel
- [ ] Linux vs Unix
- [ ] Root User
- [ ] CLI vs GUI
- [ ] File System Hierarchy
- [ ] Absolute vs Relative Paths
- [ ] Hard Link vs Soft Link
- [ ] Inodes

### Linux Commands
- [ ] `ls`, `pwd`, `cd`
- [ ] `mkdir`, `touch`, `rm`
- [ ] `cp`, `mv`, `cat`
- [ ] `find`, `locate`, `grep`
- [ ] `head`, `tail`, `less`
- [ ] `df`, `du`, `free`
- [ ] `ps`, `top`, `kill`

### Users and Permissions
- [ ] Users and Groups
- [ ] chmod vs chown
- [ ] File Permissions
- [ ] SUID, SGID and Sticky Bit
- [ ] `/etc/passwd` vs `/etc/shadow`

### Process and Services
- [ ] Process vs Thread
- [ ] nice vs renice
- [ ] Zombie vs Orphan Process
- [ ] Daemon
- [ ] systemd
- [ ] systemctl
- [ ] cron vs at

### Networking and Security
- [ ] SSH
- [ ] SCP vs SFTP
- [ ] curl vs wget
- [ ] ss vs netstat
- [ ] SELinux
- [ ] Open Ports

### Advanced Linux
- [ ] Linux Boot Process
- [ ] BIOS vs UEFI
- [ ] GRUB
- [ ] LVM
- [ ] Swap Memory
- [ ] OOM Killer
- [ ] RAID 0, RAID 1 and RAID 5
- [ ] Production Server Troubleshooting

---

**INTERVIEW TIP**

For a Backend/DevOps fresher, don't just memorize Linux definitions.

Be ready to demonstrate practical tasks:

1. Connect to a remote Linux server using SSH.
2. Find and inspect application logs.
3. Check CPU, RAM and disk usage.
4. Find which process is using a particular port.
5. Change file permissions and ownership.
6. Start, stop and restart services.
7. Test APIs using curl.
8. Troubleshoot a slow or unresponsive server.

**The goal is simple: Know what the command does, when to use it, and how it helps in a real production environment.**
