## Environment

All of the examples below use the following environment:

+ **`PHP`**: `/usr/bin/php`
+ **`FULL_PATH`**: `/var/www/forum`
+ **`LOGS_PATH`**: `/var/www/forum/app/logs`
+ **`CLI_RUNNER`**: `forum`

## Cron Jobs

Since the 3.2.0 version you can to use following Cron Jobs:

### Sitemap generator

```sh
# Sitemap generator to be scheduled for every hour 
1 * * * * [PHP] [FULL_PATH]/[CLI_RUNNER] sitemap:generate >>[LOGS_PATH]/sitemap.log 2>&1
```

### robots.txt generator

```sh
# robots.txt generator to be scheduled for every month
* * 1 * * [PHP] [FULL_PATH]/[CLI_RUNNER] robots:generate >>[LOGS_PATH]/robots.log 2>&1
```