## Script Installation
1. open your Google Drive, navigate to any folder you like and create new Google Apps Script
1. copy source from Github to newly created code.gs on your Google Drive
1. save your Google Drive script
1. create time-based trigger(s) which will run function _processRecurrentLists_ - running it 1-2x per day should be enough
1. enable Tasks API in menu Resources/Advanced Google Services 
1. enable Tasks API in [Developers Console](https://console.developers.google.com)
1. try running function _processRecurrentLists_ manually (it will request authorization for the script, but if everything was set properly, no error should appear)

## Script Configuration
There is only several configurable parameters. Unfortunately, there is no UI yet, so everything has to be done manually.

### What can you configure
1. configuring recurrent task list name prefix

 Script scans all task list prefixed with chosen prefix for recurrent tasks. You can keep the **default prefix, which is "RTL"**, and name your recurrent task lists accordingly, e.g. "RTL Home Tasks", "RTL Company Tasks".

1. configuring task list into which occurrences of tasks will be saved

 This should be your normal task list. Or if you like, you can keep it separated and create a new task list and flip between your standard and recurrent one. **Default name is "Recurrent"**, so if you just create new task list and name it "Recurrent", then it should work.

1. length of date range, for which future occurrences of recurrent tasks are being created

 As it does not make sense to create tasks 2 years into the future, this script is generating tasks based on task templates for only limited future (**60 days by default**).

### How can you configure
1. set values inside function _changeProperties()_
1. run function _changeProperties()_