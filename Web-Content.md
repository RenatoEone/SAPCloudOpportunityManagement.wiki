# Web Content #

This part of the documentation describes the the content of two files contained in the WebContent directory of the project: web.xml and index.html.

## 1 - web.xml ## 

This file is the Web Application Deployment Descriptor and defines some settings the server needs to run the application.

**Welcome files list**

```
<welcome-file-list>
        <welcome-file>index.html</welcome-file>
	<welcome-file>index.htm</welcome-file>
	<welcome-file>index.jsp</welcome-file>
	<welcome-file>default.html</welcome-file>
	<welcome-file>default.htm</welcome-file>
	<welcome-file>default.jsp</welcome-file>
</welcome-file-list>
```
When the user type the URL  without specifing any file the welcome files list indicates to the server which files run first. In our case the file will be index.html. This html files contains the link to the servlet applications that load demo data into the data base. See Demo data Loaders for more details.

**Resource reference**

```
<resource-ref>
	<res-ref-name>jdbc/DefaultDB</res-ref-name>
	<res-type>javax.sql.DataSource</res-type>
</resource-ref>
```

The reosurce-ref define the data base used by the application. In our case the data base is the Default Data Base that is set in the application customizing in the SAP Cloud Platform. See SCP settings for more details.

