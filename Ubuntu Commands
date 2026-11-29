UBUNTU LINUX COMMANDS
BEGINNER TO ADVANCED • LINUX SYSTEM ADMINISTRATION
LEVEL 1: LINUX FUNDAMENTALS
1. Basic Terminal Commands
No.	Command	Function
1	pwd	Show current directory
2	ls	List files and folders
3	ls -l	Detailed file listing
4	ls -a	Show hidden files
5	ls -lah	Detailed human-readable listing
6	clear	Clear terminal
7	whoami	Show current user
8	hostname	Show computer name
9	date	Show date and time
10	cal	Display calendar
11	history	Show previous commands
12	uname -a	Show kernel information
13	man ls	Open command manual
14	help	Show shell built-in help
15	exit	Exit terminal session

2. Directory Navigation
No.	Command	Function
1	cd /	Go to root directory
2	cd ~	Go to home directory
3	cd ..	Go back one directory
4	cd ../..	Go back two directories
5	cd Desktop	Open Desktop
6	cd /home	Open home directory location
7	cd -	Return to previous directory
8	pwd	Show current location

3. File and Directory Management
No.	Command	Function
1	mkdir test	Create directory
2	mkdir -p a/b/c	Create nested directories
3	touch file.txt	Create empty file
4	cp file.txt backup.txt	Copy file
5	cp -r folder backup	Copy directory
6	mv file.txt new.txt	Rename file
7	mv file.txt /tmp/	Move file
8	rm file.txt	Delete file
9	rmdir folder	Delete empty directory
10	file file.txt	Identify file type
11	tree	Display directory structure

LEVEL 2: FILE MANAGEMENT
4. Reading and Editing Files
No.	Command	Function
1	cat file.txt	Display file content
2	less file.txt	Read file page by page
3	more file.txt	Read file
4	head file.txt	Display first 10 lines
5	head -n 5 file.txt	Display first 5 lines
6	tail file.txt	Display last 10 lines
7	tail -f file.log	Monitor log continuously
8	nano file.txt	Edit file
9	vim file.txt	Edit using Vim
10	wc -l file.txt	Count lines
11	sort file.txt	Sort file content
12	uniq file.txt	Remove adjacent duplicate lines
13	grep "word" file.txt	Search for text

5. File Permissions
Linux permissions consist of:
- r – Read
- w – Write
- x – Execute
No.	Command	Function
1	ls -l	View permissions
2	chmod 755 file.sh	Change permissions
3	chmod 644 file.txt	Set file permissions
4	chmod +x file.sh	Make executable
5	chmod -w file.txt	Remove write permission
6	chown user file.txt	Change owner
7	chown user:group file.txt	Change owner and group
8	chgrp group file.txt	Change group
9	umask	Display default permission mask

6. User and Group Management
No.	Command	Function
1	whoami	Current username
2	id	User and group IDs
3	who	Logged-in users
4	sudo adduser ali	Create user
5	sudo passwd ali	Change user password
6	sudo userdel ali	Delete user
7	sudo groupadd staff	Create group
8	sudo groupdel staff	Delete group
9	groups ali	Display user groups
10	sudo usermod -aG staff ali	Add user to group
11	su - ali	Switch user
12	sudo -l	List sudo permissions

LEVEL 3: SYSTEM ADMINISTRATION
7. Package Management (APT)
No.	Command	Function
1	sudo apt update	Update package lists
2	sudo apt upgrade	Upgrade installed packages
3	sudo apt install nginx	Install software
4	sudo apt remove nginx	Remove software
5	sudo apt purge nginx	Remove software and configuration
6	sudo apt autoremove	Remove unused dependencies
7	apt search nginx	Search packages
8	apt show nginx	Display package information
9	dpkg -l	List installed packages
10	sudo dpkg -i package.deb	Install DEB package

8. Process Management
No.	Command	Function
1	ps	Show processes
2	ps aux	Show all processes
3	top	Live process monitoring
4	htop	Interactive process monitoring
5	pgrep nginx	Find process ID
6	kill PID	Terminate process
7	kill -9 PID	Force terminate process
8	jobs	Display background jobs
9	bg	Resume job in background
10	fg	Bring job to foreground
11	nice	Set process priority
12	uptime	Show system uptime

9. System Information
No.	Command	Function
1	uname -a	Kernel information
2	hostnamectl	System hostname information
3	lscpu	CPU information
4	lsmem	Memory information
5	free -h	RAM usage
6	df -h	Disk usage
7	du -sh folder	Directory size
8	lsblk	Disk and partition information
9	lspci	PCI devices
10	lsusb	USB devices
11	uptime	System running time

