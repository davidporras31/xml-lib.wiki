## load XML
to open a xml file you must use XMLBase and use the method load_xml_file.

```C++
XMLBase worldmap;			//make class instance to content	
worldmap.load_xml_file("test.xml");	//load the file
```

## save XML
in this library you can convert maked XML data in XML file.

```C++
XMLBase new_file;			//make parent
new_file.set_tag_name("parent");	//give it the name "parent"

XMLRoot tmp_root;
tmp_root->set_tag_name("cube");		//change the name of root
tmp_root->add_attribut("color");	//add a new attribut name "color"
tmp_root->add_value("red");		//add a new attribut value "red"

new_file.add_child(tmp_root);

new_file.save_xml_file("save.xml");
```
result in save.xml:
```XML
<parent>
	<cube color="red"/>
</parent>
```
## search
in this library we have two function to search in XML data:
* `int Search_by_atribut(XMLRoot * search_XML,string keyword);`
* `bool Search_by_element(XMLRoot * search_XML,vector &return_XML,string keyword);`

XML file used in example.xml
```XML
<example>
	<cube x="10" y="20" color="red"/>
	<circle x="20" y="15" color="blue"/>
	<cube x="10" y="20" color="black"/>
</example>
```

Search_by_element it use for search tag by name in parent XMLRoot and Search_by_atribut it use for get value of atribut by the name of atribut.

example for Search_by_atribut:
```C++
XMLBase file;
file.load_xml_file("example.xml");

XMLRoot * test = file.get_child();		//get last tag in example

int position = Search_by_atribut(test,"color");	//return the position of atribut "color" here it's 2	
cout << test->get_value(position);		//return the value of atribut "color" here it's "black"
```				

example for Search_by_element:

```C++
XMLBase XML_file;
XMl_file.load_xml_file(example.xml);								//open xml file
vector<XMLRoot *> return_query;									//variable for stock result of query
	
if (Search_by_element(&XML_file,return_query,"cube") )
{
	cout << "example.xml has " << return_query.size() << " tag named cube" << endl;		//retrun 2, the number of tag named "cube"	
}
```
## making XML data
in this library we have the class XMLRoot for make or modify XML data.
XMLRoot use example:
```C++
XMLBase parent;			//make parent
parent.set_tag_name("parent");	//give it the name "parent"

XMLRoot cube; 			//create tmp_root for contain pointer on new root and create new root	
cube.set_tag_name("cube");	//change the name of root
cube.add_attribut("color");	//add a new attribut name "color"
cube.add_value("red");		//add a new attribut value "red"

parent.add_child(cube);		//link the naked root to parent

XMLRoot cube2;			//create new root
cube2.set_tag_name("cube");
	
parent.add_child(cube2);

XMLRoot circle;			//create new root
tmp_root->set_tag_name("circle");

parent.add_child(circle);

parent.save_xml_file("save.xml");
```
result in save.xml:
```XML
<parent>
	<cube color="red"/>
	<cube/>
	<circle/>
</parent>
```