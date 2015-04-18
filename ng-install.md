
check out repository

cd ~/git/
sudo apt-get install git
sudo apt-get install npm
sudo npm -g install grunt-cli karma bower
sudo ln -s /usr/bin/nodejs /usr/bin/node

http://www.saltycrane.com/blog/2014/11/how-install-grunt-ubuntu-1404/



sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update 
sudo apt-get install nodejs
# remove a conflicting install of npm that I had tried earlier
sudo apt-get update && sudo apt-get -y dist-upgrade
sudo npm install -g grunt grunt-cli grunt-contrib-clean grunt-replace grunt-contrib-concat grunt-contrib-watch grunt-contrib-jasmine grunt-contrib-connect grunt-saucelabs grunt-gitinfo
sudo npm -g install karma bower
bower install
sudo npm install
grunt watch




