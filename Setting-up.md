## OAuth

Phosphorum uses [Github as authentication system][:oauth:], you need a `Client ID` and a `Secret ID`
to be set up in the configuration (`app/config/config.php`).

[:oauth:]: https://developer.github.com/v3/oauth/

## Starting the Beanstalkd client

A PHP client to deliver e-mails must be enabled in background:

```sh
$ php scripts/send-notifications-consumer.php &
```

You can serve it with [Supervisor][:superv:] by using following config:

```ini
; ------------------------------------------------------- ;
; /etc/supervisor/conf.d/send-notifications-consumer.conf ;
;                                                         ;
; This is an example.                                     ;
; Please update the config according to your environment  ;
; ------------------------------------------------------- ;
[group:forum]
programs = notifications_consumer
priority = 35

[program:notifications_consumer]
command = /usr/bin/php send-notifications-consumer.php
directory = /var/www/forum/scripts/
process_name = %(program_name)s
startsecs = 0
autostart = true
autorestart = true
user = www-data
stderr_logfile = /var/www/forum/app/logs/notification_consumer.err.log
stdout_logfile_maxbytes = 0
stdout_logfile = /var/www/forum/app/logs/notification_consumer.out.log
stderr_logfile_maxbytes = 0
```

[:superv:]: http://supervisord.org/