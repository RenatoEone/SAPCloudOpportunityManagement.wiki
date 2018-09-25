# SAP Cloud Opportunity Management Java Application
***
### SAP CloudOpportunity Management is a demo app aim to demonstrate the basis functionality of a SAP Fiori App deployed onto SAP Cloud Platform and run in the backend system by a Java JPA + Olingo application. This GitHub project contains the Java codes only
***
## 1 - Opportunity Management App: Overview
In the Opportunity Management App a Sales Rep can create a sales opportunity for a customer by setting the type of opportunity and the expected revenue.

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/UseCaseDiagram.PNG)

The user browses the customers list and selects one of them by clicking on it. In right panel of the application the customer details and all his opportunity will appear. Here the user can create a new opportunity by clicking on the button <strong> New Opportunity </strong> or modify some attributes (opportunity status and estimated value) of an existing opportunity by clicking on it in the opportunities list.

An opportunity has four attributes: <strong> date, opportunity type, status, estimated value </strong>

**Date:** is set by the Javascript sapui5 app when a new opportunity is created and it can not be changed.
<br>**Opportinity Type:** must be choosed by the user from a predefined list when a new opportunity is created. This list is stored in the opportunity master data table.
<br>**Status:** there are three different status for an opportunity, *open, win and lost.*When an opportunity is created the status is *open* afterwards user can change this status.
<br>**Estimated Value:** is the estimated value of the revenue.

## 2 - Data Base Schema

DB schema is made up by three tables: the customer master data table **Customer**, the opportunity master data table **Opportunity** and the **CustomerOpportunity** table containing the list all opportunities created by the sales rep for his owns customers

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/db_scp_opp_mngmt.PNG)

## 3 - Software Architecture: overview

Software Architecture is made up of two principal component: JPA  and Apache Olingo.

#### JPA 

In this projects is used the Eclipselink implementation of JPA to store data into the data base. For each table of the data base JPA creates an Entity, which is a class containing as attributes the fields of the table. The name of the class is the same of the data base table.
For each JPA entity has been created an EntiytCRUD Class (i.e. CustomerCRUD, OpportunityCRUD, CustomerOpportunityCRUD) that implements CRUD operations using JPA libraries.

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/persisent_architecture_scp_opp_mngmt.PNG)

The Java Class DBConnection creates the connection to the DB aftewards the EntityCRUD class can access to all DB operations via JPA libraries.

#### Apache Olingo

Odata Web Services are implemented with Apache Olingo by three classes: CollectionProcessor for processing entity sets requests, EntityProcessor for processing single entity requests of type GET, UPDATE, POST and EdmProcessor for metadata requests.

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/olingo_jpa_architecture_scp_opp_mngmt.PNG)

CollectionProcessor and EntityProcessor classes use EntityCRUD classes to get or store data into the db; EdmProcessor is a descriptor of the service and does not use JPA to access the db. These three classe are wrapped around a servlet and in order to consume the Odata Service the client must "call" via http request this servlet.

#### Servlet Implementation

Servlet impletantation is very simple and most of the code shuold be taken for granted. Only the method **service** is implementend in the servlet


```
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		 try {
		      // create odata handler and configure it with CsdlEdmProvider and Processor
		      OData odata = OData.newInstance();
		      ServiceMetadata edm = odata.createServiceMetadata(new OppMngmtEdmProvider(), new ArrayList<EdmxReference>());
		      ODataHttpHandler handler = odata.createHandler(edm);
		      handler.register(new OppMngmtCollectionProcessor());
		      handler.register(new OppMngmtEntityProcessor());

		      // let the handler do the work
		      handler.process(request, response);
		    } catch (RuntimeException e) {
		    	throw new ServletException(e);
		    }
	}

}
```

The line

```
ServiceMetadata edm = odata.createServiceMetadata(new OppMngmtEdmProvider(), new ArrayList<EdmxReference>());
```

creates the service and the metadata response

and the lines

```
handler.register(new OppMngmtCollectionProcessor());
handler.register(new OppMngmtEntityProcessor());
```

register the entity set (Collection Processor) and the entity response. In the servlet you do not have to do anything else.