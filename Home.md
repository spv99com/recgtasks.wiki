## Overview
Project RecGTasks was created as a workaround in order to achieve missing functionality of recurrent tasks in Google tasks. As I mentioned - it is just a workaround, but WORKING :-)

## How does it work

Solution consists of Google Apps script running in scheduled intervals which is creating occurrences of tasks in a single task list. Occurrences are created based on _task templates_, which are maintained in one or more _Recurrent Task Template Lists_. 
Recurrent task lists are standard Google Task lists which

1. have special naming convention (their name should start with prefix RTTL)
1. tasks in these lists have encoded recurrence pattern in their notes

## Disclaimer
I do not guarantee full and error-free functionality. Use it on your own risk.
