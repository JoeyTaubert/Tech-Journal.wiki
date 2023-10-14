# Pushing Files to GitHub Using Git Bash (Windows)
___
For this example I will be using the directories I created for SYS-255. I have directories for weeks 01-15 with subdirectories in each called "class" and "homework". 

*Ensure the files are in the correct local directory that reflects where it will be on GitHub*

For this example, I copied a powershell script *parseLogs.ps1* to *C:\Users\joey.taubert-adm\DNE-255\Week08\homework*.

Open Git Bash using the Windows search bar. 

I then navigate to the directory where the files I want to push are located using **cd**. 

I can use **git add (file path)** to add a file or **git add .** to add all files to the next commit.

Next, I issue the **git commit -m 'message related to the change'**. 

Finally I use **git push -u origin main**. This will copy the files from the local directory and push to GitHub. 

Enter the passphrase for the key.

**NOTE THIS IS NOT A GUIDE FOR SETTING UP THE REPOSITORY**

Reference: [datacamp.com](https://www.datacamp.com/community/tutorials/git-push-pull)


___

To clone a repository:

Retrieve the HTTPS clone link from GitHub.

Go to GitBash.

Execute _git clone (link)_.

Log in via web browser.

Done!

You can also use an SSH key to do this.

Generate key on workstation.

Add to github settings.

Then you can clone the repository (git clone (URL from github).

Enter passphrase.

[Reference](https://medium.com/@sangeethkumar.tvm.kpm/how-to-connect-your-github-repository-using-ssh-key-fcfbf0d62eb6)
___ 
# Clone Repo using Git (Linux)

1. Install Git on your box
<pre>
apt get update
apt install git -y
</pre>
2. Create an RSA keypair
<pre>
ssh-keygen
</pre>
3. Copy the /home/user/.ssh/id_rsa.pub text
4. Go to GitHub repository settings
5. Click "Add deploy key" 
6. Copy in the key 
7. Check on "Allow write permissions" and then OK
8. Click on the "Code" section
9. Click on the green "<> Code" dropdown
10. Copy the "SSH" tab
11. On the linux device, run <code>git clone git@github.com...</code>

# Pushing Files
1. First time, run <code>git config --global user.name "(username)"</code> and <code>git config --global user.email "(email)"</code>.
2. Use <code>git add (file/directory)</code>. Optionally, can use <code>git add .</code> to add all files.
3. Run a <code>git commit -m "Message"</code>
4. Finally, run <code>git push</code>


# Reconsiling Conflicts
## Rebase After Large File Issues
[medium.com](https://medium.com/analytics-vidhya/tutorial-removing-large-files-from-git-78dbf4cf83a)