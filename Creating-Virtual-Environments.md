## Create your virtual environment for the project

I use ********virtualenv******** and ********virtualenvwrapper******** to create virtual environments.

### Install virtualenv and virtualenvwrapper

**Virtualenv** is a tool which allows you to install different versions of Python packages on the same system.  
Basically, it creates virtual environments for you to work from and change among for your various projects. 

Install it using pip:

    pip install virtualenv

**Virtualenvwrapper** is, as it sounds, a wrapper for virtualenv.  
It allows you to create and change between virtual environments more conveniently. 

Install it using pip:
    
    pip install virtualenvwrapper

### Create a working directory for your virtualenvs. I use ~/.virtualenv
    
    mkdir ~/.virtualenvs

### Update your .bash_profile with virtualenv settings:

    # load virtualenvwrapper
    source /usr/local/bin/virtualenvwrapper.sh
    # set where virtualenvwrapper will create new virtualenvs
    export WORKON_HOME=$HOME/.virtualenvs
    # use the same directory for virtualenv as virtualenvwrapper`
    export PIP_VIRTUALENV_BASE=$WORKON_HOME

Then:
    `source ~/.bash_profile`

### List of commonly used commands
* `mkvirtualenv` (create a new virtualenv)
* `rmvirtualenv` (remove an existing virtualenv)
* `workon` (change the current virtualenv)
* `deactivate` (deactivate virtualenv, which calls several hooks)

See:

[http://virtualenvwrapper.readthedocs.org/en/latest/](http://virtualenvwrapper.readthedocs.org/en/latest/)  
[https://virtualenv.readthedocs.org/en/latest/](https://virtualenv.readthedocs.org/en/latest/)