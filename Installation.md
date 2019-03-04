Run in the Docker container
===========================

* Clone git repository:

```bash
git clone https://github.com/badoo/liveprof-ui.git
```

* Change parameters in the file src/config/services.yaml, set database connection settings. By default profiles and aggregation data saves in the sqlite database.
  Notice: source_storage.url should be the same as the connection url in [Live Profiler](https://github.com/badoo/liveprof) tool  
     
* Run docker containers:

```bash
docker-compose up web
```

You can also add `db_mysql` or `db_pgsql` containers if you want to use included mysql or postgresql container as a storage.

* Run a script to install composer dependencies and prepare database:

```bash
docker-compose exec web bash install.sh
```

* Add cron jobs:

```bash
# script processes aggregation jobs, add it if you use a queue for aggregation jobs (parameter aggregator.use_jobs_in_aggregation=true)
* * * * * docker-compose -f %PATH_TO_PROJECT%/docker-compose.yml run --rm  --entrypoint '/usr/local/bin/php /app/bin/cli.php cron:process-aggregating-jobs' web
# script creates jobs to aggregate all profiles for previous day, add it if you use a queue for aggregation jobs (parameter aggregator.use_jobs_in_aggregation=true)
0 2 * * * docker-compose -f %PATH_TO_PROJECT%/docker-compose.yml run --rm  --entrypoint '/usr/local/bin/php /app/bin/cli.php cron:create-aggregating-jobs' web
# script aggregates all profiles for previous day, add it if you don't use a queue for aggregation jobs (parameter aggregator.use_jobs_in_aggregation=false)
0 2 * * * docker-compose -f %PATH_TO_PROJECT%/docker-compose.yml run --rm  --entrypoint '/usr/local/bin/php /app/bin/cli.php cron:aggregate-all-profiles' web
# script removes old aggregated data, by default > 200 days
0 1 * * * docker-compose -f %PATH_TO_PROJECT%/docker-compose.yml run --rm  --entrypoint '/usr/local/bin/php /app/bin/cli.php cron:remove-old-profiles' web
```

* Run a testing script to get aggregated data for demo:

```bash
docker-compose exec web php /app/bin/cli.php example:a-week-degradation 
```

* Web interface is available here [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

Clone git repository
====================

* Clone git repository:

```bash
git clone https://github.com/badoo/liveprof-ui.git
```

* Copy config to avoid problems on future update:

```bash
 cp src/config/services.yaml src/config/aggregator_services.yaml
```

* Change parameters in the config file (see "[Configuration](#Configuration)"), set database connection settings.
* Run a script to install composer dependencies and prepare database:

```bash
AGGREGATOR_CONFIG_PATH=src/config/aggregator_services.yaml bash install.sh 
```

* Run php built-in server to see the profiling result:

```bash
AGGREGATOR_CONFIG_PATH=src/config/aggregator_services.yaml php -S 0.0.0.0:8000 -t src/www/ src/www/router.php 
```

* Add scripts in the cron:

```bash
# script processes aggregation jobs, add it if you use a queue for aggregation jobs (parameter aggregator.use_jobs_in_aggregation=true)
* * * * * AGGREGATOR_CONFIG_PATH=%PATH_TO_CONFIG% /usr/local/bin/php %PATH_TO_PROJECT%/bin/cli.php cron:process-aggregating-jobs >> /var/log/cron.log 2>&1
# script creates jobs to aggregate all profiles for previous day, add it if you use a queue for aggregation jobs (parameter aggregator.use_jobs_in_aggregation=true)
0 2 * * * AGGREGATOR_CONFIG_PATH=%PATH_TO_CONFIG% /usr/local/bin/php %PATH_TO_PROJECT%/bin/cli.php cron:create-aggregating-jobs >> /var/log/cron.log 2>&1
# script aggregates all profiles for previous day, add it if you don't use a queue for aggregation jobs (parameter aggregator.use_jobs_in_aggregation=false)
0 2 * * * AGGREGATOR_CONFIG_PATH=%PATH_TO_CONFIG% /usr/local/bin/php %PATH_TO_PROJECT%/bin/cli.php cron:aggregate-all-profiles >> /var/log/cron.log 2>&1
# script removes old aggregated data, by default > 200 days
0 1 * * * AGGREGATOR_CONFIG_PATH=%PATH_TO_CONFIG% /usr/local/bin/php %PATH_TO_PROJECT%/bin/cli.php cron:remove-old-profiles >> /var/log/cron.log 2>&1
```
