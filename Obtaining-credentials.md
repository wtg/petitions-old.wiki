You may be required to generate a key pair in order to obtain your credentials. In order to do this,


### Use command `ssh-keygen` to begin
**When prompted specify the location to save the key pair**

![SSH Keygen](https://github.com/OmriMaorRPI/petitions/blob/master/Wiki%20Images/ssh%20key.png?raw=true)

**Next, use command `scp -P 2222 .ssh/id_rsa.pub [YOUR RCS ID]@srv1.webtech.union.rpi.edu:[DIRECTORY WHERE SAVED]`**
![SSH Keygen2](https://github.com/OmriMaorRPI/petitions/blob/master/Wiki%20Images/ssh%20key2.png?raw=true)

**Once finished it may prompt you to make or change your password**
![SSH Keygen3](https://github.com/OmriMaorRPI/petitions/blob/master/Wiki%20Images/ssh%20key3.png?raw=true)