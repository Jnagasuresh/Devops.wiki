# Welcome to the Devops wiki!

ls
which ls
echo $PATH
ls /etc/
ls /var/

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




