If you're able to connect to iTiger, you will need to know how to transfer your files between your filesystem on the HPC and your personal devices. Here's how:

### For Windows Users:

 In order to access your filesystem on the HPC, you may download [WinSCP](https://winscp.net/eng/index.php), which offers a GUI to drag-and-drop files to and from the HPC.

 Once you have installed PuTTY, execute the program, and you should see a window that looks like this:
<br/>

![PuTTY details](https://itiger-cluster.github.io/assets/img/winscp_info.png)

For the entry titled `Host Name`, enter `itiger.memphis.edu`. For 'Username', put in your UofM alias (your username part of 'username@memphis.edu').

You should see your local filesystem on the left, and your filesystem on the HPC on the right. 

<br/>
## Using X2Go for SFTP Connection to HPC (Linux/Mac Users)

### Introduction

X2Go is a powerful remote desktop solution that allows you to connect to remote systems securely. This tutorial will guide you through the process of using X2Go to establish an SFTP (SSH File Transfer Protocol) connection to the University of Memphis HPC (High-Performance Computing) system.

### Prerequisites

1. Ensure you have a valid University of Memphis username and password.
2. Install X2Go client on your local Linux or Mac system.

### Step-by-Step Guide

#### 1. Install X2Go Client

For Ubuntu/Debian-based systems:
```
sudo apt-get update
sudo apt-get install x2goclient
```
For macOS (using Homebrew):

```
brew install x2goclient
```

#### 2. Launch X2Go Client

Open your application menu and search for "X2Go Client" or run it from the terminal:

```
x2goclient
```

#### 3. Create a New Session

1. Click on "Session" in the top menu, then select "New Session".
2. In the "Session" tab, fill in the following details:
```
   - Session name: Choose a memorable name (e.g., "UofM HPC")
   - Host: `itiger.memphis.edu`
   - Login: Your UofM username
   - SSH port: 22
   - Session type: XFCE
```
3. Click on the "Connection" tab and ensure "Try auto login (via SSH Agent or default SSH key)" is checked.

#### 4. Configure SFTP (Optional)

1. In the same session configuration window, click on the "SFTP" tab.
2. Check the box next to "Use SFTP file transfer".
3. You can specify a local and remote directory for file transfers if desired.

#### 5. Save and Connect

1. Click "OK" to save the session configuration.
2. Your new session should appear in the session list on the right side of the X2Go Client window.
3. Double-click on the session name to connect.

#### 6. Authentication

1. If prompted, enter your UofM password.
2. You may be asked to accept the server's SSH key fingerprint on first connection. Verify and accept it.

#### 7. Using SFTP

Once connected:

1. For file transfers, use the SFTP tab in the X2Go session window.
2. You can drag and drop files between your local system and the remote HPC.

### Troubleshooting

- If you encounter connection issues, ensure your UofM credentials are correct and that you're connected to the university network or VPN.
- For performance issues, try adjusting the connection speed and compression settings in the "Connection" tab of your session configuration.
