# Using Foreman to export a Procfile as an Upstart service

> **Upstart** is an event-based replacement for the /sbin/init daemon which handles starting of tasks and services during boot, stopping them during shutdown and supervising them while the system is running.

> It was originally developed for the Ubuntu distribution, but is intended to be suitable for deployment in all Linux distributions as a replacement for the venerable System-V init.  

Doing an **ls** in the **/etc/init** folder will show several services that were set up during the system installation (e.g. Ubuntu), and these instructions are just adding a new upstart service to handle **Resque**, **Resque Scheduler**, and possibly **Thin**.

### First login using the rails-app-user account

### Now go to the `opendevdata` rails app root folder

```
cd /var/www/opendevdata
```

*Note* I typically deploy most apps to `/var/www/` following the spirit of Apache that flies above us.

Located in this folder are several example Procfiles.

***

# (1) Only do this if you are using Apache and Passenger

## A Procfile suitable for Apache and Passenger

```
worker: bundle exec rake resque:work QUEUE=*
scheduler: bundle exec rake resque:scheduler
```
ensure the file is saved with the name Procfile, as this is what foreman is looking for by default.


### Use Foreman to export this Procfile as an Upstart service

```
- if ruby from source:
sudo bundle exec foreman export upstart /etc/init -a opendevdata -d /var/www/opendevdata -u www-data -c worker=3,scheduler=1
... or ...
- if ruby via rvm:
rvmsudo bundle exec foreman export upstart /etc/init -a opendevdata -d /var/www/opendevdata -u www-data -c worker=3,scheduler=1
```

now view the results in the **/etc/init** folder:

```
ls /etc/init
... the output should be similar to:
opendevdata.conf
opendevdata-web.conf
opendevdata-web-1.conf
opendevdata-web-2.conf
opendevdata-web-3.conf
opendevdata-worker.conf
opendevdata-worker-1.conf
opendevdata-worker-2.conf
opendevdata-worker-3.conf
opendevdata-scheduler.conf
opendevdata-scheduler-1.conf
```

it is now possible to start/stop the Resque workers and scheduler using these commands:

```
sudo service opendevdata stop
sudo service opendevdata start
```

See the bottom of this page for instructions on how to enable this service to start on server reboot.

***

# (2) Only do this if you are using Nginx and Thin app servers

## A Procfile suitable for Nginx and Thin

```
web: bundle exec thin start -p $PORT
worker: bundle exec rake resque:work QUEUE=*
scheduler: bundle exec rake resque:scheduler
```
ensure the file is saved with the name Procfile, as this is what foreman is looking for by default.


### Use Foreman to export this Procfile as an Upstart service

```
- if ruby from source:
sudo bundle exec foreman export upstart /etc/init -a opendevdata -d /var/www/opendevdata -u www-data -c web=3,worker=3,scheduler=1
... or ...
- if ruby via rvm:
rvmsudo bundle exec foreman export upstart /etc/init -a opendevdata -d /var/www/opendevdata -u www-data -c web=3,worker=3,scheduler=1
```

now view the results in the **/etc/init** folder:

```
ls /etc/init
... the output should be similar to:
opendevdata.conf
opendevdata-web.conf
opendevdata-web-1.conf
opendevdata-web-2.conf
opendevdata-web-3.conf
opendevdata-worker.conf
opendevdata-worker-1.conf
opendevdata-worker-2.conf
opendevdata-worker-3.conf
opendevdata-scheduler.conf
opendevdata-scheduler-1.conf
```

it is now possible to start/stop the Thin app servers, and the Resque workers and scheduler using these commands:

```
sudo service opendevdata stop
sudo service opendevdata start
```

See the bottom of this page for instructions on how to enable this service to start on server reboot.

***

# Automatically start opendevdata services when server is rebooted

To start opendevdata services at boot do:

```
sudo nano /etc/init/opendevdata.conf
```

then add the following line to the top of the file:

```
start on runlevel [2345]
```

then save, and now anytime the server is rebooted the osprotect services will start.

***

**Also, a nice benefit of using Upstart is that it will monitor these services and if any are killed/die then it will restart them.**

***