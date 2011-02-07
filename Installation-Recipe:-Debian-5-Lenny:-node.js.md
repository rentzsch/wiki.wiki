as root:

	apt-get update; apt-get install build-essential python libssl-dev
	cd; git clone git://github.com/ry/node.git && cd node
	./configure && make && make install

to run a certain version:

	cd ~/node && git checkout origin/v0.2
	make distclean && ./configure && make && make install
	