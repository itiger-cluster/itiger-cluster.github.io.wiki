```
Bad permissions. Try removing permissions for user: [DESKTOP NAME]\\[USER NAME] on file C:/Users/[USER]/.ssh/config.
Bad owner or permissions on C:\\Users\\[USER]/.ssh/config
```

Try this method to solve the above:
1. Go to your **config** file, found at `C:\\Users\\[USER]/.ssh/config`. 
2. Right-click and head to the `Security` tab.
3. For every other entity other than your current user, select "Edit" and disable `Full Control`.
4. Hit "Apply" and complete the edit. Now, you should be able to log in to iTiger!

_If your issue has not been resolved, please submit a ticket [here](https://github.com/itiger-cluster/itiger-cluster.github.io/issues)._