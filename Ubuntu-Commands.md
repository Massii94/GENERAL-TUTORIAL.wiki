1- install ssh
```
sudo apt update
sudo apt install openssh-server

sudo systemctl status ssh  ///  sudo service ssh status

sudo ufw allow ssh

ssh username@ip_address
ip a
hostnamectl
```

2- using ssh
```
If you want to copy a directory from machine a to b while logged into a:
scp -r /path/to/directory user@ipaddress:/path/to/destination

If you want to copy a directory from machine a to b while logged into b:
scp -r user@ipaddress:/path/to/directory /path/to/destination
```

3- remove locked folders/files from ubuntu
```
sudo rm -rf '/path/to/locked/folder'
```

4- rename all files in a dir
```
sudo apt-get install mmv
mmv /media/bonda-ai/fd2a515d-9598-495f-8380-83cb599ee496/datasets/surena_dataset/data/person105/p105\* /media/bonda-ai/fd2a515d-9598-495f-8380-83cb599ee496/datasets/surena_dataset/data/person105/common_voice_p105\#1
```
5-
```
cd /home/bonda-ai/Desktop/Audio/9/wave/
ls -v | cat -n | while read n f; do mv -n "$f" "9_bigane_$n.wav"; done
```

6- copy all .mp3 files in all folders to one target directory
```
cp -r /media/bonda-ai/fd2a515d-9598-495f-8380-83cb599ee496/datasets/surena_dataset/data/*/*.mp3 /media/bonda-ai/fd2a515d-9598-495f-8380-83cb599ee496/datasets/tsv_files/clips/
```

7- count specific file format in a dir
```
ls /home/files/tsv_files/clips/*.mp3 | wc -l
```

8- get inf about audio files
```
soxi auidofile.wav 
```

9- open csv files in trminal
```
sed "s/,/\t/g" filename.csv | less
```

10-
```
apt-get install nodejs
npm i -g tty-table
cat data.csv | tty-table
```

11- open a new terminal for the same container
```
sudo docker exec -it 239e322432ca bash
```

11- delete large number of files in a folder/directory
```
for i in /media/bonda-gpu/e0c09c59-bdd6-4d5a-bd36-c3a3d496a511/speech/dataset/en/cv-corpus-5-2020-06-22/en/clips/*.wav; do rm "$i"; done
```

12- convert large number of stereo audio files to mono
```
for f in /media/bonda-gpu/e0c09c59-bdd6-4d5a-bd36-c3a3d496a511/speech/dataset/en/cv-corpus-5-2020-06-22/en/clipsssss/*.mp3; do ffmpeg -i "$f" -c:a libmp3lame -q:a 2 -ac 1 mono-"$f"; done
```

13- How to Combine Text Files Using the “cat” Command in Linux


14- check the media info
```
mediainfo file_name
```


15- sudo openvpn pc2.hiserver.in:800
```
86307542
8060
```

16- move certain number of files in a directory to another directory (e.g. 400 items)
```
cd source path
for file in $(ls -p | grep -v / | tail -400); do mv $file /media/bonda-gpu/e0c09c59-bdd6-4d5a-bd36-c3a3d496a511/speech/fa/mozilla_persian1/; done
```

17- copy large num of files in several folder all to a directory
```
for file in /media/bonda-gpu/e0c09c59-bdd6-4d5a-bd36-c3a3d496a511/speech/fa/mozilla_persian*/*/*; do
cp $file /media/bonda-gpu/e0c09c59-bdd6-4d5a-bd36-c3a3d496a511/speech/fa/clipss/
done
```

18- mount & unmount hard drive on another directory
```
sudo mkdir /mnt/mydrive
sudo mount /dev/sdb1 /mnt/mydrive
sudo umount /dev/sdb1
```

19- You can obtain the TensorFlow version with
```
python -c "import tensorflow as tf; print(tf.GIT_VERSION, tf.VERSION)"
```

20- check cuda version
```
nvcc --version
```

21- check the list of devices are connected to the system
```
dmesg
```

22-copy files to another directory randomly
```
shuf -n 10 -e * | xargs -i cp {} path-to-new-folder
```

23-remove png files which dn not have text files
```
cd images
for f in *.png; do [ -f "./${f%.*}.txt" ] || rm "$f"; done
```

24-move png files which dn not have text files to another directory
```
for f in *.png; do [ -f "./${f%.*}.txt" ] || mv "$f" /home/masi/kernel1/; done
```


25-how to get the memory (RAM) information
```
free -h
```

26-how to shut down ubuntu usung keyboard
```
sudo shutdown now
``` 

27-how to get the duration of audio files in a folder. go insude the folder and type:
```
soxi -D * | awk '{SUM += $1} END { printf "%d:%d:%d\n",SUM/3600,SUM%3600/60,SUM%60}'
```

28-how to get the graphics card information:
```
lspci | grep VGA
```

29-how to delete empty text files
```
find . -type f -empty -print -delete
```

30-Replacing spaces in the file names
```
for file in *; do mv "$file" $(echo $file | tr ' ' '_') ; done
```

31-change IP addres in command-line
```
a-Start a terminal session.
b-Type ifconfig -a at the command prompt.
c-Type ifconfig ethx xxx.xxx.xxx.xxx netmask xxx.xxx.xxx.xxx, where the xxx.xxx.xxx.xxx values are the values from step [4](https://www.ibm.com/docs/en/P9ESS/p9hby/browser.htm#browser__pcipsetting) for IP address and Subnet mask.
d-Replace ethx with the interface shown in step [3](https://www.ibm.com/docs/en/power9/0009-ESS?topic=notebook-setting-ip-address-in-linux#setipaddresslinux__ifconfigetha).
for example: ifconfig eth0 192.168.1.100 netmask 255.255.255.0
e-Press Enter.
```

32- Uninstall any pakage on ubuntu
```
sudo apt-get remove --purge {package-name}
sudo apt-get autoremove
sudo apt-get autoclean
sudo apt-get clean
```

33- commands to start/stop/restart Nomachine
```
/usr/NX/bin/nxserver --start
/usr/NX/bin/nxserver --stop
/usr/NX/bin/nxserver —restart
``` 

34- Replace spaces with "_" in file names in a directory
```
for file in *.png; do mv -- "$file" "${file// /_}"; done
```

35- To change the directory of second hard (additional hard), for example to create its directory in your home address, do this: (see the image in issue 'add second hard to your favorite directory')
```
go to disk
in your hard click setting button
click 'edit mount option'
in 'mount point' part, set your favorite directory
if it is lock, you have to change the accesses and give your user access using: sudo chown masih addHard/ -R
```

36- if nautilus freezes when you want to search in your files open terminal and write:
```
tracker3 reset --filesystem
```
