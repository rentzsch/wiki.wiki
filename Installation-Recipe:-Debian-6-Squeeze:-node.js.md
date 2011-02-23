as root:

	apt-get update; apt-get install build-essential python libssl-dev
	cd; git clone git://github.com/ry/node.git && cd node
	git checkout v0.4
	./configure && make && make install

[npm](https://github.com/isaacs/npm):

	git clone http://github.com/isaacs/npm.git; cd npm; make install