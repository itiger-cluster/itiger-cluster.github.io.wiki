
## Completing the Form

Hello, and thank you for your interest in iTiger! To begin the process of gaining access to the iTiger HPC, you must begin with filling out the form found on the [requests page](https://itiger-cluster.github.io/requests/). Note that the form is different for internal and external users (in this case, "internal" means you are affiliated with the University of Memphis and "external" means you are not affiliated).

Please wait for 3 - 5 business days to recieve a response from the University of Memphis IT department.



---

## Setting Up Software / Terminal

Once you have recieved an email from IT, your next steps are to set up your device to connect to the HPC.

<strong>For External Users:</strong>
 If you are an external user, it is important to know that the only way to access the UofM HPC is by being connected to the University of Memphis network by VPN. Setting up this VPN is relatively simple--follow these [tutorials](https://www.memphis.edu/umtech/solutions/vpn.php) provided by the University of Memphis.


<strong>For Windows Users:</strong>
 In order to access the HPC, you must download either [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) or [mobaXterm](https://mobaxterm.mobatek.net/).

 Once you have installed PuTTY, execute the program, and you should see a window that looks like this:
<br/>

![PuTTY details](https://itiger-cluster.github.io/assets/img/configuration.png)

For the entry titled `Host Name`, enter `bigblue.memphis.edu`. Keep the other options as default, and click on `Open`.

<br/>

From then, you'll see a new terminal window open up. When it says `login as:`, put in your UofM username. The password it asks for next is just your password that you use to login to your UofM account.

<br/>
 <strong>For Linux and MacOS:</strong>
 You can gain access by logging in with "ssh" via the terminal or shell:

````markdown
ssh [username]@hpclogin.memphis.edu
````
```` markdown
ssh [username]@bigblue.memphis.edu
````
In addition, X2Go works on both MacOS and Windows. Here is how to connect to the HPC:
<ul>
<li>Host: hpclogin.memphis.edu</li>
<li>Login: username[your UofM username]</li>
<li>SSH Port: 22</li>
<li>Session Type: XFCE</li>
</ul>

In both cases, after you entered in your valid login information, you should see the words <strong>BIG BLUE</strong> printed onto your terminal:

<br/>

![Big Blue on Terminal](https://itiger-cluster.github.io/assets/img/terminal.png)

<br/>

You have now learned how to connect to the HPC!

