# 19CS416-CS-Ex-3-Linux-Commands

**Linux** is an open-source operating system, and its kernel is the heart of the OS, facilitating communication between hardware and software. One of the key advantages of Linux is its customizability; developers can modify the Linux kernel to create their own tailored operating systems.

## Linux Commands

Linux commands are executed in the terminal, which is case-sensitive. This guide covers some basic and advanced commands used in Linux.

### 1. `ls` Command

The `ls` command is used to display a list of contents in a directory.

**Syntax:** 
```bash
ls
```

**Output:**
<img width="473" height="37" alt="Screenshot 2026-12-01 200923" src="https://github.com/user-attachments/assets/d295137b-6bd8-4dd4-8439-f8600a16a6a9" />


### 2. `pwd` Command

The `pwd` command displays the location of the current working directory.

**Syntax:**
```bash
pwd
```

**Output:**

<img width="201" height="113" alt="Screenshot 2026-12-01 200931" src="https://github.com/user-attachments/assets/f1bdf2f7-a053-452c-9000-c32fae5c00f1" />

### 3. `mkdir` Command

The `mkdir` command is used to create a new directory.

**Syntax:**
```bash
mkdir <directory_name>
```

**Output:**
<img width="421" height="76" alt="Screenshot 2026-12-01 200942" src="https://github.com/user-attachments/assets/9add3ae5-47fe-4741-84a0-d2026ef2b824" />


### 4. `rmdir` Command

The `rmdir` command is used to delete a directory.

**Syntax:**
```bash
rmdir <directory_name>
```

**Output:**
<img width="179" height="95" alt="Screenshot 2026-12-01 200946" src="https://github.com/user-attachments/assets/6392ea6b-193a-4595-b33e-83ed548efe2f" />


### 5. `cd` Command

The `cd` command is used to change the current directory.

**Syntax:**
```bash
cd <directory_name>
```

**Output:**
<img width="239" height="95" alt="Screenshot 2026-12-01 200954" src="https://github.com/user-attachments/assets/dbe924f6-fd1f-4d92-b98d-ff4e41cc7c4c" />


### 6. `cat` Command

The `cat` command is used to create, display, and concatenate files.

**Syntax:**
```bash
cat [OPTION]... [FILE]...
```

**Output:**
<img width="159" height="103" alt="Screenshot 2026-12-01 201004" src="https://github.com/user-attachments/assets/848d5492-b684-4d80-b7d0-cc78fae2d5f2" />


### 7. `cp` Command

The `cp` command is used to copy files or directories.

**Syntax:**
```bash
cp <source_file> <destination_file>
```

**Output:**
<img width="134" height="100" alt="Screenshot 2026-12-01 201011" src="https://github.com/user-attachments/assets/b148112a-8bff-4128-a9db-c9bb1194d719" />


### 8. `gedit` Command

`gedit` is a general-purpose text editor used to create and edit text files.

**Syntax:**
```bash
gedit <file_name>
```

**Output:**
<img width="215" height="36" alt="Screenshot 2026-12-01 201017" src="https://github.com/user-attachments/assets/48511707-818c-44b9-8608-87b9d2ce4d65" />


### 9. `su` Command

The `su` command provides administrative access to another user.

**Syntax:**
```bash
su <username>
```

**Output:**
<img width="226" height="90" alt="Screenshot 2026-12-01 201022" src="https://github.com/user-attachments/assets/08ec8ef2-bd7e-4b5b-94aa-ecf6580dcae2" />


### 10. `mv` Command

The `mv` command is used to move a file or directory from one location to another.

**Syntax:**
```bash
mv <file_name> <directory_path>
```

**Output:**
<img width="311" height="313" alt="Screenshot 2026-12-01 201032" src="https://github.com/user-attachments/assets/a2311f86-ae85-487c-9334-da74c4910089" />


### 11. `rename` Command

The `rename` command is used to rename files.

**Syntax:**
```bash
rename 's/old-name/new-name/' <files>
```

**Output:**
<img width="286" height="38" alt="Screenshot 2026-12-01 201038" src="https://github.com/user-attachments/assets/a73dd75b-2b01-4d53-b7cf-1fc1aa5b45d8" />


### 12. `head` Command

The `head` command displays the first 10 lines of a file.

**Syntax:**
```bash
head <file_name>
```

**Output:**
<img width="293" height="245" alt="Screenshot 2026-12-01 201048" src="https://github.com/user-attachments/assets/ffb17f80-fc5e-4f50-bf04-6156e58fa8dd" />


### 13. `tail` Command

The `tail` command displays the last 10 lines of a file.

**Syntax:**
```bash
tail <file_name>
```

**Output:**
<img width="331" height="251" alt="Screenshot 2026-12-01 201055" src="https://github.com/user-attachments/assets/a3f9e6da-362e-4845-87b3-9e4d9d8d06c0" />


### 14. `id` Command

The `id` command displays the user ID (UID) and group ID (GID).

**Syntax:**
```bash
id
```

**Output:**
<img width="458" height="53" alt="Screenshot 2026-12-01 201108" src="https://github.com/user-attachments/assets/7fe29e4c-6c83-4282-8e87-ffe9d27bb059" />


### 15. `grep` Command

The `grep` command is used to search for a pattern within files.

**Syntax:**
```bash
command | grep <search_word>
```

**Output:**
<img width="250" height="62" alt="Screenshot 2026-12-01 201115" src="https://github.com/user-attachments/assets/400cf317-e15f-48ca-b647-c2dce75e4de3" />


