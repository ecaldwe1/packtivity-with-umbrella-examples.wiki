# Setting up your environment

## Create your virtual environment  
Instructions can be found here for setting up virtualenv and virtualenvwrapper:  
[https://github.com/ecaldwe1/packtivity-with-umbrella-examples/wiki/Creating-Virtual-Environments](https://github.com/ecaldwe1/packtivity-with-umbrella-examples/wiki/Creating-Virtual-Environments)

## Clone the schemas
You will need the yadage-schemas to run packtivity.  
The yadage-schema repository is located here: [https://github.com/ecaldwe1/yadage-schemas](https://github.com/ecaldwe1/yadage-schemas)  

In the terminal, navigate to the directory that you want to put all your code in for this project.

    git clone https://github.com/ecaldwe1/yadage-schemas.git
    cd yadage-schemas  
    python setup.py develop

## Install packages
You will likely need to install the following packages:
* graphviz
* libgraphviz-dev
* build-essential
* libssl-dev
* libffi-dev
* python-dev
* autoconf

You may already have all or some of these installed on your system, but all are necessary for packtivity to run properly.  
On Ubuntu, these can all be installed using `sudo apt-get install`.

## Clone packtivity
The packtivity repository is located here: [https://github.com/ecaldwe1/packtivity](https://github.com/ecaldwe1/packtivity)
 
    git clone https://github.com/ecaldwe1/packtivity.git
    cd packtivity
    python setup.py develop

## Install Docker
Information about installing Docker can be found here  
[https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository](https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository)

### Run Docker as regular user
You will need to run docker as a regular user, not as root. You can achieve this by following these steps once Docker is installed:  

    sudo groupadd docker
    sudo gpasswd -a $USER docker
    newgrp docker  

Then try: `docker run hello-world`

## Install Umbrella from source
The following link has all the versions of Umbrella available:  
[http://ccl.cse.nd.edu/software/downloadfiles.php](http://ccl.cse.nd.edu/software/downloadfiles.php)

I have found that installing from source tarball is the best way.  

While logged in as a regular user:

    wget http://ccl.cse.nd.edu/software/files/cctools-6.0.15-source.tar.gz
    gunzip cctools-6.0.15-source.tar.gz
    tar xvf cctools-6.0.15-source.tar
    cd cctools-6.0.15-source
    ./configure
    make
    make install
    export PATH=${HOME}/cctools/bin:$PATH

Installation instructions for other methods are found here:  
[http://ccl.cse.nd.edu/software/manuals/install.html](http://ccl.cse.nd.edu/software/manuals/install.html)