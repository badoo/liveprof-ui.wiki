The easiest way to run tests is to run them in the docker container:
```bash 
docker-compose run --rm  --entrypoint '/app/vendor/bin/phpunit' web
```

Also you can run tests locally. Install composer packages with dev requirements:
```bash 
php composer.phar install --dev
```

In project project directory, run:
```bash
vendor/bin/phpunit
```
