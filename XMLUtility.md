# XMLUtility
add function for searching in XMLRoot
## Search_by_atribut
This is a function search the same atribut name of keyword and return place of atribut in search_XML.
it's use for geting value in data

function:
`int Search_by_atribut(XMLRoot * search_XML,string keyword)`

parameter:
* search_XML one XMLRoot
* keyword the searched name of atribut

return:
the atribut position or -1 if don't find keyword
## Search_by_element
This is a function search the same tag name of keyword and return all XMLRoot finded in return_XML.
it's for geting all tag by name

function:
`bool Search_by_element(XMLRoot * search_XML,vector &return_XML,string keyword)`

parameter:
* search_XML one XMLRoot
* return_XML result of query
* keyword the searched name of tag

return:
false if don't find keyword