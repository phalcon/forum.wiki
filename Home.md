## Phosphorum 3

Phosphorum is an engine for building flexible, clear and fast forums.
You can adapt it to your own needs or improve it if you want.

Please write us if you have any feedback.

It is used by:
* [Phalcon Framework Forum][:pforum:]
* [Zephir Language Forum][:zforum:]

***

**NOTE:** The `master` branch will always contain the latest stable version. If you wish
to check older versions or newer ones currently under development, please
switch to the relevant [branch][:branch:]/[tag][:tags:].

## Contents

* [Get Started][:home:]
  * [Requirements][:reqs:]
  * [Installation][:install:]
    * [Creating a project][:create:]
    * [Creating a database][:db:]
    * [Setting up environment variables][:vars:]
    * [Initial test data][:fake:]
    * [Directory permissions][:perms:]
  * [Updating][:update:]
    * [Schema Changes][:schema:]
    * [Using Composer][:upd-csr:]
  * [Setting up the project][:setting:]
    * [OAuth][:oauth:]
    * [Starting the Discord WebHook task][:discord:]
    * [Starting the Beanstalkd client][:queue:]
    * [Cron Jobs][:cron:]
        - [The `sitemap.xml` generator][:cron-sitemap:]
        - [The `robots.txt` generator][:cron-robots:]
        - [Sending notifications to subscribers][:cron-mail:]
        - [Index all existing posts in the Forum to elastic search][:cron-indexer:]
* [Concepts][:concepts:]
    * [Mail Templates][:tpls:]
* [Tests][:tests:]
* [Contributing Phosphorum][:contrib:]
    * [Contributions][:how-con:]
    * [Questions & Support][:forum:]
    * [Bug Report Checklist][:bugs:]
    * [Pull Request Checklist][:prs:]
    * [Getting Support][:support:]
    * [Requesting Features][:nfr:]
* [License][:license:]

[:pforum:]:  https://forum.phalconphp.com/
[:zforum:]:  https://forum.zephir-lang.com/
[:branch:]:  https://github.com/phalcon/forum/branches
[:tags:]:    https://github.com/phalcon/forum/tags

[:home:]:    https://github.com/phalcon/forum/wiki
[:cron:]:    https://github.com/phalcon/forum/wiki/Cron-Jobs
[:reqs:]:    https://github.com/phalcon/forum/wiki/Requirements
[:install:]: https://github.com/phalcon/forum/wiki/Installation
[:create:]:  https://github.com/phalcon/forum/wiki/Installation#creating-a-project
[:db:]:      https://github.com/phalcon/forum/wiki/Installation#creating-a-database
[:vars:]:    https://github.com/phalcon/forum/wiki/Installation#setting-up-environment-variables
[:fake:]:    https://github.com/phalcon/forum/wiki/Installation#initial-test-data
[:perms:]:   https://github.com/phalcon/forum/wiki/Installation#directory-permissions
[:update:]:  https://github.com/phalcon/forum/wiki/Updating
[:schema:]:  https://github.com/phalcon/forum/wiki/Updating#schema-changes
[:setting:]: https://github.com/phalcon/forum/wiki/Setting-up
[:oauth:]:   https://github.com/phalcon/forum/wiki/Setting-up#oauth
[:discord:]: https://github.com/phalcon/forum/wiki/Setting-up#starting-the-discord-webhook-task
[:queue:]:   https://github.com/phalcon/forum/wiki/Setting-up#starting-the-beanstalkd-client
[:concepts:]:https://github.com/phalcon/forum/wiki/Concepts
[:tpls:]:    https://github.com/phalcon/forum/wiki/Concepts#mail-templates
[:tests:]:   https://github.com/phalcon/forum/wiki/Tests
[:contrib:]: https://github.com/phalcon/forum/wiki/Contributing
[:how-con:]: https://github.com/phalcon/forum/wiki/Contributing#contributions
[:forum:]:   https://github.com/phalcon/forum/wiki/Contributing#questions--support
[:bugs:]:    https://github.com/phalcon/forum/wiki/Contributing#bug-report-checklist
[:prs:]:     https://github.com/phalcon/forum/wiki/Contributing#pull-request-checklist
[:support:]: https://github.com/phalcon/forum/wiki/Contributing#getting-support
[:nfr:]:     https://github.com/phalcon/forum/wiki/Contributing#requesting-features
[:license:]: https://github.com/phalcon/forum/wiki/License
[:upd-csr:]: https://github.com/phalcon/forum/wiki/Updating#using-composer

[:cron-sitemap:]: https://github.com/phalcon/forum/wiki/Cron-Jobs#sitemap-generator
[:cron-robots:]:  https://github.com/phalcon/forum/wiki/Cron-Jobs#robotstxt-generator
[:cron-mail:]:    https://github.com/phalcon/forum/wiki/Cron-Jobs#sending-notifications-to-subscribers
[:cron-indexer:]: https://github.com/phalcon/forum/wiki/Cron-Jobs#index-all-existing-posts-in-the-forum-to-elastic-search