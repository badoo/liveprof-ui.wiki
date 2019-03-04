Firstly, you need to collect enough profiling results for each request using one of:
* [XHProf](http://pecl.php.net/package/xhprof) 
* [Uprofiler](https://github.com/FriendsOfPHP/uprofiler)
* [Tideways](https://github.com/tideways/php-profiler-extension)

The best way to do it is using [Live Profiler](https://github.com/badoo/liveprof-ui) tool. It run profiler with custom frequency and save profiling data into database (mysql, sqlite or postgresql) or file system.