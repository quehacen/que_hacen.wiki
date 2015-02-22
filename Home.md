Welcome to the que_hacen wiki!

#** Installation of Nodejs on Ubuntu** 

Execute command on terminal to install Nodejs

`sudo apt-get update`

`sudo apt-get install nodejs`

install Nodejs NPM 
If the package in the repositories suits your needs, this is all that you need to do to get set up with Node.js. In most cases, you'll also want to also install npm, which is the Node.js package manager. You can do this by typing:

`sudo apt-get install npm`

# **Installation of Nodejs on Centos**

Execute command on terminal to install Nodejs
Now, we pick the latest compressed source archive from Node.js website at http://nodejs.org/download/.

`wget http://nodejs.org/dist/v0.10.4/node-v0.10.4.tar.gz`

We could and should replace the url and use the more recent version of node.js, if there is one. Next, we are uncompressing the source files and move into that directory.

`tar zxf node-v0.10.4.tar.gz`
`cd node-v0.10.4`


There are a few packages that we need to download from the CentOS repositories in order to compile the code. Use yum to get these now:

`sudo yum install gcc gcc-c++`


Now the source for Node.js is extracted and we're in the source directory. We can now prepare our compiler commands, by executing the configure script:

`./configure`

It will read the properties of our system to prepare compiler flags. Ie. it could be a system architecture (32/64bit, CPU specific flags etc). With it, we're ready to actually compile the source now. To do that, just type:

`make`

`make install`


install Nodejs NPM 
If the package in the repositories suits your needs, this is all that you need to do to get set up with Node.js. In most cases, you'll also want to also install npm, which is the Node.js package manager. You can do this by typing:

`sudo yum install epel-release`

`sudo yum install npm`


# **Qué hacen los diputados**

Git Clone this Repository

`git clone git://github.com/quehacen/que_hacen.git`

`cd que_hacen`

or Download Zip

`https://github.com/quehacen/que_hacen/archive/master.zip`

There are some required NPM for this repository

`sudo npm install node.io`

`sudo npm install mongodb`

`sudo npm install optimist`

`sudo npm install async`


now you can execute qh.js  with the following parameter

`node qh.js`

Options:
  -a  Download links to sessions
  -b  Download session html
  -c  Populate iniciativa & votacion
  -d  Download votacion XML files
  -e  Download iniciativa html
  -f  Export votaciones
  -g  Export participacion
  -i  Database Info


