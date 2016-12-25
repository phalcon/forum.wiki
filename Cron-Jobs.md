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
# Sitemap generator
0 * * * * [PHP] [FULL_PATH]/[CLI_RUNNER] sitemap:generate >>[LOGS_PATH]/sitemap.log 2>&1
```
