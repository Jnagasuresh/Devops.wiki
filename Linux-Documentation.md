# Welcome to the Devops wiki!

The ls command in Linux is used to list files and directories.

[ls](ls: Lists files and directories in the current directory.)

This can be done using the echo $PATH command, and you can visually inspect the directories listed to see if there are directories related to apt, yum, or other package managers.
`echo $PATH`

Which apt
which yum
which dns

which ls
ls /etc/
ls /var/
--------------
sudo apt update -y 
or
sudo yum update -y 
Esc :wq  -> enter
ls -t
ls -l
ls -a # It will display all the files including hidden files
ls -la
ls dir1
ls /opt/
mkdir -p dir5/dir6/dir7 # -p allpws to create path of directories
mkdir -p  {git,jenkins,tomcat}/{notes,document}_{b1,b2}
rmdir dir1 # to remove empty directory
sudo apt install tree
sudo yum install tree
cd -  # Previous location
cd .. # previous folder
mkdir dir{1..5}
rmdir dir*
touch logfiles/log.txt
rm -r devopstools # remove files and directories recursively
history
rm -ri devopstools/ # It will prompt you to get user confirmation
rm -rf
"Absolute path / Relative Path"
"Copy & Move"
cp <source> <Destination>
cp file1.txt file1.txt.backup
cp file1.txt dir1/
#to copy all file from one directory to another directory
cp dir1/* dir2/

#to copy total directory to another directory
cp -r dir1 dir2

# To Move or Rename
# Syntax: mv source destination
mv file1.txt file2.txt
-----------
Files:
  Creating files, Delete, editing, copy, view, link file

Create file: 
    touch
    cat  # view and to create the file
  Editor v1, vim, nano

cat imp.txt
cat > devops.txt # overwrite if already data exists
cat devops.txt # view file in command line
cat >> devops.txt # to append data to existing file

cat ->
  cat, tac, rev, head, tail, more, less
#tac: reverse of the CAT. It will display the file content in reverse order of lines --vertical reverse
cat -n devops.txt
cat -b devops.txt
#Rev: here each lien content will be reversed --horizontal reverse
rev devops.txt
# Cat is good for small content
# HEAD - to view few lines of content
Head devops.txt # show top 10 lines of content
head -n 20 devops.txt
tail devops.txt # last 10 lines of content
tail -n 20 devops.txt # last 20 lines of content
# More will populate data line by line data, enter will be line by line, space will show page by page view and key will quit
more devops.txt
more -d devops.txt
# if any files which starts with '.' are called hidden files
mkdir .myignorefiles

# CD:
### Absolute Path:

To navigate to an absolute path, provide the full path from the root directory.

`cd /path/to/directory`
### Relative Path:

To navigate to a directory relative to your current location, specify the relative path.

`cd relative/path`
### Parent Directory (..):

To move up one level to the parent directory, use ...

`cd ..`
### Home Directory (~):

To navigate to your home directory, you can use the ~ (tilde) symbol.

`cd ~`
### Previous Directory (-):

To switch back to the previous directory you were in, use -.

`cd -`
### Using Tab Completion:

You can type the initial part of a directory or file name and press the Tab key to automatically complete the name. This is particularly useful for avoiding typos and navigating quickly.
### Multiple Directories:

You can navigate through multiple directories at once by separating them with slashes.

`cd dir1/dir2/dir3`
### Creating and Navigating into a Directory:

You can use the mkdir command to create a directory and then immediately navigate into it.

`mkdir new_directory && cd new_directory`
### Navigating to the Previous Directory (cd -):

If you want to toggle between two directories, you can use cd - to switch between the current and previous directories.
### Autojump:

Some systems have tools like autojump installed, which allows you to jump to frequently used directories with just a few characters. You need to install and set up autojump for this functionality.

# Link
## Hardlink
* A hard link is essentially an additional reference (directory entry) to an existing inode on the disk.
* All hard links to a file share the same inode and the same data blocks on the disk.
* Removing any link (including the original) doesn't affect the others as long as there's at least one remaining link.

`ln existing_file hard_link`
### Example Use Case:

* Saving disk space: Creating hard links for files with identical content. The files will share the same data blocks, saving storage space.

## Symbolic Link (Soft Link):
* A symbolic link is a separate file that contains a reference to the target file's path.
* Symbolic links can span different file systems and even point to non-existent targets.
* If the target file is removed or renamed, the symbolic link becomes broken.

`ln -s target_file symbolic_link`

### Example Use Case:

* Creating shortcuts: Symbolic links are often used to create convenient shortcuts to files or directories. They provide a level of indirection, allowing you to reference files through a different name or location.

# WordCount:
we use wc command to count number of lines, words, characters in the given file
Syntax:
 wc filename

# Sort

# Piping
output of one command to input of another command
ls -l /etc/ | head
ls -l /etc? | wc

if we want to run multiple independent sommands in a single line, there are 2 ways
# first way ==> ;
# use &&
cmd1 ; cmd2; cmd3  -- if any commands fails inthe middle then rest of the commands will be executed
cmd1 && cmd2 && cmd3 -- if any commands fails inthe middle then rest of the commands will not be executed

mkdir dir1; touch dir1/{date,cal}.txt; date > dir1/date.txt; cal > dir1/cal.txt

***

# To compose the tar file from multiple files
tar -cvf demo.tar test.txt test2.txt test1.txt

# To display the table of contents of tar file
tar -tvf demo.tar

# To extract the contents of tar file
tar -xvf demo.tar

# there are multiple compression and decompression algorithms
#gzip, bzip2

# To compress tar file
gzip demo.tar

# To uncompress 
gzip -d demo.tar.gz
gunzip demo.tar.gz

# grep
# Globally search a regular expressions and print it 
# syntax: grep pattern source
Eg:
grep 'linux' devops.txt
grep 'ansible' devops.txt
# want to search in multiple files
grep 'linux' devops.txt courses.txt
# Below command will search 'linux' in all files in present working directory
# Note: search are casesensitive
grep 'linux' *
# To search date by ignoring case
grep -i 'jenkins' courses.txt

# to search number of occurances in the file
grep -ic 'linux' courses.txt
# to get the line numbers, use -in argument
`grep -in 'linux' courses.txt`
# To search multiple contents like 'linux', terraform...
`grep -i -e 'terraform' -e 'linux' courses.txt`

`egrep -i "terraform|linux" courses.txt`

***

# File permissions:
user/owner u
group  g
others  o
all a
----
File directories
r -> read
w -> write
x  -> execute
o

# to provide execute permissions
`chmod u+x script.sh`
# to Execute the file
./script.sh

Directories:
  read -> view content of the directories
  write -> create/delete file in the directories
  execute -> we can enter into the directores --cd directores

# read =4
# write =2
# execute = 1

# to connct machine:
ssh username@ipaddress or ssh username@hostname

# to Create user, provide permission on machine and provide access on some applicaiton
apt update -y
sudo apt update -y

sudo adduser maha
sudo ls /home/
sudo vi /etc/ssh/sshd_config
sudo service ssh restart

usermod -aG docker maha

## Install Java on Ubuntu
```
sudo -i
sudo apt-get update && apt-get -y install openjdk-17-jdk 
```
## install unzip 
```
sudo apt-get install unzip
```

## Install Maven onubuntu
```
sudo apt-get install maven
```