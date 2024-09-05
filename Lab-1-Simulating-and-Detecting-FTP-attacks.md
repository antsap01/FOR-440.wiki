## Part 1 - Installing an FTP Service

run the command `sudo apt install vsftpd` and wait for it to install everything, this will take a while

after this check the status of the new service by running `sudo systemctl status vsftpd`

![image](https://github.com/user-attachments/assets/e6e2cdf6-a4da-49ff-84bd-620e2d95931b)


run `sudo ufw status` to make sure the firewall is off, this is because in this lab we don't want firewall prevention. 

![image](https://github.com/user-attachments/assets/2e4faa4d-5af7-4c56-9c8c-ec0ded9a8b55)

next create a user that is called ftpuser and give it the password ftp: run this command to do so `sudo adduser ftpuser`

after this we will run a series of commands that configure some directories within this new user. The commands are these. 

`sudo mkdir /home/ftpuser/ftp`

`sudo chown nobody:nogroup /home/ftpuser/ftp`

`sudo chmod a-w /home/ftpuser/ftp`

`sudo mkdir /home/ftpuser/ftp/files`

`sudo chown ftpuser:ftpuser /home/ftpuser/ftp/files`

`echo “ftp file for FOR440” | sudo tee /home/ftpuser/ftp/files/test.txt`

after these commands are run and the directories are configured, run `sudo nano /etc/vsftpd.conf` and make some edits within this file

_**change write_enable=YES to an uncommeted line**_

![image](https://github.com/user-attachments/assets/ce989b4a-7c68-4e07-a8fd-348ad74bb487)

after this restart and enable vsftpd

## Part 2 - Understanding FTP Traffic 



## Part 3 - FTP Attack Detection 


## FTP Brute Force Attack & Detection


## Reflection 