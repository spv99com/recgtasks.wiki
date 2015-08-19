## Installation
1. navigate to [this page](https://script.google.com/macros/s/AKfycbx0V3opzYFQJHcCzZyohQZex-_oE9gIsV1vhzSxKomur0ruxtc/exec) - it will install this Google Apps web-app for you
1. Google Apps is going to ask you for permissions so this web-app can manage your tasks. See [Security](https://github.com/sovcik/recgtasks/wiki/Security) for more details.
1. app will open a page where you can perform basic configuration, but you can leave it as it is (unless you are already using multiple tasks lists - in such case, please, check if offered Destination Task List is the one you will use)

## Creating the first recurrent task
1. open [Google Tasks](https://mail.google.com/tasks/canvas) and create new task list. Set its name to start with RTTL, e.g. "RTTL My repeating tasks".
1. create new task in newly created RTTL task list
1. to make this task repeating every 3rd day starting August 1, 2015 add following line to task notes

    *E 3 D S 2015-08-01

### What can you configure
1. configuring recurrent task list name prefix

 Script scans all task lists having names prefixed with chosen prefix for recurrent tasks. You can keep the **default prefix, which is "RTTL"**, and name your recurrent task lists accordingly, e.g. "RTTL Home Tasks", "RTTL Company Tasks".

1. configuring task list into which occurrences of tasks will be saved - Destination Task List

 This should be your normal task list. Or if you like, you can keep it separated and create a new task list and flip between your standard and recurrent one. App offers you your first task list it will find. Leave it as it is, unless you are already using multiple tasks list.