10. Service Management (Systemd)
No.	Command	Function
1	systemctl status nginx	Check service status
2	sudo systemctl start nginx	Start service
3	sudo systemctl stop nginx	Stop service
4	sudo systemctl restart nginx	Restart service
5	sudo systemctl reload nginx	Reload configuration
6	sudo systemctl enable nginx	Enable automatic startup
7	sudo systemctl disable nginx	Disable automatic startup
8	systemctl list-units --type=service	List services
9	systemctl --failed	Show failed services

LEVEL 4: NETWORK ADMINISTRATION
11. Networking Commands
No.	Command	Function
1	ip addr	Show IP addresses
2	ip link	Show network interfaces
3	ip route	Show routing table
4	hostname -I	Show local IP
5	ping 8.8.8.8	Test connectivity
6	ss -tuln	Show listening ports
7	ss -tulpn	Show ports and processes
8	curl example.com	Send HTTP request
9	wget URL	Download files
10	ip neigh	Show neighbor table
11	nmcli device status	Show network devices
12	traceroute example.com	Trace network route
13	dig example.com	DNS lookup
14	nslookup example.com	DNS information

12. SSH Remote Administration
No.	Command	Function
1	ssh user@192.168.1.10	Connect to remote server
2	ssh -p 2222 user@host	Connect using custom port
3	scp file.txt user@host:/home/user/	Copy file to server
4	scp user@host:/home/user/file.txt .	Download remote file
5	ssh-keygen	Generate SSH key pair
6	ssh-copy-id user@host	Copy public key
7	systemctl status ssh	Check SSH service

LEVEL 5: ADVANCED LINUX
13. Disk and Storage Management
No.	Command	Function
1	lsblk	List block devices
2	blkid	Show filesystem UUIDs
3	fdisk -l	List disk partitions
4	df -h	Show disk space
5	du -sh *	Show directory sizes
6	mount	Show mounted filesystems
7	findmnt	Display mount points
8	sudo mount /dev/sdb1 /mnt	Mount partition
9	sudo umount /mnt	Unmount filesystem
10	ls -lh	Human-readable file sizes

Caution: Disk partitioning and formatting commands can erase data. Practice on a virtual disk, not your main computer.
14. Archive and Compression
No.	Command	Function
1	tar -cvf backup.tar folder/	Create TAR archive
2	tar -xvf backup.tar	Extract TAR archive
3	tar -czvf backup.tar.gz folder/	Create compressed archive
4	tar -xzvf backup.tar.gz	Extract compressed archive
5	zip -r backup.zip folder/	Create ZIP archive
6	unzip backup.zip	Extract ZIP archive
7	gzip file.txt	Compress file
8	gunzip file.txt.gz	Decompress file

15. Search and Find Commands
No.	Command	Function
1	find /home -name file.txt	Search for file
2	find . -type f	Find files
3	find . -type d	Find directories
4	find . -name "*.log"	Find log files
5	locate filename	Locate file
6	which python3	Find executable path
7	whereis python3	Locate binary and manual
8	grep -r "error" /var/log/	Search text recursively

16. Bash Scripting
No.	Command / Concept	Function
1	#!/bin/bash	Bash interpreter
2	echo	Display text
3	read	Receive user input
4	variable=value	Create variable
5	if	Conditional statement
6	else	Alternative condition
7	for	Loop
8	while	Conditional loop
9	case	Multiple conditions
10	function	Create function
11	exit	Exit script
12	chmod +x script.sh	Make script executable

17. Scheduling and Automation
No.	Command	Function
1	crontab -e	Edit scheduled tasks
2	crontab -l	List scheduled tasks
3	crontab -r	Remove user's scheduled tasks
4	at 10:00	Schedule one-time task
5	systemctl list-timers	List systemd timers

18. Logs and Troubleshooting
No.	Command	Function
1	dmesg	Kernel messages
2	journalctl	System journal
3	journalctl -xe	Detailed recent logs
4	journalctl -b	Current boot logs
5	journalctl -u nginx	Service logs
6	journalctl -p err	Show error messages
7	systemctl --failed	Failed services
8	free -h	Check memory
9	df -h	Check disk space
10	top	Check processes


19. Practical Linux Administration Projects
Si aad u fahanto commands-ka, samee projects-kan:
Project	Skills
Create Linux users	User management
Configure file permissions	chmod, chown
Install Apache Server	APT, systemctl
Configure SSH Server	Networking, SSH
Create backup script	Bash, tar
Monitor server resources	top, free, df
Schedule automatic backup	Cron
Configure firewall	UFW
Troubleshoot server	Logs, journalctl

20. Linux Learning Schedule
Week	Topics	Level
Week 1	Basic commands, directories, files	Beginner
Week 2	Permissions, users, groups	Beginner
Week 3	APT, processes, services	Intermediate
Week 4	Networking, SSH, DNS	Intermediate
Week 5	Storage, partitions, filesystems	Intermediate
Week 6	Bash scripting, automation	Advanced
Week 7	Security, firewall, logs	Advanced
Week 8	Server administration projects	Advanced
