# Summery
object class is basic structure of elements in keynote.js.

# Properties
## id
id is the name of an object contains non-space characters.
## states
states is an array to contain modes of an object. every item in this array presents a single state. items are expandable but there must be position informations in it. 
## meta
meta property of an object points to meta object.
## auto_reset
auto_reset is a boolean value to decide that will the object resets when the page which contains current objects exit. this properties has a default value of true. if an objects works on different pages, this usually should be set to true.
## delegate
delegate property points to the page object which is operating current object. the value of delegate is undefined when the object is not under operation.
## dom_obj
dom_obj property points to the jQuery object which current object presents.
## default_exit_location (optional)
default_exit location is an index of states which presents the default exiting position. this property is optional, it will be 0 if it is not set.

# Methods