#### If you're able to connect to iTiger, you will need to know how to transfer your files between your filesystem on the HPC and your personal devices. Here's how:

### For Windows Users:

 In order to access your filesystem on the HPC, you may download [WinSCP](https://winscp.net/eng/index.php), which offers a GUI to drag-and-drop files to and from the HPC.

 Once you have installed PuTTY, execute the program, and you should see a window that looks like this:
<br/>

![PuTTY details](https://itiger-cluster.github.io/assets/img/winscp_info.png)

For the entry titled `Host Name`, enter `itiger.memphis.edu`. For 'Username', put in your UofM alias (your username part of 'username@memphis.edu').

You should see your local filesystem on the left, and your filesystem on the HPC on the right. 

<br/>

## For Linux/Mac Users: 

You may use X2Go to establish an SFTP connection (a connection that allows you to transfer files). Here is how to connect to the HPC:

```
Host: itiger.memphis.edu
Login: [your UofM username]
SSH Port: 22
Session Type: XFCE
