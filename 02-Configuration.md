Configuration allows you tweaking some app properties

1. configuring recurrent task list name prefix

 Script scans all task lists having names prefixed with chosen prefix for recurrent tasks. You can keep the **default prefix, which is "~R"**, and name your recurrent task lists accordingly, e.g. "~R Home Tasks", "~R Company Tasks".

1. configuring task list into which occurrences of tasks will be saved - Destination Task List

 This should be your normal task list. Or if you like, you can keep it separated and create a new task list and flip between your standard and recurrent one. App offers you your first task list it will find. Leave it as it is, unless you are already using multiple tasks list.

1. log level verbosity

In case something seems to be not working as you suppose it to work, you can look into the execution log file (or send it over to developers).
Following log levels are recognized:

+  1 - important messages
+  2 - warnings
+  3 - information
+  4 - extended information
+ 10 - development/debugging information

1. Processing Date Range

How many days into the future will be tasks generated. Default is 3 weeks, but can be changed to up to 8 weeks.

1. Date Format

App does support 3 different date formats:

* Old (kept for backward compatibility purpose) 

  Day of year specification for Yearly recurrence: MM/DD
  Start and end dates: YYYY-DD-MM

* US 

  Day of year specification for Yearly recurrence: MM/DD, e.g 9/15 for Sep 15, 2015<br/>
  Start and end dates: MM/DD/YYYY, e.g. 9/25/2015 for Sep 25, 2015

* UK

  Day of year specification for Yearly recurrence: DD/MM, e.g 15/9 for Sep 15, 2015<br/>
  Start and end dates: DD/MM/YYYY, e.g. 25/9/2015 for Sep 25, 2015

1. Week Starts On
This setting influences how days-of-week specified in weekly recurrence type will be understood.<br/>
"Sunday": 1 = Sunday, ..., 7 = Saturday<br/>
"Monday": 1 = Monday, ..., 7 = Sunday