Offline installation
=====================

# 1. download nodejs
https://nodejs.org/dist/v16.14.0/node-v16.14.0-linux-x64.tar.xz

# 2. upload file to server, extract file
~~~bash
tar xvf node-v16.14.0-linux-x64.tar.xz
mv node-v16.14.0-linux-x64 /opt
~~~

# 3. Set the system environment variable for Node.js
~~~bash
$ vi /etc/profile.d/nodejs.sh

#!/bin/sh
export PATH=/opt/node-v16.14.0-linux-x64/bin:$PATH
~~~

# 4. Restart your terminal or access session to make the environment variable effective.
~~~bash
source /etc/profile.d/nodejs.sh
~~~

# 5. Verify the installation with the following commands
~~~bash
$ node -v
$ npm -v
~~~

# 6. download centos-7-sclab-mysql-connector.tar

# 7. upload and extarct-file
~~~bash
tar xvf centos-7-sclab-mysql-connector.tar
~~~

# 8. update .env file
~~~bash
$ vi .env

INTERVAL_MS=1000
APM_MQTT_TOPIC=topic
APM_MQTT_HOST=host
APM_MQTT_CLIENT_ID=clientid
APM_MQTT_ID=id
APM_MQTT_PASSWORD=password
# FILE_SYSTEM=/dev/disk2s2,/dev/disk1s3
~~~

# 9. Start
~~~bash
./run.sh
~~~