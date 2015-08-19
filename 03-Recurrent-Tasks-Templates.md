## Overview
_Recurrent task templates_ are normal tasks saved to recurrent task lists. _Recurrent task lists_ are NORMAL Google Tasks lists, which have name prefixed with configured prefix (see [Script Configuration](https://github.com/sovcik/recgtasks/wiki/Installation)). The only difference between normal task and recurrent task template is recurrence pattern encoded in recurrent task template notes and they do not have any deadline.

## Recurrence Types
Following recurrence types are supported:

1. D - every N days
1. M - on specified Day of Month
1. Y - on specified Day of Year

## Examples
### Daily
Repeat every 2nd **day**

    *E 2 D

Repeat every 4th **day** starting January 2nd, 2018

    *E 4 D S 2018-01-02

### Monthly
Repeat every **month** on 18th day

    *E 1 M 18

Repeat every 3rd **month** on 11th day, end repeating task in December 2017

    *E 3 M 11 E 2017-12-01

### Yearly
Repeat every **year** on May 23rd

    *E 1 Y 05/23