## Overview
_Recurrent task templates_ are normal tasks saved to recurrent task lists. _Recurrent task lists_ are NORMAL Google Tasks lists, which have name prefixed with configured prefix (see [Configuration](https://github.com/sovcik/recgtasks/wiki/02 Configuration)). The only difference between normal task and recurrent task template is recurrence pattern encoded in recurrent task template notes and they do not have any deadline.

> Format of date fields mentioned in examples below depends on your [Settings](https://github.com/jsdev2015/recgtasks/wiki/02-Configuration). Examples use "US" date formatting and Sunday as the first day of week.

## Recurrence Types
Following recurrence types are supported:

1. D - every N days
1. W - every N weeks on specified days
1. M - on specified Day of Month
1. Y - on specified Day of Year

## Examples
### Daily
Repeat every 2nd **day**

    *E 2 D

Repeat every 4th **day** starting January 2nd, 2018

    *E 4 D S 1/2/2018     

### Weekly
Repeat every week on Wednesday

    *E 1 W 4

Repeat every 2nd week on Monday & Thursday starting September 1st 2015, ending December 31st, 2015.
    
    *E 2 W 25 S 1/9/2015 E 12/31/2015

The string of numbers coming after letter 'W' specifies days of week. Sunday = 1, Monday = 2, ... Saturday = 7. So 345 = Tuesday, Wednesday & Thursday. (_This depends on [Settings](https://github.com/jsdev2015/recgtasks/wiki/02-Configuration) too._)

### Monthly
Repeat every **month** on 18th day

    *E 1 M 18

Repeat every 3rd **month** on 11th day, end repeating task in December 2017

    *E 3 M 11 E 12/1/2017

### Yearly
Repeat every **year** on May 23rd

    *E 1 Y 05/23