## Overview
Project RecGTasks was created as a workaround in order to achieve missing functionality of repeating/recurrent tasks in [Google Tasks](https://mail.google.com/tasks/canvas). As I mentioned - it is just a workaround, but WORKING :-)

## How does it work

Solution consists of Google Apps script running every day at 1am (according to user's time-zone). Script creates occurrences of tasks in a specified destination task list. Occurrences will be created based on [Task Templates](https://github.com/jsdev2015/recgtasks/wiki/10-Recurrent-Tasks-Templates), which can be maintained in one or more _Recurrent Task Template Lists_ (RTTLs). 
Recurrent task lists are standard Google Task lists which

1. have special naming convention (their name should start with a prefix defined in Settings );
1. tasks in these lists have encoded recurrence pattern in their notes (don't worry, there is a screen where you can manage tasks in user friendly way)

## Support
Any issues or ideas can be reported through [Google Group](http://groups.google.com/group/recgtasks) or via sending email to recgtasks@googlegroups.com.

## Disclaimer
I do not guarantee completely error-free functionality - it might have some minor issues, which I haven't noticed since its first release. Use it on your own risk. 

FYI: It works for me since January 2015 without any major issues (and I've got maybe 50 repeating tasks in 5 task lists), so I hope it will do goo job for you too. :-)
