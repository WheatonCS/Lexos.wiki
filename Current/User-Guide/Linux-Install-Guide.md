# Linux Manual Installation Guide

#### (for current development Master branch)

## Overview:

1. [About *Lexos*](#about-lexos)
2. [Installing Python and Anaconda](#installing-anaconda)
3. [Downloading and Extracting _Lexos_](#downloading-lexos)
4. [Starting and Launching _Lexos_](#starting-lexos)
5. [Quitting Lexos](#quitting-lexos)

### <a name='about-lexos'></a> About _Lexos_

_Lexos_ is an integrated workflow of tools to facilitate computational text analysis, presented in a web-based interface. Lexos is written primarily in Python 3.8 using the [*Flask*](http://flask.pocoo.org/) microframework, based on Werkzeug and Jinja 2. A heavy dose of Javascript and CSS is included on the front-end. We increasingly incorporate the wiz from [*D3.js*](http://d3js.org/) in our visualizations and the power in the [*scikit-learn*](http://scikit-learn.org/stable/) modules for text and statistical processing.

### <a name='installing-anaconda'></a>Installing Python and Anaconda

If you do not already have Python v3.8 installed on your computer, we recommend installing it through the free Anaconda distribution.[[1](#n1)] If you already have Python, Anaconda will run alongside your current installation

1. Visit the Anaconda downloads page on the web: [https://www.anaconda.com/download/](https://www.anaconda.com/download/). Locate the **Linux symbol** on the screen (the penguin); click on this **Linux** link to get to **Anaconda For Linux Installer**.
   ![](User-Guide/installation-guide-images/linux_option.png)
2. Download the **Python 3.8 version 64-Bit (x86) Installer** by clicking on the green Download button.
   ![](User-Guide/installation-guide-images/linux_python.png)
3. After locating the install script (e.g., in `Downloads/` by typing `cd Downloads` in a terminal), run the (bash) shell installer by typing the following into your terminal:

```
bash Anaconda3-5.2.0-Linux-x86_64.sh 
```

> *Note: A newer version of Anaconda may have a new version number; check your exact filename.*

Follow the instructions on the screen ensuring that you type in `yes` when the terminal prompts you to install location to PATH in your `/home/user/.bashrc` or simply follow the install instructions at [https://docs.continuum.io/anaconda/install/linux](https://docs.continuum.io/anaconda/install/linux). Close the terminal when you are done.

You should now verify that we have installed it correctly. To do this, follow the instructions below:

1. Open an entirely new terminal window. This is important to ensure that your `$PATH` includes Anaconda.
2. Type `echo $PATH`and hit the `Enter` key.

You should see a response that lists a number of file paths to various folders and executables in yout system. If you do not 
see `anaconda3/bin/python` somewhere in this list (likely at the beginning), then you did not open a new terminal window or you did not update your PATH 
variable during the Anaconda installation. We recommend that you uninstall Anaconda and try to install it again, following the 
instructions above. To uninstall Anaconda, type `rm -rf ~/anaconda3`, replacing `anaconda3-5.2.0` with the 
name of the Anaconda directory, if it is different. Hit the `Enter` key. 

>Note: If any odd errors occur ensure your terminal is displaying something like `user@devicename` as your location, otherwise exit and open a new terminal.

### <a name='downloading-lexos'></a> Downloading and Extracting _Lexos_

To download _Lexos_, enter [https://github.com/WheatonCS/Lexos](https://github.com/WheatonCS/Lexos) in your browser's address bar.
This will take you to the current version of Lexos:

![](User-Guide/installation-guide-images/download.png)

Under the clone or download, download the zip file.

Once the _Lexos_ zip archive has downloaded, right-click on the zip icon (in your Downloads), and select **Extract** or **Open With > Archive Manager**. Choose where you would like to install _Lexos_ and click **Extract**. If you wish, you may change the name of the extracted folder from `Lexos-master` to `Lexos`. In the instructions below, we will assume that you did this and that you extracted the `Lexos` folder to the Desktop.

### <a name='starting-lexos'></a> Starting and Launching _Lexos_

**Important: Close your current terminal window and open a new one.**

In most cases, the terminal window will open in your computer's user account directory. It will show your location by displaying something like `user@devicename`. If the command prompt says something else, you may need to navigate to this folder.

Now navigate to the `Lexos` folder by typing `cd Desktop/Lexos` and hit the `Enter` key. If you encounter an error, make sure that you are starting in your user account folder, that the Lexos folder is on the Desktop, and that it is called `Lexos`. The terminal should now display something like `user@devicename: ~/Desktop/Lexos`.

Type `pip install -r requirements.txt` and hit the `Enter` key. This is a one time requirement to update the additional packages needed to run _Lexos_. When the update is completed you should see a message on your terminal window.

**Note:** The Lexos Bootstrap Consensus Tree tool is still in Beta. If run encounter an error installing `biopython` or `scikit-bio`, download the version of _Lexos_ without this tool and try again.

Now navigate to the `frontend` folder by typing `cd Desktop/Lexos/lexos/frontend` and hit the `Enter` key. Type `npm install` and hit `Enter` key. If you do not have `npm` installed follow the instructions [here](https://www.npmjs.com/get-npm) (you may need to restart your computer after installation). This will install the final requirement to run _Lexos_.

Type `python run.py` and hit the `Enter` key. This will start _Lexos_. It may take a minute to see a response the first time you run the command because Python has to reconfigure some of the project files for your computer. But shortly after you should see the following:

```
Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
Restarting with stat
Debugger is active!
Debugger PIN: 236-087-009
```

**Important:** Keep the `python run.py` command running while you use _Lexos_. You may minimize the terminal window, **but do not close it**.

Once you see the message above, you are ready to launch _Lexos_. Go to a web browser and enter `localhost:5000` in the address bar. We recommend using either Firefox or Chrome (other browsers are not supported and may not work with _Lexos_). You will soon see the _Lexos_ upload page. For information about using _Lexos_, click the "Gear" icon at the top right of the screen.

**Note:** Because your computer is acting as both the web server and the user of _Lexos_, you may need to hit the **Reset** button in the top right corner of the **Upload** page to make sure files from any previous sessions are purged.

### <a name='quitting-lexos'></a> Quitting _Lexos_

To quit _Lexos_ simply close your browser window and close the terminal window running `python run.py`.

_Last edited: February 14, 2021_ by Caleb Braddick  

<a name='n1'></a>[1] [Anaconda](https://docs.continuum.io/anaconda/) is a free distribution of the Python programming language for large-scale data processing, predictive analytics, and scientific computing, that aims to simplify package management and deployment. As of August 2017, Anaconda includes 720+ of the most popular Python packages, including most of the packages needed for _Lexos_.