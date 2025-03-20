### What you need before hand
- Make sure you have your UCL CS credentials available. These credentials were given to us at the start of the masters programme in Sept'24. It was on an A4 sheet with your **username** and **password**.
- You can not run most projects without getting additional storage on UCL clusters. To do this, write a mail to hds@cs.ucl.ac.uk asking them for additional storage to run a coursework project.

### Connect to the proxy gateway
Run the following command in your terminal:
```bash
ssh <username>@csrw2.cs.ucl.ac.uk
```
where <username> is the username from the A4 sheet before.<br>
You will get a prompt to add a ssh-key fingerprint. Respond with 'y' to continue.<br>
Enter password when prompted. You would have now logged into the gateway.

### Connecting to a GPU Machine
UCL CS has multiple GPU machines available. You can check the list [here](https://tsg.cs.ucl.ac.uk/gpus/). Choose one of the machines that you want to login into.<br>
**After connecting to the proxy gateway**, run the following command in your terminal:
```bash
ssh <preferred-machine>@cs.ucl.ac.uk
```
You will get a prompt to add a ssh-key fingerprint. Respond with 'y' to continue.<br>
Enter password when prompted.

### Navigating to your directory
After logging into your chosen GPU machine, navigate to the directory with additional storage provided by the CS team (mentioned as the pre-requisite of this page).
```bash
cd /path/to/dir
```

### Additional things to be cautious about
- Make sure all your caches are in the additional-storage-directory
- Login into huggingface-cli before you run the code
