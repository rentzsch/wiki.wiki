as root:

	cd
	git clone git://github.com/creationix/nvm.git ~/nvm
	echo '. ~/nvm/nvm.sh' >> ~/.profile
	. ~/nvm/nvm.sh
	nvm ls-remote
	nvm install 0.8.16
	nvm alias default 0.8

Remember, even version numbers are stable, odd are unstable.