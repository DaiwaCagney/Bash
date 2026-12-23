# Bash

## Move Cursor
- Ctrl + w - Cut the Word before the cursor to the clipboard
- Ctrl + u - Cut the Line before the cursor to the clipboard
- Ctrl + k - Cut the Line after the cursor to the clipboard
- Alt + b - Back (left) one word
- Alt + f - Forward (right) one word.
- Ctrl + a - Go to the beginning of the line (Home)
- Ctrl + e - Go to the End of the line (End)

---

## Export Path
`export PATH=$PATH:[Path to add]`

`export VARIABLE=value`

Edit `~/.bashrc` and add the line `export VARIABLE=value` - Add a variable permanently

`source ~/.bashrc`

---

## Network
`ip addr show` - view the IP address

`ip route show` - view the routing information

`traceroute <address>` - inspect the route

`ethtool` - Queries network interfaces and can also set various parameters such as the speed

`dig` - Tests DNS workings

---

## Route / Firewall
`ip link` - MAC address

`iptables -A INPUT -j LOG`

`iptables -A FORWARD -j LOG`

`iptables -L` - Check Firewall Rules

`iptables -t nat -L` - Check NAT table

`netstat -rn` - Displays routing tables

`netstat -rnv` - Gateway

`systemctl status iptables.service`

`service ufw status`

### Firewalld
- `service firewalld status`
- `firewall-cmd --list-all` - Check Firewall Rules
- `firewall-cmd --list-all-zones`
- `firewall-cmd --get-active-zones`
- `firewall-cmd --reload`
- `systemctl status firewalld`
- `systemctl stop firewalld`
- `systemctl disable firewalld`
- `firewall-cmd --get-policies`
- `firewall-cmd --info-policy=<policy name>`
- `firewall-cmd --permanent --new-policy <policy name>`
- `firewall-cmd --permanent --policy <policy name> --add-ingress-zone <zone>`
- `firewall-cmd --permanent --policy <policy name> --add-egress-zone public`
- `firewall-cmd --permanent --policy <policy name> --set-target ACCEPT`
- `firewall-cmd --permanent --new-service=<service>`
- `firewall-cmd --permanent --service=<service> --add-port=<port>/tcp`
- `firewall-cmd --permanent --info-service=<service>`
- `firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="<IP>" service name="<service>" accept'`

---

## Check Open Port:
`sudo netstat -tulpn | grep LISTEN`

`netstat -tulnp | grep [Port]`

`sudo ss -tulpn`

`sudo lsof -i -P -n | grep LISTEN`

---

## History
`history` - Get history of commands

`!n` - n is the command number #execute

`!!` - execute last command

`cat ~/.bash_history` - command history for each user

---

## Netcat
`nc -zv [remote host IP] [port]` - check port connectivity

`nc -nlvp [port]` - listen

---

## Debug
```
if [ $? -ne 0 ]; then
{handling error}
fi
```

`echo $?` - view return value

0 success, other error

`bash –x ./script_file` - debug mode

```
set -x    # turns on debugging
...
set +x    # turns off debugging
```

`./script_file 2> error.log`

---

## Job Control
- Ctrl + C - stop the command
- Ctrl + Z - pause the current job
- Ctrl + D - logout 🡪 exit the shell

`jobs`  - list stopped jobs

`fg` - resume in the Foreground

`fg %1` - resume the number 1 job, otherwise last one

`bg` - resume in the Background

`find . -name "*.java" &` - & 🡪 start a job in Background

`disown %2` - keeps running in the background even after the shell exits

`kill %1` - kill a job we don’t need

`nohup script.sh > script.log 2>&1 &` - nohup run a command immune to hangups

`crontab -l `

`anacron` - not always on machine

---

## View File
`less +F /etc/ssh/ssh_config` - watch the file contents for changes 🡪 log

`tail -f /var/log/messages`

---

## Create File for Testing
`fallocate -l 1337MB filename`

