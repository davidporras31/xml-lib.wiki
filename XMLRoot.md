# XMLRoot
XMLRoot is a base class for modify and construct XML data
## set_tag_name
This is a method for modify tag name

function:
`void set_tag_name(string el)`

parameter:
* el, the new tag name

return: void
## get_tag_name
This is a method for geting tag name

function:
`string get_tag_name()`

parameter: no parameter

return:
the tag name
## set_text
This is a method for modify text in tag

function:
`void set_text(string tx)`

parameter:
* tx, the new text

return: void
## get_text
This is a method for geting text in tag

function:
`string get_text()`

parameter: no parameter

return:
the text
## length_text
This is a method for geting length of text in tag

function:
`int length_text()`

parameter: no parameter

return:
the length of text
## length_text_without_wihtespace
This is a method for geting length of text in tag without wihtespace

function:
`int length_text_without_wihtespace()`

parameter: no parameter

return:
the length of text without wihtespace
## add_attribut
This is a method for add attribut name in tag

function:
`void add_attribut(string att)`

parameter:
* att, the new attribut name
return: void
## set_attribut
This is a method for modify attribut name in tag

function:
`void set_attribut(string att,int id)`

parameter:
* att, the new attribut name
* id, the place of attribut

return: void
## get_attribut
This is a method for geting attribut name in tag

function:
`string get_attribut(int id)`

parameter:
* id, the place of attribut

return:
the attribut name
## length_attribut
This is a method for geting length of attribut name in tag

function:
`int length_attribut()`

parameter: no parameter

return:
length of attribut name
## add_value
This is a method for add attribut value in tag

function:
`void add_value(string val)`

parameter:
* val, the new value of attribut

return: void
## set_value
This is a method for modify attribut value in tag

function:
`void set_value(string val,int id)`

parameter:
* val, the new value of attribut
* id, the place of attribut

return: void
## get_value
This is a method for geting attribut value in tag

function:
`string get_value(int id)`

parameter:
* id, the place of attribut

return:
the attribut value
## length_value
This is a method for geting length of attribut value in tag

function:
`int length_value()`

parameter: no parameter

return:
length of attribut value
## get_parent
This is a method for geting parent of this tag

function:
`XMLRoot * get_parent()`

parameter: no parameter

return:
one pointer on the parent
## set_parent
This is a method for modify parent of this tag

function:
`void set_parent(XMLRoot * new_parent)`

parameter:
* new_parent one pointer on the parent

return: void
## add_child
This is a method for add one child at last

function:
`void add_child(XMLRoot new_child)`

parameter:
* new_child the new child

return: void
## set_child
This is a method for replace one child

function:
`void set_child(XMLRoot new_child,int id)`

parameter:
* new_child the new child
* id number of child

return: void
## get_child
This is a method return pointer of one child

function:
`XMLRoot * get_child(int id)`

parameter:
* id number of child

return:
one pointer on the child
## length_child
This is a method return number of child in parent object

function:
`int length_child()`

parameter: no parameter

return:
return number of child in this tag
## for_each
This is a function for invoke function on all child of the current instance and on the current instance

functions:
`void for_each(function<void(XMLRoot *,void *)> prefunc, void * args = NULL)` <br>
`void for_each(function<void(XMLRoot *,void *)> prefunc, function<void(XMLRoot *,void *)> postfunc, void * args = NULL)`

parameter
* prefunc, the function to invoke, the first parameter is the current instance executed, the final parameter is the data of args parameter
* postfunc, the function to invoke after invoke all child, the first parameter is the current instance executed, the final parameter is the data of args parameter
* args, one common parameter to use on the loop

return: void
## is_wihtespace
This is a function for finding if the char is wihtespace

function:
`static bool is_wihtespace(char text)`

parameter
* text, the char

return: 
true if text is wihtespace