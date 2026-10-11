## Task Structure :

Tasks are made up of 5 parts, an ID / Index, a Title, a Status, a Creation Date, and a last Updated Date.<br>
When using commands with tasks you can specify a specific task via it's ID or Title.<br>
Every time you update a task through a command, the respective tasks Updated At value will reflect your current machine's time.<br>

> [!NOTE]
> Because tasks are recognised based on IDs and Titles 
> two tasks cannot have the same IDs or Titles.

<picture>
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Task%20Tracker%20CLI%20Task%20Structure%20Dark%20Theme.jpg"
    media="(prefers-color-scheme: dark)"
  />
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Task%20Tracker%20CLI%20Task%20Structure%20Bright%20Theme.jpg"
    media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)"
  />
  <img src="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Task%20Tracker%20CLI%20Task%20Structure%20Bright%20Theme.jpg" />
</picture>

**Hello Task Tracker Example :**
```
----------
Task: hello task tracker cli!
ID : 0
Status : Todo
Created At: Wed 09/30/26 17:04:03
Updated At: Sun 10/11/26 00:49:04
----------
```

**Hello Task Tracker Example :** (--oneline)

``` 
0 : hello task tracker cli! : Todo : Wed 09/30/26 17:04:03 : Sun 10/11/26 00:49:04
 ```
> **Status :**
> The current available status' are : "Todo" | "In-Progress" | "Completed"




## Commands : 

* Adding Tasks
* Deleting Tasks
* Clearing Tasks
* Listing Tasks
* Printing Tasks
* Marking Tasks
* Renaming Tasks
* Sorting Tasks


