XMLBase is a base class for save and load XML file and XMLBase inherit XMLRoot.<br>
if `Use_Watchdogs` is define the behavior of `load_xml_file` and `save_xml_file` change by adding watchdogs in it
## load_xml_file
This is a method for load XML file from path.<br>
if `Use_Watchdogs` is define and the timeout is over, throw `XMLBase_load_Exception`

function:
`void load_xml_file(string file)`

parameter:
* file: The path of the file to load

return: void
## save_xml_file
This is a method for save XML file to the path.<br>
if `Use_Watchdogs` is define and the timeout is over, throw `XMLBase_save_Exception`

function:
`void save_xml_file(string file)`

parameter:
* file: The path of the file to save

return: void
## set_timeout
This is a method for change the timeout on load and save watchdogs.

function:
`void set_timeout(unsigned int timeout)`

parameter:
* timeout: The the value in millisecond

return: void