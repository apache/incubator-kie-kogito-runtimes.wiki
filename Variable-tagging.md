# Out of the box tags

Possib## le values:
* **internal** - make variable to not be exposed in the model and consider as process instance internal variable
* **required** - requires to be given to start a process instance
* **readonly** - can be set only once
* **input** - marks given variable as an input of the process and by that not exposed in the returned data model
* **output** - marks given variable as output and thus not expecting it on starting and will be included in the returned data model
* **business relevant**