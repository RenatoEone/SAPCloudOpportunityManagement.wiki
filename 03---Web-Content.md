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

The **reosurce-ref** defines the data base used by the application. In our case the data base is the Default Data Base that is set in the application customizing in the SAP Cloud Platform. [See SCP settings for more details](https://github.com/RenatoEone/SAPCloudOpportunityManagement/wiki/04---SAP-Cloud-Configuration).

**Servelts**

```
        <servlet>
		<description></description>
		<display-name>CustomersLoader</display-name>
		<servlet-name>CustomersLoader</servlet-name>
		<servlet-class>com.eone.dataload.CustomersLoader</servlet-class>
	</servlet>
	<servlet-mapping>
		<servlet-name>CustomersLoader</servlet-name>
		<url-pattern>/CustLoad</url-pattern>
	</servlet-mapping>
	<servlet>
		<description></description>
		<display-name>OpportunityTextLoader</display-name>
		<servlet-name>OpportunityTextLoader</servlet-name>
		<servlet-class>com.eone.dataload.OpportunityTextLoader</servlet-class>
	</servlet>
	<servlet-mapping>
		<servlet-name>OpportunityTextLoader</servlet-name>
		<url-pattern>/OppLoad</url-pattern>
	</servlet-mapping>
	<servlet>
		<description></description>
		<display-name>CustomersOpportunityLoader</display-name>
		<servlet-name>CustomersOpportunityLoader</servlet-name>
		<servlet-class>com.eone.dataload.CustomersOpportunityLoader</servlet-class>
	</servlet>
	<servlet-mapping>
		<servlet-name>CustomersOpportunityLoader</servlet-name>
		<url-pattern>/CustOptLoad</url-pattern>
	</servlet-mapping>
	<servlet>
		<description></description>
		<display-name>OppMngmtServlet</display-name>
		<servlet-name>OppMngmtServlet</servlet-name>
		<servlet-class>com.eone.web.OppMngmtServlet</servlet-class>
	</servlet>
	<servlet-mapping>
		<servlet-name>OppMngmtServlet</servlet-name>
		<url-pattern>/OppMngmt/*</url-pattern>
	</servlet-mapping>
````

The **servlet**' and **servlet-mapping** define which servlet must be run when a specific URL is called. For each servlet is defined the servlet class to run and his URL.
Most of the servlets define in the web.xml are part of data loaders except for the OppMngmtServlet which is the servlet that implements the odata service. For this servlet the **url-pattern** ends with /* because parameters and collections of a odata web service are part of the same URL.

**Authorizations**

```
        <login-config>
		<auth-method>FORM</auth-method>
	</login-config>
	<security-constraint>
		<web-resource-collection>
			<web-resource-name>Protected Area</web-resource-name>
			<url-pattern>/OppMngmt/*</url-pattern>
			<http-method>PUT</http-method>
			<http-method>DELETE</http-method>
			<http-method>GET</http-method>
			<http-method>POST</http-method>
		</web-resource-collection>
		<auth-constraint>
			<role-name>SalesRep</role-name>
		</auth-constraint>
	</security-constraint>
	<security-constraint>
		<web-resource-collection>
			<web-resource-name>Reserved Area</web-resource-name>
			<url-pattern>/index.html</url-pattern>
			<url-pattern>/CustLoad</url-pattern>
			<url-pattern>/OppLoad</url-pattern>
			<url-pattern>/CustOptLoad</url-pattern>
			<http-method>PUT</http-method>
			<http-method>DELETE</http-method>
			<http-method>GET</http-method>
			<http-method>POST</http-method>
		</web-resource-collection>
		<auth-constraint>
			<role-name>Admin</role-name>
		</auth-constraint>
	</security-constraint>
```

The tag **auth-method** specifies that, for some URL, it is required to logon to SCP in order to get access to them and each **security-constraint** specifies a group of one or more of these URL and links them to a role.
For instance, the URL /OppMngmt/*, for the methods PUT, POST, DELETE, GET, is linked to the role SalesRep. In SCP a user must have associated a role with this name in order to get access to this URL.

Wihtout these authorizations the URLs would be public and anyone could access to them without logon to SCP.

## 2 - index.html ##

This html page contains the links to the servlets to load demo data into the Data Base