ref:https://blog.csdn.net/tuzixini/article/details/82013230
<pre>
# adminで実行

# Yを入力
Set-ExecutionPolicy AllSigned
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
choco install openssh
ssh-keygen -t rsa

# server site:
# sudo vim /etc/ssh/sshd_config
# RSAAuthentication yes 
# PubkeyAuthentication yes 
# AuthorizedKeysFile .ssh/authorized_keys
# mkdir ~/.ssh
# touch ~/.ssh/authorized_keys
scp C:\Users\XXXXX\.ssh\id_rsa.pub user@ip:～/.ssh/
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
ssh  user@ip

# local site:
# C:\Users\XXXXX\.ssh\configの内容：
Host ec2
User ec2-user
Hostname ec2-18-179-205-72.ap-northeast-1.compute.amazonaws.com
IdentityFile C:\Users\btshoukka\.ssh\id_rsa 

ssh ec2
</pre>