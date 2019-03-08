![codeisok-logo](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/liveprofui_logo.png)

Welcome to the Live Profile UI wiki!

[Live profiler](https://github.com/badoo/liveprof) is a system-wide performance monitoring system in use at Badoo that is built on top of [XHProf](http://pecl.php.net/package/xhprof) or its forks ([Uprofiler](https://github.com/FriendsOfPHP/uprofiler) or [Tideways](https://github.com/tideways/php-profiler-extension)).
Live Profiler continually gathers function-level profiler data from production tier by running a sample of page requests under XHProf.

Live profiler UI aggregates the profile data corresponding to individual requests by various dimensions such a time, memory usage, and can help answer a variety of questions such as:
What is the function-level profile for a specific page?
How expensive is function "foo" across all pages, or on a specific page?
What functions regressed most in the last day/week/month?
What is the historical trend for execution time of a page/function? and so on.

## [System Requirements](https://github.com/badoo/liveprof-ui/wiki/System-Requirements)
## [Key features](https://github.com/badoo/liveprof-ui/wiki/Key-features)
## [Installation guide](https://github.com/badoo/liveprof-ui/wiki/Installation)
* [Run in the Docker container](https://github.com/badoo/liveprof-ui/wiki/Installation#Run-in-the-Docker-container)
* [Clone git repository](https://github.com/badoo/liveprof-ui/wiki/Installation#Clone-git-repository)
## [Configuration](https://github.com/badoo/liveprof-ui/wiki/Configuration)
* [Config parameters definition](https://github.com/badoo/liveprof-ui/wiki/Configuration#Config-parameters-definition)
* [Environment variables](https://github.com/badoo/liveprof-ui/wiki/Configuration#Environment-variables)
## [Profiles collection](https://github.com/badoo/liveprof-ui/wiki/Profiles-collection)
## [Aggregation](https://github.com/badoo/liveprof-ui/wiki/Aggregation)
## [Web interface](https://github.com/badoo/liveprof-ui/wiki/Web-interface)
* [Profile list](https://github.com/badoo/liveprof-ui/wiki/Web-interface#Profile-list)
* [Methods tree page](https://github.com/badoo/liveprof-ui/wiki/Web-interface#Methods-tree)
* [Method list](https://github.com/badoo/liveprof-ui/wiki/Web-interface#Method-list)
* [Snapshots comparison interface](https://github.com/badoo/liveprof-ui/wiki/Web-interface#Snapshots-comparison-interface)
* [Flame graph](https://github.com/badoo/liveprof-ui/wiki/Web-interface#Flame-graph)
* [Find method usage](https://github.com/badoo/liveprof-ui/wiki/Web-interface#Find-method-usage)
* [Most changed snapshots](https://github.com/badoo/liveprof-ui/wiki/Web-interface#Most-changed-snapshots)
## [Performance investigation guide](https://github.com/badoo/liveprof-ui/wiki/Performance-investigation-guide)
## [Customisation](https://github.com/badoo/liveprof-ui/wiki/Customisation)
## [Tests](https://github.com/badoo/liveprof-ui/wiki/Tests)
## [Troubleshooting](https://github.com/badoo/liveprof-ui/wiki/Troubleshooting)
