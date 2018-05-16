This page describes how to set up Github and install PyCharm and the necessary Python libraries required to work on the Lexos project.

# 1. Create User on Linux Box
1. Get a csadmin to authorize creation of a new account.
2. Create a username and password
3. All members of Lexos team must now be added to the Wheaton CS Organization.
# 2. Download PyCharm Professional
1. Open terminal (ctrl-alt-t).
2. Enter sudo snap install pycharm-professional --classic
3. Create Jetbrains Student Account
   1. [Create Account](https://account.jetbrains.com/login)
   2. Create new account using your Wheaton Email
4. Open PyCharm
5. Log into your student account
# 3. Download Anaconda Python 3.6
1. [Download Anaconda](https://www.anaconda.com/download/)
2. Open terminal (ctrl-alt-t) and enter: 
3. `bash Anaconda3-5.1.0-Linux-x86_64.sh`
# 4. Generate your SSH Key
[Follow the Steps in This Link](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
# 5. Add SSH Key to your GitHub
[Follow the Steps in This Link](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/
)
# 6. Clone ToyRepo and Lexos Repositories
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/github_cloning_help.png)
1. On your terminal, go to the directory where you want to have the repository. 
2. It is best to have the repository on your Desktop. 
   1. Copy the SSH from the github page. Refer to the image.
   2. Then on your terminal, go to the Desktop directory.
      1. `cd Desktop`
      2. `git clone git@github.com:WheatonCS/ToyRepo.git`
      3. `git clone git@github.com:WheatonCS/Lexos.git`
# 7. Install Python packages and Javascript libraries
1. Install pip:
     `sudo apt install python-pip`
2. Install the requirements.txt which is the python-packages: 
     `pip install -r requirements.txt`
3. Install Javascript library:
     `npm install`
# Infographic for GitHub Pushing/Pulling/Merging/Committing
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/github_help.PNG)



























