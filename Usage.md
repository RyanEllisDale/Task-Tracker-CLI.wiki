## Task Structure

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

## Default Behaviour

When executing the Task Tracker CLI program without any commands or arguments in your terminal it will default to the standard [Listing Command](#Listing-Tasks) without any status specifications. This is to make it convenient to see your total list of tasks at any given time. Running the program without any commands is just a shortcut for the full command "tasks list".

<pre>
PS C:\Users\Local_User> tasks <mark><b> <-- DEFAULT INPUT </b></mark>
0 : hello world! : Todo : Sun 10/11/26 02:04:06 : Sun 10/11/26 02:04:06
1 : hello task tracker cli! : Todo : Sun 10/11/26 02:04:15 : Sun 10/11/26 02:04:15
2 : hello wiki reader! : Todo : Sun 10/11/26 02:04:24 : Sun 10/11/26 02:04:24
PS C:\Users\Local_User>
</pre>

## Command Lookup

* [Adding Tasks](#Adding-Tasks)
* [Deleting Tasks](#Deleting-Tasks)
* [Clearing Tasks](#Clearing-Tasks)
* [Listing Tasks](#Listing-Tasks)
* [Printing Tasks](#Printing-Tasks)
* [Marking Tasks](#Marking-Tasks)
* [Renaming Tasks](#Renaming-Tasks)
* [Sorting Tasks](#Sorting-Tasks)

### Adding Tasks

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}add, create, +}$

**Syntax :**
<pre>
Tasks <mark> add </mark> &lt;Task Title&gt;(REQUIRED) &lt;Task Status&gt;(OPTIONAL)
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> add </mark> HelloTasks!</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> create </mark> HelloTasks! Todo</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> add </mark> <mark> "Hello Task Tracker CLI!" </mark> In-Progress</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> + </mark> "Hello Task Tracker CLI!" Completed</pre>
</details>

**__Task Title (REQUIRED):__**<br>
When adding a new task the only required input is a title for the task, the program will generate the rest of the task's structure (ID, Creation, Updating, and Status) automatically. The title is a simple string and can be inputted without "" if there are no spaces within the title, if spaces are required then wrap the title in "". 

**__Task Status (OPTIONAL):__**<br>
When adding a new task you can optionally specify what status / progress you want the task to start with, if no status is provided the task will default to the "To-Do" status. To mark a task's status during creation specify what status you want it to have after the given task title. The available status' are : "todo", "in-progress", and "completed".

### Deleting Tasks
### Clearing Tasks
### Listing Tasks
### Printing Tasks
### Marking Tasks
### Renaming Tasks
### Sorting Tasks





