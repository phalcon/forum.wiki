## OAuth

Phosphorum uses [Github as authentication system][:oauth:], you need a `Client ID`, a `Secret ID` and a `Redirect Uri` to be set up in the configuration (`app/config/config.php`).

[:oauth:]: https://developer.github.com/v3/oauth/

## Starting the Beanstalkd client

A PHP client to deliver e-mails must be enabled in background:

```sh
$ php forum notifications:queue &
```

You can serve it with [Supervisor][:superv:] by using following config:

```ini
; ------------------------------------------------------- ;
; /etc/supervisor/conf.d/notifications-queue.conf         ;
;                                                         ;
; This is an example.                                     ;
; Please update the config according to your environment  ;
; ------------------------------------------------------- ;
[group:forum]
programs = queue
priority = 35

[program:queue]
command = /usr/bin/php forum notifications:queue
directory = /var/www/forum
process_name = %(program_name)s
startsecs = 0
autostart = true
autorestart = true
user = www-data
stderr_logfile = /var/www/forum/app/logs/notification_queue.err.log
stdout_logfile_maxbytes = 0
stdout_logfile = /var/www/forum/app/logs/notification_queue.out.log
stderr_logfile_maxbytes = 0
```

**Note:** This example use the following environment:

+ Full path to the project php: `/usr/bin/php`
+ Full path to the project: `/var/www/forum`
+ Full path to the project logs: `/var/www/forum/app/logs`

[:superv:]: http://supervisord.org/