https://github.com/git-for-windows/git/releases/download/v2.8.4.windows.1/Git-2.8.4-64-bit.exe
=> SSH client를 위해 필요하다.

https://atlas.hashicorp.com/ubuntu/boxes/trusty64/versions/14.04/providers/virtualbox.box
vagrant box add ubuntu/trusty64 virtualbox.box

C:\Users\*\.vagrant.d\boxes\ubuntu-VAGRANTSLASH-trusty64
=> 이거 복사해서 붙여넣어도 된다.

vagrant init ubuntu/trusty64
vagrant up
vagrant ssh

sudo apt-get update
wget http://pkg.jenkins-ci.org/debian-stable/binary/jenkins_1.651.2_all.deb

sudo dpkg -i jenkins*
-------
apt-get --print-uris --yes install -f | grep ^\' | cut -d\' -f2 >downloads.list
wget --input-file downloads.list
-------

<Vagrantfile 변경후>
vagrant reload

vagrant destroy