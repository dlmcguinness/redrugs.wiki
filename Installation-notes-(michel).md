1. Clone the github repository

 `git clone git@github.com:dlmcguinness/redrugs`

2. Select the latest python

 `which python`
 
 `python --version` 
 
 `scl enable python27 bash`

3. Setup virtualenv

  `cd redrugs`
  
  `pip install virtualenv`
  
  `virtualenv venv --system-site-packages`

  `venv/bin/pip install tg.devtools`

  `source venv/bin/activate`

4. Install any additional packages

  `pip freeze` 
  
  `pip install --upgrade MarkupSafe`
 
  `pip freeze` 

5. Setup the environment

 `python setup.py develop`

 `pip install -e .`

6. Configure the server
 
 `nano development.ini`

 `gearbox serve`

7. Setup the remote SPARQL endpoint. Should be a blazegraph installation

 `nano model/__init__.py`

 `edit the endpoint`