### 16. `tr` Command

The `tr` command is used to translate or delete characters.

**Syntax:**
```bash
command | tr <old> <new>
```

**Output:**
<img width="344" height="281" alt="Screenshot 2026-12-01 201125" src="https://github.com/user-attachments/assets/ffe6d31b-a7db-4757-a969-d0e212742772" />


### 17. `chmod` Command

The `chmod` command is used to change the access mode (permissions) of a file.

**Syntax:**
```bash
chmod <options> <permissions> <file_name>
```

**Output:**
<img width="191" height="57" alt="Screenshot 2026-12-01 201135" src="https://github.com/user-attachments/assets/e33be954-617d-4e76-85e0-9d08bf3bc2fc" />


### 18. `tar` Command

The `tar` command is used to create or extract archive files.

**Syntax:**
```bash
tar [options] [archive-file] [files_to_archive]
```

**Output:**
<img width="254" height="44" alt="Screenshot 2026-12-01 201142" src="https://github.com/user-attachments/assets/72709477-483d-4285-abd1-773ee9359f7a" />


### 19. `chown` Command

The `chown` command is used to change the ownership of a file.

**Syntax:**
```bash
chown <owner_name> <file_name>
```

**Output:**
<img width="186" height="53" alt="Screenshot 2026-12-01 201149" src="https://github.com/user-attachments/assets/0165e0cc-d2d2-4fac-b631-84f35ce75ec2" />


### 20. `make` Command

The `make` command is used to build and maintain groups of programs.

**Syntax:**
```bash
make [-f makefile] [options] [targets]
```

**Output:**
<img width="328" height="140" alt="Screenshot 2026-12-01 201204" src="https://github.com/user-attachments/assets/7fafa5ce-0e8d-42d8-b882-4c5d74e6657f" />


### 21. `ifconfig` Command

The `ifconfig` command is used to configure network interfaces.

**Syntax:**
```bash
ifconfig [options] [interface]
```

**Output:**
<img width="469" height="218" alt="Screenshot 2026-12-01 201212" src="https://github.com/user-attachments/assets/d397c2db-0ddf-472f-b0ff-b7443d1641c4" />


### 22. `chmod 777` Command

The `chmod 777` command gives read, write, and execute permissions to the owner, group, and others.

**Syntax:**
```bash
chmod 777 <file_name>
chmod -R 777 /path/to/file/or/folder
```

**Output:**
<img width="186" height="57" alt="Screenshot 2026-12-01 201218" src="https://github.com/user-attachments/assets/a4d4afc0-e41b-4cb3-8185-4652607a0dcd" />


### 23. `host` Command

The `host` command is used to display the IP address for a given domain name.

**Syntax:**
```bash
host <domain_name> or <ip_address>
```

**Output:**
<img width="595" height="68" alt="Screenshot 2026-12-01 201224" src="https://github.com/user-attachments/assets/f1ae544f-28cb-4ee1-ad37-204d6a904810" />


### 24. `gzip` Command

The `gzip` command is used to compress files, replacing the original file with a compressed one with a `.gz` extension.

**Syntax:**
```bash
gzip <file1> <file2> <file3>...
```

**Output:**
<img width="356" height="167" alt="Screenshot 2026-12-01 201233" src="https://github.com/user-attachments/assets/a2b9bbd2-b502-4c2b-9f22-d83fcbd4598f" />


### 25. `sort` Command

The `sort` command is used to sort the contents of a file alphabetically.

**Syntax:**
```bash
sort <file_name>
```

**Output:**
<img width="188" height="130" alt="Screenshot 2026-12-01 201239" src="https://github.com/user-attachments/assets/a3f6ab5b-807b-4551-b617-ef6057fd19c9" />


### 26. `cal` Command

The `cal` command displays the current month's calendar with the current date highlighted.

**Syntax:**
```bash
cal
```

**Output:**
<img width="427" height="242" alt="Screenshot 2026-12-01 201246" src="https://github.com/user-attachments/assets/1bbf9c36-b54f-4e6b-ac9a-066e3bdda21d" />


### 27. `clear` Command

The `clear` command clears the terminal screen.

**Syntax:**
```bash
clear
```

**Output:**
<img width="175" height="23" alt="Screenshot 2026-12-01 201254" src="https://github.com/user-attachments/assets/c66f286e-91ca-48f5-ac8e-711359feb598" />


### 28. `mail` Command

The `mail` command is used to send emails from the command line.

**Syntax:**
```bash
mail
```

**Output:**
<img width="598" height="177" alt="Screenshot 2026-12-01 201310" src="https://github.com/user-attachments/assets/4e5b4cea-131d-4cc1-9e2a-e0662ef71b4c" />


### 29. `df` Command

The `df` command displays the disk space usage of file systems.

**Syntax:**
```bash
df
```

**Output:**
<img width="542" height="154" alt="Screenshot 2026-12-01 201320" src="https://github.com/user-attachments/assets/982fe384-8f96-4051-8c4f-4d9c2c54fbb6" />


### 30. `find` Command

The `find` command is used to search for files in a directory hierarchy.

**Syntax:**
```bash
find <directory> -name <file_name>
```

**Output:**
<img width="305" height="154" alt="Screenshot 2026-12-01 201326" src="https://github.com/user-attachments/assets/19cc2bc0-a66c-4ed9-8e75-6c085046d8a7" />


## Result
Thsu expected output is got successfully using kali linux
