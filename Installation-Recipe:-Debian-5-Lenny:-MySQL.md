Pure:

	apt-get install mysql-server
		
For some reason mysql brings along a mail server. Turn it off.

	/etc/init.d/exim4 stop
	update-rc.d -f exim4 remove
	cd /etc && hg addremove && hg ci -m 'update-rc.d -f exim4 remove'

JDBC+WebObjects-happy:

	apt-get install libmysql-java
	# Put the .jar where WO will find it.
	ln -s /usr/share/java/mysql-connector-java.jar /opt/Local/Library/WebObjects/Extensions