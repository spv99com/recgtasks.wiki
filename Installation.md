## Script Installation
1. navigate to [this page](https://script.google.com/macros/s/AKfycbx8Vc_P-Nqx6DrNwGUOGdlZk91vDzu0T1PvF2Nd4R3w1xA5-hs/exec) 
1. Google Apps is going to ask you for permissions so this web-app can manage your tasks. See 
  * manage your tasks (this app is about tasks, right?)
  * store properties (so you can configure settings)
  * run automatically (it is going to install time based trigger starting the app every 60 minutes - no worry, it will run on Google servers)
1. app will open page where you can perform basic configuration
  * configure Recurrent Tasks Template List (RTTLs) name prefixes (few characters to distinguish task lists, yes, you can have many of them, containing templates from other task lists)
  * configure Destination Task List - task list where tasks are going to be created/stored. Normally this should be your main task list.

### What can you configure
1. configuring recurrent task list name prefix

 Script scans all task lists having names prefixed with chosen prefix for recurrent tasks. You can keep the **default prefix, which is "RTTL"**, and name your recurrent task lists accordingly, e.g. "RTTL Home Tasks", "RTTL Company Tasks".

1. configuring task list into which occurrences of tasks will be saved - Destination Task List

 This should be your normal task list. Or if you like, you can keep it separated and create a new task list and flip between your standard and recurrent one. **Default name is "Default"**, so if you just create new task list and name it "Default", then it should work.