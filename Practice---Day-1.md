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

### Create private-public keys
- Open Terminal and run commands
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

- Get content of public key
```bash
$ cat C:\Users\nguye\.ssh\id_rsa_for_test.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCw91ZnWH2WXjjgviXUUNLzkacDKetCQPjQ9DWnnmp3jp16iV0kt3fYdEWA/rRyyG3QZ+idF8FjIajKIW7pcJdUwPHpl0h6vcccsFZzWsgo6Nae3l7uqgIFyV4dg1nqZ5J3JcnwZAC35vauHc0T6DA8aoCzpLHXmxzBjH1BfFnv9yGEPiJOZhO5RFywhLqVRmCUFFCUzGzmULPgvdQKYs3Q3KFOKtTy4KSrWjsU5zxvbxpJ74K9JToUyVF/mN8+wMydBuAWkMAlMwWIRmow045dvxgTh0SfYcHJc0xLYq5Rm0GaGEo2FXzefAIyJPAuUD9hhQ14u/o+sd9LhQRvYYakonaxGup9cAnEZbXvD9HCNUDNtQ6HfhTbZL30uazJFVkUniHIbGKzgq3t1LHhIDlMb5LlxeXij0d66J3FAVIVGac0R7/X+Lb2qxeY09bd9BtkrKFLtze13I8zoiGKN3C5hlcyH/zhTg1/5L6K0bWQVlmZTDg2gNot+//axtUZJqU= nguye@DESKTOP-G5L87V2
```
- Access github.com and add new SSH key
```
   https://github.com/settings/ssh/new
```
- Paste content of public key in here

![image](https://user-images.githubusercontent.com/48231137/168779819-daf80a40-5497-441b-8b24-e4987707c83c.png)

## Coding
### Start VS Code
Assum you have a repository cloned in `D:\Source\member-board`

```bash
# Redirect into repository directory
$ cd D:\Source\member-board
# Start SSH-agent service
$ start-ssh-agent
# Open VS Code
$ code
```

### Commit code
After you edit source code, changed files will be appeared at Source Control panel:

![image](https://user-images.githubusercontent.com/48231137/168783085-2f288e2b-3807-4666-b8fc-6322e7b30335.png)

Click button **Stage All Changes** to prepare commit:

![image](https://user-images.githubusercontent.com/48231137/168783683-d2815199-4db1-41d7-81dd-3361ec94a0bd.png)

Files will be committed stay under **Staged Changes** menu:

![image](https://user-images.githubusercontent.com/48231137/168783951-6ee1fa32-7b7b-4d9f-9e65-1cdc0822469d.png)

Input comment content and click Commit button:

![image](https://user-images.githubusercontent.com/48231137/168784274-fb0fb6be-0258-4822-9758-740d866fa0f2.png)

After code was committed, click Sync button to synchronize with github.com:

![image](https://user-images.githubusercontent.com/48231137/168784444-c85c8855-8068-4ce6-9d85-bc82cec157f0.png)


## Tạo Pull request -> Merge