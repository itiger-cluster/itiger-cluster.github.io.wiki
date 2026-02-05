

## What are SSH Keys?

An SSH key is essentially a form of secure identification between a server and a client(your computer, in this case). In Layman's terms, this authentication works because data is encrypted using a client's public key. For the data/communication between a server and client to be understood by that client, the incoming data is decrypted using the client's unique private key. This type of authentication is more secure than password authentication, as well as more convenient.

---

## Creating an SSH Key Pair

<h3>Mac & Linux Users</h3>
To create an SSH-key pair, open your terminal and input this command: 

```
ssh-keygen -b 4096 -t rsa
``` 

The `-b 4096` stands for the bit-size, and the `rsa` specifies the type of key created. 
You'll be asked to input a passphrase--this is entirely optional, and you can just press enter to bypass this.
Your terminal will ask you which directory to put your key-pair in. It's best to leave it as default. 
By default it creates two keys within the directory:

* `~/.ssh/id_rsa` (private key — keep secret)

* `~/.ssh/id_rsa.pub` (public key — copy to the HPC)

If `~/.ssh/id_rsa` already exists, ssh-keygen will ask whether to overwrite it. Do not overwrite unless you intentionally want to replace the old key. You can simply use the old key and share the public key to iTiger Cluster, or you can create a new key by choose a new name, e.g.:
`ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_hpc`


<h3>Windows Users</h3>
There are two ways of generating a key-pair--one is through the terminal, and the other is through PuTTY key generator, which should already be installed on your computer if you connect to the HPC with PuTTY.

<h4><strong>Terminal (Recommended) </strong></h4>
<br/>

Open a Powershell terminal with administrator privileges. 
In there, enter the instructions `ssh-keygen -t (key type of your choice)`. 
Note that `ssh-keygen.exe` can generate keys with the DSA, RSA, ECDSA, or Ed25519 algorithms. 
If you leave the key type blank, the terminal automatically generates an RSA key.

You can simply enter:

```
ssh-keygen -b 4096 -t rsa
``` 

Then, you should see an output like this:
<br/>
```
  Generating public/private rsa key pair.
  Enter file in which to save the key (C:\Users\username\.ssh\id_rsa)
```


You can just enter for this--it's best to keep the default location. After that, you'll be requested to enter a passphrase--you can just bypass this by pressing enter twice.

After that, you should see that your keys have been saved to the same directory. The terminal will tell you which key is your public key (the key with the `.pub` at the end).

<h4><strong>PuTTY</strong></h4>
<br/>
To create a public key pair with PuTTy, first open the PuTTy key generator application. It should pop up when you search for `puttygen`.

Once you click on the application, you should be seeing this:

<p align="center">
<img src="https://raw.githubusercontent.com/itiger-cluster/itiger-cluster.github.io/refs/heads/master/assets/img/keygen.png">
</p>

<br/>

To generate your keys, simply click on the "Generate" button. If the bar isn't progressing, move your mouse all around the application--this should move the bar. Now, you should see this screen:


<p align="center">
<img src="https://raw.githubusercontent.com/itiger-cluster/itiger-cluster.github.io/refs/heads/master/assets/img/keygen2.png">
</p>

<br/>



Now, click on the highlighted "Conversions" tab and click "Export OpenSSH key". This generates your private key. It is recommended to store your key in a safe directory, particularly in the default directory mentioned in the other examples in this section:

<p align="center">
<img src="https://raw.githubusercontent.com/itiger-cluster/itiger-cluster.github.io/refs/heads/master/assets/img/keygen3.png">
</p>

<br/>

Now, to generate your public key, simply copy the text and paste it all into a text file. Save that text file with the same name as your private key, with .pub added at the end.


---

## Transferring the Public Key to the HPC

<h3><strong> Mac & Linux Users </strong></h3>

The following step is rather simple--in your terminal, type in: 

```
ssh-copy-id -i /path/to/id_rsa.pub username@itiger.memphis.edu
```

Replace `/path/to/id_rsa.pub` with the actual directory/directions to your public key if you are not following the default setting. 
And don't forget to replace `username` with your username.

<h3><strong>Windows Users </strong></h3>
There are also two ways of copying the public key, one is through the terminal, and the other is through WinSCP.

<h4><strong>Terminal </strong></h4>
<br/>

Simply enter this command in your terminal:

```
cat C:\Users\username/.ssh/id_rsa.pub | ssh um_username@itiger.memphis.edu "umask 077; test -d ~/.ssh || mkdir ~/.ssh ; cat >> ~/.ssh/authorized_keys"
```
This should create a `~/.ssh` directory to iTiger if doesn't have, and copy your public key to the authorized_keys under the `~/.ssh` directory.

<h4><strong>WinSCP</strong></h4>
<br/>
If you have WinSCP installed on your PC, you can copy your public key information, open up WinSCP and head to your home directory (should be the first directory you're in). We need to go into the .ssh folder of your home directory, which may be hidden--to find it, simply click on "Find Files" and, in the bar labeled "File Mask", put in "authorized_keys." Make sure you're in the right directory (highlighted). Click `Start`. You should see three files--an id_rsa file, an id_rsa.pub file, and an authorized_keys file. Click on the authorized keys file.

<br/>

<p align="center">
<img src="https://raw.githubusercontent.com/itiger-cluster/itiger-cluster.github.io/refs/heads/master/assets/img/keygen4.png">
</p>

<br/>
<hr/>

<p align="center">
<img src="https://raw.githubusercontent.com/itiger-cluster/itiger-cluster.github.io/refs/heads/master/assets/img/keygen5.png">
</p>

<br/>

Open up a notepad/code editor of your choice. Now, you'll see a block of text within the authorized keys file--simply go two spaces below it, and paste your public key to the authorized_keys file. Save your change.

With that, you should now be able to login to the HPC without a password, thanks to your ssh key!

<strong>*Note that as a Windows User, you can login passwordless with SSH Keys only through your terminal at this moment. To login with your SSH Key, open your terminal and enter in `ssh username@itiger.memphis.edu`, with the `username` replaced with your specific username.</strong>