---

## Back Up
`tar -cvzf backup.tar.gz /directory` - gzip (moderate compression, fast)

`tar -cvjf backup.tar.bz2 /directory` - bzip2 (better compression, slower)

`tar -cvJf backup.tar.xz /directory` - xz (best compression, slowest)

`rsync -avz /home/user /backups/home_full/` - Full local backup

`rsync -avz -e ssh user@remote_host:/home/user /local/backups/` - Backup from remote server to local

`tar -cvf archive.tar file1 file2 directory` - Create a tarball

`tar -xvf archive.tar` - Extract a tarball

`tar -czvf archive.tar.gz directory` - Create a tarball with gzip compression

`tar -xzvf archive.tar.gz` - Extract a tarball with gzip compression

`unzip file −d destination` - Extract a zip file

---

## Date
`date -d @1704300000`

`date -d @1704300000 +"%Y-%m-%d %H:%M:%S"`

---

## Find File
`find` - Search for files in a directory hierarchy

`find /path/to/search -type f -name "*.txt"` - Find all .txt files in a directory

`find / -perm -4000 -type f 2>/dev/null` - find executable file user can use

---

## DNS Config
`cat /etc/hosts`

`cat /etc/resolv.conf`

`cat /etc/nsswitch.conf`

---

## Process
`ps -ef | grep {process}`

`ps -ef | more`

`ps aux` - Lists all running processes

`sudo systemctl list-unit-files --type=service --state=enabled` # List all active services

`pstree`

---

## SSH
`cat /etc/ssh/sshd_conf`

`ssh -p {port} -l {user} {ip}`

---

## Access Log
`cat /var/log/auth.log` - user login history

`tail -f /var/log/secure`

---

## ls
`ls -alh`

`ls -ltr`

---

## User
`cat /etc/passwd` - find all users created

`id {username}`

---

## Digital Forensic
`strings` - Display printable strings in files

`file` - Determine type of file

`xxd` - Make a hexdump

`xxd -r` - Reverse hexdump

`objdump` - Display information from object file

`objdump -d -S` - Display assembler contents

`nm` - List symbols in file

`gdb` - GNU debugger

`losetup` - Set up and control loop devices

`losetup /dev/loop0 example.img` - Set up a loop device

`mount /dev/loop0 /home/you/dir` - Mount the loop device

`affuse` - Filesystem in Userspace

`lsblk` - List block devices

`fdisk -l` - Partition table manipulator

`cut -d ‘ ‘ -f 1,3,5 file.txt` - Cut out fields from a file

`ls /dev/sd*` - List all hard drives

`cat /proc/partitions`

---

## LVM
`lsblk -f` - Identify the available disks and their file systems

`pvcreate <device>`

`vgcreate <vg_name> <device>`

`lvcreate -n <lv_name> -l 100%FREE <vg_name>`

`mkfs.<fs_type> /dev/<vg_name>/<lv_name>`

`mkdir -p <mount_point>`

`mount /dev/<vg_name>/<lv_name> <mount_point>`

`echo '/dev/<vg_name>/<lv_name> <mount_point> <fs_type> defaults 0 0' >> /etc/fstab`

`mount -a`

`df -h <mount_point>`

---

## Text Edit
`sed`

`echo "I hate you" | sed s/hate/love/`

`sed -e command <filename>` - allows you to specify multiple editing commands simultaneously at the command line

`sed s/pattern/replace_string/ file` - Substitute first string occurrence in every line

`sed s/pattern/replace_string/g file` - Substitute all string occurrences in every line

`sed 1,3s/pattern/replace_string/g file` - Substitute all string occurrences in a range of lines

`sed -i s/pattern/replace_string/g file` - Save changes for string substitution in the same file

`sed s/pattern/replace_string/g file1 > file2` - Use this instead of i

