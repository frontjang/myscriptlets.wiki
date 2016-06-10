apt-get --print-uris --yes install mysql-server mysql-client redmine-mysql redmine imagemagick ruby-rmagick nginx thin | grep ^\' | cut -d\' -f2 >downloads.list
wget --input-file downloads.list
sudo dpkg -i *