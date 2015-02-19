# How to run ReDrugs systems on your local virtual machine:

an updated version of system installation with troubleshooting: http://tw.rpi.edu/web/redrugs_doc

### 1. Running Environment:

Rui is running the ReDrugs system on Ubuntu-12.04.4-desktop-i386 in VMware. You can use any other system, but please keep in mind that the command lines used in this how-to is only Ubuntu-like OS specific

Clean install Ubuntu in your virtual machine, no dependencies are needed before you set up the running environment by following this how-to.

### 2. System configuration:

a) go to the [main page](https://github.com/dlmcguinness/redrugs) and download the zip into any your local directory

b) unzip "redrugs.zip" file into any directory you like.  

c) (ignore this if you have already installed virtualenv) install virtualenv : open up your terminal and type

    sudo easy_install virtualenv

d) open up your terminal and navigate to the redrugs folder. Enter the following command to create a virtual environment folder called venv, install dependencies, and activate the virtual environment:

    virtualenv venv
    venv/bin/pip install tg.devtools
    source venv/bin/activate
   
e) Next, navigate back to the redrugs folder and run the following commands:

    python setup.py develop
    pip install -e .

* You may need to install numpy and the C complier manually if you get an error with installing numpy: 

        sudo apt-get install python-pip python-dev build-essential
        pip install numpy
        sudo apt-get install gfortran libopenblas-dev liblapack-dev

It's should be successful (but there may be an error with blas. If not, submit an issue.

k) change your listening port by opening development.ini file if necessary (the default port is 8085 in development.ini).

l) The start the gearbox http server, type the follow command:

    gearbox serve

While developing you may want the server to reload after changes in package files (or its dependencies) are saved. This can be achieved easily by adding the --reload option::

    gearbox serve --reload 

You will see in your terminal that it's running

m) open your browser, type "localhost:8085/redrugs" , you will see that it's running (8085 is the port)
Then, you are good to go! 

To start the system again, you must activate your venv folder and use the gearbox serve command. 

### 3. Mac OSX Installation Debugging:

a) If you are trying to install ReDrugS on system on Mac OSX, you may run into the following error - "SystemError: Cannot compile 'Python.h'. Perhaps you need to install python-dev|python-devel." It is advised to install numpy and scipy separately, as:  
    `pip install numpy`    
    `pip install scipy`

b) If you run into the error "don't know how to compile Fortran code on platform 'posix' error: Setup script exited with error: library dfftpack has Fortran sources but no Fortran compiler found", please execute the command:    
    `brew install gcc`    
These commands should be executed before the command:    
    `python setup.py develop`