Profile list
============

By default you see the profile list page with last aggregated snapshots grouped by app and label.
All column in the table are sortable.
You can find a snapshot by part of the label.
Each snapshot has links to pages:
- /profiler/tree-view.phtml - methods tree view with stats and graphs of each method
- /profiler/result-diff.phtml - snapshots diff interface, allows to compare two snapshots with different dates
- /profiler/list-view.phtml - methods list view with full list of called methods
- /profiler/result-flamegraph.phtml - flame graph of last snapshot data
Also on this page you can rebuild a custom snapshot with today's fresh data

![Profile list page](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/profile_list_page_with_info.png)

Methods tree
============

On this page you can see graphs for every collected parameters and every methods up to 6 months. Each graphs also included children stats. It helps to see the history of changes, stats for this method, the method's parents amd the method's children.

![Methods_tree page](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/methods_tree_with_info.png)

Method list
============

On this page you can see full method list for current request. It allows to sort them and find the most slow method. 

![Methods_list page](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/methods_list.png)

Snapshots comparison interface
==============================

It's a differences interface to compare particular request for two dates and see what became worse.

![Snapshots diff page](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/snapshots_diff_with_info.png)

Flame graph
============

On this page you can see [flame graph](http://www.brendangregg.com/flamegraphs.html) of the last aggregated request

![Flame graph page](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/flame_graph.png)

Find method usage
=================

On this page you can see when the method was called last time. It may be helpful for refactoring purposes and find unused methods. 

![Method usage page](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/method_usage.png)

Most changed snapshots
======================

On this page you can see the most changed methods in any requests for two dates, for example, today and a week ago. It can help to find a place of a potential performance problem. 

![Top difference snapshots page](https://raw.githubusercontent.com/badoo/liveprof-ui/master/images/top_diff_with_info.png)
