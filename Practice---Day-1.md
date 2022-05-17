## Clone Repository
### Copy link repository
Example: `git@github.com:bisync/member-board.git`

![image](https://user-images.githubusercontent.com/48231137/168741788-59cff044-d07a-4858-95a8-be009386c524.png)

### Open Terminal and run commands
```bash
   $ cd D:\Source
   $ git clone git@github.com:bisync/member-board.git -b main
```

## Create SSH key Github
### What's SSH Key?
   https://jumpcloud.com/blog/what-are-ssh-keys

### Open Terminal and run commands to create private-public keys
```bash
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (C:\Users\nguye/.ssh/id_rsa): C:\Users\nguye/.ssh/id_rsa_for_test <Input your file name>
Enter passphrase (empty for no passphrase): <Input your password>
Enter same passphrase again: <Input your password>
Your identification has been saved in C:\Users\nguye/.ssh/id_rsa_for_test.
Your public key has been saved in C:\Users\nguye/.ssh/id_rsa_for_test.pub.
The key fingerprint is:
SHA256:VOmSF9wUEY9250p78McKNrg6S2HkB/LE4vx03GMIAkg nguye@DESKTOP-G5L87V2
The key's randomart image is:
+---[RSA 3072]----+
| .E..    ..+=+   |
|  .  . . .+ .o   |
|      + Bo .o o .|
|     o Xo+o+ . o |
|      o So= + o .|
|       + + o o * |
|        o . + o =|
|       ..  o o o.|
|        o+.   .  |
+----[SHA256]-----+
```
## Sửa code -> Commit -> Push -> Pull
## Tạo Pull request -> Merge