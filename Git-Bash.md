### Pushing Files to GitHub Using Git Bash
___
For this example I will be using the directories I created for SYS-255. I have directories for weeks 01-15 with subdirectories in each called "class" and "homework". 

First, open Git Bash using the Windows search bar. 

I then navigate to the directory where the files I want to push are located. I can use **git add (file path)** to add a file or **git add .** to add all files to the next commit.

Next, I issue the **git commit -m 'message related to the change'**. 

Finally I use **git push -u origin main**. This will copy the files from the local directory and push to GitHub. 

**NOTE THIS IS NOT A GUIDE FOR SETTING UP THE REPOSITORY**

Reference: [datacamp.com](https://www.datacamp.com/community/tutorials/git-push-pull)