<picture>
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Dark%20Theme.jpg"
    media="(prefers-color-scheme: dark)"
  />
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Bright%20Theme.jpg"
    media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)"
  />
  <img src="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Bright%20Theme.jpg" />
</picture>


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

## Commands 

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

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}delete, del, remove, -}$

**Syntax :**
<pre>
Tasks <mark> delete </mark> { &lt;Task Title&gt;(REQUIRED) OR &lt;Task ID&gt;(REQUIRED) }
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> delete </mark> 0</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> - </mark> TestTask</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> remove </mark> "Hello Task Tracker CLI!"</pre>
</details>

**__Task Title (REQUIRED):__**<br>
When deleting tasks you can either input the Task's Title or the Task's ID. Similarly to adding tasks the Task's Title is a simple string, if the Title is without any spaces then you can omit the surrounding "" else they are necessary.

**__Task ID (REQUIRED):__**<br>
When deleting tasks you can either input the Task's Title or the Task's ID. A Task's ID is equal to its index in the Task List which can be seen by using the [List Command](#Listing-Tasks).

### Clearing Tasks

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}clear}$

**Syntax :**
<pre>
Tasks <mark> clear </mark> &lt;Task Status&gt;(OPTIONAL)
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> clear </mark></pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> clear </mark> Completed</pre>
</details>

**__Task Status (OPTIONAL):__**<br>
When clearing tasks you can specify a status, if a status is specified only Tasks set to that status will be cleared from your total tasks. The available status' are : "todo", "in-progress", and "completed".

> [!CAUTION]
> If an optional Task Status argument is not provided then every task will be cleared, this behaviour is intentional but can result in you losing data accidentally should you forget to specify a status. Currently, there is no way to undo this.
 
### Listing Tasks

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}list}$

**Syntax :**
<pre>
Tasks <mark> list </mark> &lt;Task Status&gt;(OPTIONAL)
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> list </mark></pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> list </mark> In-Progress</pre>
</details>

**__Task Status (OPTIONAL):__**<br>
When Listing Tasks you can specify a Task Status, if a Task Status is specified then only Tasks of that Status will be shown, this lets you selectively view what you currently have marked in each Status. If no Status is provided then every Task will be listed. The available status' are : "todo", "in-progress", and "completed".

### Printing Tasks

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}print, view}$

**Syntax :**
<pre>
Tasks <mark> print </mark> { &lt;Task Title&gt;(REQUIRED) OR &lt;Task ID&gt;(REQUIRED) } &lt;Oneline&gt;(OPTIONAL)
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> print </mark> 0</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> view </mark> "Hello Task Tracker CLI!"</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> print </mark> "Hello Task Tracker CLI!" --oneline</pre>
</details>

**__Task Title (REQUIRED):__**<br>
When printing Tasks you can either input the Task's Title or the Task's ID. Similarly to other commands the Task's Title is a simple string, if the Title is without any spaces then you can omit the surrounding "" else they are necessary.

**__Task ID (REQUIRED):__**<br>
When printing Tasks you can either input the Task's Title or the Task's ID. A Task's ID is equal to its index in the Task List which can be seen by using the [List Command](#Listing-Tasks), and can also be found by printing it with this command.

**__Oneline (OPTIONAL):__**<br>
<space><space>${\color{blue}Viable}$ ${\color{blue}Argument}$ ${\color{blue}Names: }$ ${\color{blue}true, false, oneline, --oneline, one line}$
<br>
You can optionally specify if you want a shortened single-line version of the details pannel of a Task. If Oneline is not specified the program will default to showing the full separated details of a Task.

**Oneline View :**
<pre>
PS C:\Users\Local_User> Tasks print 0 --oneline
0 : hello task tracker cli! : In Progress : Sun 10/11/26 16:56:53 : Sun 10/11/26 16:56:53
</pre>

### Marking Tasks

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}mark, status}$

**Syntax :**
<pre>
Tasks <mark> mark </mark> { &lt;Task Title&gt;(REQUIRED) OR &lt;Task ID&gt;(REQUIRED) } &lt;Task Status&gt;(OPTIONAL)
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> mark </mark> 0</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> status </mark> "Hello Task Tracker CLI!"</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> mark </mark> "Hello Task Tracker CLI!" In-Progress</pre>
</details>

**__Task Title (REQUIRED):__**<br>
When marking a Task with a new Status you can either input the Task's Title or the Task's ID. Similarly to other commands the Task's Title is a simple string, if the Title is without any spaces then you can omit the surrounding "" else they are necessary.

**__Task ID (REQUIRED):__**<br>
When marking a Task with a new Status you can either input the Task's Title or the Task's ID. A Task's ID is equal to its index in the Task List which can be seen by using the [List Command](#Listing-Tasks), and can also be found by printing it with this command.

**__Task Status(OPTIONAL):__**<br>
When marking a task you can optionally specify the specific Status it should end up as, if you do not specify a Status then it will default to "Complete", allowing you to mark tasks off the list by putting in only an identify as an argument (Title or ID). 

> [!TIP]
> Marking Tasks without specifying a Status results in the Task being marked as Completed. You can combine this with specifying the Completed Status when using the [Clear Command](#Clearing-Tasks) to quickly delete all tasks you've finished.

### Renaming Tasks

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}rename, re-name, re-title, retitle, change}$

**Syntax :**
<pre>
Tasks <mark> rename </mark> { &lt;Task Title&gt;(REQUIRED) OR &lt;Task ID&gt;(REQUIRED) } &lt;New Task Title&gt;(REQUIRED)
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> rename </mark> 0 "Renamed Task"</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> re-name </mark> "Hello World!" "Hello Task Tracker CLI!"</pre>
* <pre>PS C:\Users\Local_User> Tasks <mark> rename </mark> "Hello Task Tracker CLI!" "Renamed Task"</pre>
</details>

**__Task Title (REQUIRED):__**<br>
When renaming a Task with a new Title you must find the task you wish to rename by either inputting the Task's Title or the Task's ID. Similarly to other commands the Task's Title is a simple string, if the Title is without any spaces then you can omit the surrounding "" else they are necessary.

**__Task ID (REQUIRED):__**<br>
When renaming a Task with a new Title you must find the task you wish to rename by either inputting the Task's Title or the Task's ID. A Task's ID is equal to its index in the Task List which can be seen by using the [List Command](#Listing-Tasks), and can also be found by printing it with this command.

**__New Task Title (REQUIRED):__**<br>
The new Task Title works exactly the same as the regular Task Title- simply replacing the old one with the new one you input. You cannot rename a task to one that already exists and you must provide a different name than the name of the task you're re-titling. The New Task Title is also a string and thus will require surrounding "" should the title have spaces. 

### Sorting Tasks

${\color{blue}Viable}$ ${\color{blue}Command}$ ${\color{blue}Names: }$ ${\color{blue}sort}$

**Syntax :**
<pre>
Tasks <mark> sort </mark>
</pre>

<details>
<summary>Examples</summary>

* <pre>PS C:\Users\Local_User> Tasks <mark> sort </mark></pre>
</details>

The sort function will sort tasks by their status, pushing the todo tasks to the top and the completed tasks to the bottom. There are currently no configurations / arguments for this command. 

# The End


<picture>
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Dark%20Theme.jpg"
    media="(prefers-color-scheme: dark)"
  />
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Bright%20Theme.jpg"
    media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)"
  />
  <img src="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Bright%20Theme.jpg" />
</picture>


