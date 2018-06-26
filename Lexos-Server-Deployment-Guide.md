## Lexos Server Deployment Guide

- Setup server environment.
    - Download latest [Anaconda](https://www.anaconda.com/download/#linux); install it and make sure it is added to the path.
    - Make sure [node JS](https://nodejs.org/en/) and [NPM](https://www.npmjs.com/) are installed and up to date.
    - Install apache2.  
      ```sudo apt install apache2```
    - Install mod_wsgi library (For python 3).  
      ```sudo apt install libapache2-mod-wsgi-py3```
    - Enable mod_wsgi.  
      ```sudo a2enmod wsgi```
- Setup Lexos Repo
    - Download the branch you want to deploy as a zip file and unzip it. You can put the unzipped folder anywhere you want as long as you can find it. Alternatively, if you want to sync and keep the server always consistent with newest branch, you can `git clone` the repo. But you will need to [add SSH Key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) before you do so.
    - Go to Lexos directory and install Python requirements.  
      ```pip install -r requirements.txt```
    - Go to `Lexos/lexos/static` and install javascript libraries.  
      ```npm install```
    - This step is tricky and it is related to our current software structure. Go to `Lexos/lexos` directory, create a folder called `lexos` and move all other folders inside it besides `templates` and `static`.



(**Note**: This deployment guide targets _**Linux**_ environment.)