```
sed -e 's/01/JAN/' \
    -e 's/02/FEB/' \
    -e 's/03/MAR/' \
    -e 's/04/APR/' \
    -e 's/05/MAY/' \
    -e 's/06/JUN/' \
    -e 's/07/JUL/' \
    -e 's/08/AUG/' \
    -e 's/09/SEP/' \
    -e 's/10/OCT/' \
    -e 's/11/NOV/' \
    -e 's/12/DEC/'
```

`awk`

`awk ‘command’ file`

`awk -f scriptfile file`

`awk '{ print $0 }' /etc/passwd` - Print entire file

`awk -F: '{ print $1 }' /etc/passwd` - Print first field (column) of every line, separated by a colon (-F specify particular field separator)

`awk -F: '{ print $1 $7 }' /etc/passwd` -	Print first and seventh field of every line

`sort <filename>` - Sort the lines in the specified file, according to the characters at the beginning of each line

`cat file1 file2 | sort` - Combine the two files, then sort the lines and display the output on the terminal

`sort -r <filename>` - Sort the lines in reverse order

`sort -k 3 <filename>` - Sort the lines by the 3rd field on each line instead of the beginning

`sort -u file1 file2 > file3` = `sort file1 file2 | uniq > file3`

`uniq -c filename` - count the number of duplicate entries

`paste -d, file1 file2` - use a different delimiter

`join file1 file2` - combine two files on a common field

`split infile <Prefix>` - 

`grep [pattern] <filename>` - Search for a pattern in a file and print all matching lines

`grep -v [pattern] <filename>` - Print all lines that do not match the pattern

`grep [0-9] <filename>` - Print the lines that contain the numbers 0 through 9

`grep -C 3 [pattern] <filename>` - Print context of lines (specified number of lines above and below the pattern) for matching the pattern. Here, the number of lines is specified as 3

`cat city | tr a-z A-Z` - translate all lower case characters to upper case in a file named city

`tr '{}' '()' < inputfile > outputfile` - Translate braces into parenthesis

`echo "This is for testing" | tr [:space:] '\t'` - Translate white-space to tabs

`echo "This is for testing" | tr -s [:space:]` - Squeeze repetition of characters using -s

`echo "the geek stuff" | tr -d 't'` - Delete specified characters using -d option

`tr -cd [:print:] < file.txt` - Remove all non-printable character from a file

`tr -s '\n' ' ' < file.txt` - Join all the lines in a file into a single line

`ls -l | tee newfile` - one stream is displayed on the standard output and the other is saved to a file

`wc` - -l Displays the number of lines -c Displays the number of bytes -w Displays the number of words

`ls -l | cut -d" " -f3` - display the third column delimited by a blank space

---

## Other
`du -hs *` - estimate file space usage

`df -h`

`/usr/bin/vmhgfs-fuse .host:/foo /tmp/foo -o subtype=vmhgfs-fuse,allow_other` - Mounts the share named foo to /tmp/foo

`nohup myscript.sh >myscript.log 2>&1 </dev/null &` - </dev/null 🡪 don't expect input

`tcpdump -A` - check the payload

`tcpdump -i any -A 'src host 10.10.10.10` - all interfaces

`echo "This is a test UDP packet" > /dev/udp/158.132.83.20/514` - UDP transfer

`df -Th` - shows mounted filesystem with type and space

`top -b -n 1 | head -3`

`TEMP=$(mktemp /tmp/tempfile.XXXXXXXX)` - To create a temporary file

`TEMPDIR=$(mktemp -d /tmp/tempdir.XXXXXXXX)` - To create a temporary directory

`ls -lR /tmp > /dev/null` - Discarding output

`ls -lR /tmp >& /dev/null` - Both stdout and stderr will be dumped

`$RANDOM` - generate random numbers

---

## Notes

when variables and filenames include whitespace 🡪 -0 or -print0

Internal Field Separator (IFS) 🡪 space, tab, and newline, To iterate on filenames containing whitespace in a for loop 🡪 IFS=$'\n'

---
