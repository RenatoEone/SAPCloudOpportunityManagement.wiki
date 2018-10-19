# Data Loader #

The packages **dataload** and **loader** contain the loaders for demo data.


![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/class_diagram_data_loader.PNG)


## Demo Data Load Implementation ##

Package **com.eone.dataload** contains the servlets to create and to load data into the DB tables using JPA Entity classes. The URL of these servletes are defined in the web.xml file, you can access to the servlets by typing the URL in the browser or via index.html page. Only users with Admin roles assign can access to these servlets. The package **com.eone.loader** contains the class that read csv file and split the columns into different fields.

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/component_diagram_data_loader.PNG)