# Build.properties

This property file is read by pom.xml. The pom is a generic file, with your system specific values being stored in this property file.
```
# Copy build.properties.example to build.properties file
# and change the properties values to that of your system.
win.key.private=C:\PuTTY\id_rsa_jurek.ppk
lin.key.private=/media/veracrypt1/id_rsa_hp_jurek
linux.pidemo.dir=/home/pi/pidemo
```
The last line refers to the location on your Raspberry Pi of the pidemo directory. That is where you store pidemo specific files. The executable jar goes to /home/pi/pidemo/dist directory, the project config file config.properties, goes here as well. The pidemo.log goes to log directory: /home/pi/pidemo/log.  

The private keys location is used by pom.xml to connect password less to the Pi from your laptop (Windows or Linux) via ssh.
