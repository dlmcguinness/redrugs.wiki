# How to run ReDrugs systems on your local virtual machine:

### 1. Running Environment:

Rui is running ReDrugs system on Ubuntu-12.04.4-desktop-i386 in VMware, you can use any other system, but please keep in mind that the command lines used in this how-to is only Ubuntu-like OS specific

Clean install the Ubuntu in your virtual machine, nothing dependencies needed before you set up the running environment by following this how-to

### 2. System configuration:

a) go to this link and hit the download zip at the right bottom corner, save this zip file into any your local directory (Rui saved this file in ~/Downloads/)

b) unzip "redrugs.zip" file into any directory you like (Rui unzipped this file under ~/Desktop/ )

c) download this [rdflib file](https://www.dropbox.com/s/9zl21lum33axx0p/rdflib.tgz), unzip it under any directory you like (Rui unzipped this file under ~/Desktop/ )

d) (ignore this if you have already installed virtualenv) install virtualenv : a good reference is here and here. You can open up your terminal and type

    `sudo easy_install virtualenv`

e) create a virtualenv folder called venv: assume you are under ~/Desktop/ directory, you can open up the terminal and type

    'virtualenv --no-site-packages venv'

so that venv folder is created under ~/Desktop/venv

f) Try to activate this virtualenv: type in your terminal the following commands

    `cd venv/`
    `source bin/activate`

g) install rdflib: type the following command in your terminal

    `cd rdflib`
    `python setup.py install`

h) under melagrid/redrugs directory, run

    `python setup.py develop`

It's should be successful. If not, please contact [Rui Yan](http://tw.rpi.edu/web/person/RuiYan)

h) install the following dependencies

    `pip install pylons`
    `pip install webhelpers`
    `pip install gearbox`
    `pip install Werkzeug`

i) in your terminal type:

    `sudo apt-get install libtidy-dev`

j) change your listening port by opening development.ini file under melagrid/redrugs if necessary (the default port is 8080 in development.ini, but if this port is occupied by others (like tomcat, etc), you can change the port manually to others, Rui changed it into 8085

k) in your terminal run:

    `gearbox serve --debug`

You will see in your terminal that it's running

l) open your browser, type "localhost:8085/redrugs" , you will see that it's running (8085 is the port, you can change it according to step j)

Then, you are good to go!

Trouble shooting:
If you typed

    `gearbox serve --debug`

and you see problems like 'pkg_resources.DistributionNotFound: XXX', you need to install the xxx package. Rui has went through this instruction on 7/14/2014, and found that one need to install the following packages between the above Step j and Step k. They are:

`pip install pytidylib`
`pip install python-dateutil`
`pip install tw2.core`
`pip install transaction`
`pip install crank`
