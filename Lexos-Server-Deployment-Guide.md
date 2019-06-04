## Lexos Server Deployment Guide

- Setup server environment.
    - Download whichever version of [Anaconda](https://repo.continuum.io/archive/) is compatible with current WSGI (currently found under Anaconda3-5.2.0-Linux-x86-64.sh); install it and make sure it is added to the path.
    - Make sure node JS and [NPM](https://www.npmjs.com/) are installed and up to date.
        - (install node JS with the following command ```curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -```, followed by the command ```sudo apt install nodejs```
    - Install apache2.  
      ```sudo apt install apache2```
    - Install mod_wsgi library (For python 3).  
      ```sudo apt install libapache2-mod-wsgi-py3```
    - Enable mod_wsgi.  
      ```sudo a2enmod wsgi```

- Setup Lexos Repo
    - Download the branch you want to deploy as a zip file and unzip it. You can put the unzipped folder anywhere you want as long as you can find it. Alternatively, if you want to sync and keep the server always consistent with newest branch, you can `git clone` the repo. But you will need to [add SSH Key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) before you do so.
    - Make sure you have the most recent pip.
      ```pip install --upgrade pip```
    - Go to Lexos directory and install Python requirements.  
      ```pip install -r requirements.txt```
    - Go to `Lexos/lexos/static` and install javascript libraries.
      ```npm install```
        - ##### NOTE 
            - you must have git installed for this command to run successfully  ( ```sudo apt install git``` )
    - Stay in the directory and run the following command to get the secret key.
      ```head -c 24 /dev/urandom > secret_key```
    - This step is tricky and it is related to our current software structure. Go to `Lexos/lexos` directory, create a folder called `lexos` and move all other folders inside it besides `templates` and `static`.

- Create a `application.wsgi` file and paste the following code into it
    ```python
    import sys
    # Use your actual Anaconda path (assuming you have python 3.6)
    python_path = "home/user/your_anaconda_path/lib/python3.6/site-packages"
    # Use your actual Lexos path
    application_path = "home/user/your_Lexos_path/Lexos/lexos"
    
    # Append important paths.
    sys.path.append(python_path)
    sys.path.insert(0, application_path)
    
    from application import app as application
    ```

- Configure Apache server
    - Go to Apache configuration folder and go to `sites-available`
      ```cd /etc/apache2/sites-available```
    - Replace the content in `000-default.conf` with the following code:
      ```
      <VirtualHost *:80>
           ServerName lexos.com
           WSGIDaemonProcess lexos user=www-data group=www-data threads=number_of_threads
           WSGIScriptAlias / /directory of your application.wsgi file/application.wsgi

           <Directory /directory of your lexos app/Lexos/lexos>
               WSGIProcessGroup lexos
               WSGIApplicationGroup %{GLOBAL}
               Require all granted
           </Directory>
      </VirtualHost>
      ```
- Next, go to ```etc/apache2/``` and edit ```apache2.conf```. Go to the line that says ```<Directory />```, and change the line ```Require all denied``` to ```Require all granted```
- Final step and debug
    - Once you are done with all steps above run the following command to restart Apache server to apply changes
    
        ```sudo service apache2 restart```
    - If you need to debug the server, the error log can be found at `/var/log/apache2/error.log` (Use `sudo su` to get permission to access the folder first.)
    - You must run the `sudo service apache2 restart` every time a change is made to configuration file code. This is what applies your changes. 


(**Note**: This deployment guide targets _**Linux**_ environment.)