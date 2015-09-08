## Installation for Chrome users
1. open Chrome Web Store
1. search for "Recurrent Tasks for GTasks"
(should be available under this [link](https://chrome.google.com/webstore/detail/recurrent-tasks-for-gtask/fgmgamfcgnjeficlndkjgelpjplpgdnd) too)
1. click Install

## Installation for non-Chrome browser users
1. navigate to [this page](https://script.google.com/macros/s/AKfycbx0V3opzYFQJHcCzZyohQZex-_oE9gIsV1vhzSxKomur0ruxtc/exec) - it will install this Google Apps web-app for you
1. Google Apps is going to ask you for permissions so this web-app can manage your tasks. See [Security](https://github.com/sovcik/recgtasks/wiki/Security) for more details.
1. app will open a page where you can perform basic configuration, but you can leave it as it is (unless you are already using multiple tasks lists - in such case, please, check if offered Destination Task List is the one you will use). See [Configuration page](https://github.com/sovcik/recgtasks/wiki/Configuration) for more details.

## Creating the first recurrent task
1. open [Google Tasks](https://mail.google.com/tasks/canvas) and create new task list. Set its name to start with RTTL, e.g. "RTTL My repeating tasks". 

![New list](https://sites.google.com/site/recgtasks/help/task-list-new.png)
![New list name](https://sites.google.com/site/recgtasks/help/task-list-new-name.png?attredirects=0)

1. create new task in newly created RTTL task list

![New task](https://sites.google.com/site/recgtasks/help/task-new.png?attredirects=0)

1. to make this task repeating every week on Monday and Friday starting September 1st, 2015 add following line to task notes

    *E 1 W 25 S 2015-09-01

![Task Details](https://sites.google.com/site/recgtasks/help/task-new-detail.png?attredirects=0)

See [Recurrent Tasks](https://github.com/sovcik/recgtasks/wiki/Recurrent-Tasks-Templates) for more details on possible recurrence patterns.
Explanation of this one is:

* *E - every
* 1 - first 
* W - week
* 25 - Sunday = 1, Monday = 2, ..., Friday = 5, Saturday = 6, so 25 = Monday & Friday
* S - starting
* 2015-09-01 - September 1, 2015