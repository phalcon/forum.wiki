## Environment

All of the examples below use the following environment:

* Full path to the PHP: `/usr/bin/php`
* Full path to the Forum: `/var/www/forum`
* Full path to the application logs: `/var/www/forum/app/logs`
* CLI runner: `forum`

## Cron Jobs

Since the 3.2.0 version you can to use following Cron Jobs:

### Sitemap generator

```sh
# Sitemap generator
0 * * * * /usr/bin/php /var/www/forum/forum sitemap:generate >>/var/www/forum/app/logs/sitemap.log 2>&1
```
