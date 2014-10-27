## Operating Environment

The OCL operating environemnt is as follow:

- all outside request is handled by nginx
  - nginx users named virtualhost to distinguish types of request, currently beta.openconceptlab.org and api.openconceptlab.org
- both API and WEB django applications run internally on specific ports responding only to localhost request
- both applications use gunicorn and wsgi
- supervisor is used to control the django applications
- both applications run under the deployment user account

## starting/stopping

### Django applications

- to start and stop the django applications, simply use the supervisor control commands using the deployment user account:

```
supervisorctl stop
supervisorctl start

# or

supervisorctl restart
```
Note that supervisorctl also has an interactive mode. Just enter `supervisorctl` to try.

Normally, you can just use the __fabric__ commands to start/stop the servers remotely.

### supervisor

The supervisor daemon starts via system startup normally. To start/stop/restart it manually (as root):

```
/etc/init.d/supervisord start
/etc/init.d/supervisord stop
/etc/init.d/supervisord restart
```


### nginx

The nginx light weight web server starts via system startup normally. To start/stop/restart it manually (as root):

```
/etc/init.d/nginx start
/etc/init.d/nginx stop
/etc/init.d/nginx restart
```


## log files


