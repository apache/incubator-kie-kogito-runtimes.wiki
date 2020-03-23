Variable tagging allows developers to hint Kogito for extra behaviour to a specific process variable. Tags can be used by Kogito during the code generation phase or at runtime. Tags are simple String values that are added as metadata to a specific variable. A process instance variable can have multiple tags associated with it, although you might need to consider the implications of using certain tags. For instance, tagging a variable as _internal_ and _required_ is not recommended.
By default, Kogito runtime supports a few out-of-the-box tags, but you're not limited to those. You can also create your own.

NOTE: If a process variable has no tag assigned to it, it will be considered as _input_ and _output_.


NOTE: Before this can be used, make sure that Kogito Job Service is started and the configuration given above is valid for its location.


# Out of the box tags

## Possible values:
* **internal** - Make variable to not be exposed in the model and consider as process instance internal variable
* **required** - requires to be given to start a process instance
* **readonly** - can be set only once
* **input** - marks a given variable as an input of the process and by that not exposed in the returned data model
* **output** - marks a given variable as output and thus not expecting it on starting and will be included in the returned data model
* **business-relevant** - marks a tag as a value that is somehow relevant for business
* **tracked** - marks a tag to be tracked for changes