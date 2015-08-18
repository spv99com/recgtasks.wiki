## Installation
1. navigate to [this page](https://script.google.com/macros/s/AKfycbx0V3opzYFQJHcCzZyohQZex-_oE9gIsV1vhzSxKomur0ruxtc/exec) - it will install this Google Apps web-app for you
1. Google Apps is going to ask you for permissions so this web-app can manage your tasks. See [Security](https://github.com/sovcik/recgtasks/wiki/Security) for more details.
1. app will open a page where you can perform basic configuration
  * configure Recurrent Tasks Template List (RTTLs) name prefixes (few characters to distinguish task lists, yes, you can have many of them, containing templates from other task lists)
  * configure Destination Task List - task list where tasks are going to be created/stored. Normally this should be your main task list.

### What can you configure
1. configuring recurrent task list name prefix

 Script scans all task lists having names prefixed with chosen prefix for recurrent tasks. You can keep the **default prefix, which is "RTTL"**, and name your recurrent task lists accordingly, e.g. "RTTL Home Tasks", "RTTL Company Tasks".

1. configuring task list into which occurrences of tasks will be saved - Destination Task List

 This should be your normal task list. Or if you like, you can keep it separated and create a new task list and flip between your standard and recurrent one. **Default name is "Default"**, so if you just create new task list and name it "Default", then it should work.