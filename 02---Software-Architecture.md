# Software Architecture

## 1 - Service Implementation Packages

In the Service Implementation Packeges there are all the classes the application needs to run the Odata service and access to the DB.

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/class_diagram_service_impl_scp_opp_mngmt.PNG)

**com.eone.CRUD**

The package com.eone.CRUD contains all DB operations for each DB table and each class may contains all of the following methods or part of them:

```
public List<Entity> getEntyties() 
```

This method returns all the rows in a table. The returned type is a list of Apche Olingo Entity.

```
public Entity getEntity(List<UriParameter> keyPredicates)
```

This method return a single row of a table, in keyPredicates there is the key to access to the single element of a table.
In the case of a Customer Opportunity we need to retrive informations from two table: CustomerOpportunity and  Opportunity that contains the opportunity type text, because in this case the Odata Enity CustomerOpportunity contains data from both the tables

```
customerOpportunity = em.find(CustomerOpportunity.class, Long.parseLong(key.getText()));
opportunity         = em.find(Opportunity.class, Long.parseLong(customerOpportunity.getOppID()));
```

The method _find_ in the code return a row from a table of type CustomerOpportunity.class using _key.getText()_ as key (see JPA documentation for more informations)

Others methods:

```
public long createEntity(String custID, String oppID, String date, String status, String estimatedValue)
```

This method exists only for the CustomerOpportunityCRUD class and it is used to save a new Opportunity created by the user. As parameters it take all the attributes of an opportunity and save them into the data base.
In order to create a new entry in the DB first of all we need to get the maximun key stored in the table and increase it by one. We will use this number for the new key

```
Query q = em.createQuery("SELECT max(co.id) FROM CustomerOpportunity co", CustomerOpportunity.class);
long maxId = (Long)q.getSingleResult();
maxId+=1;
```

Aftewards we can save the new row using JPA. 

```
CustomerOpportunity co = new CustomerOpportunity();
co.setId(maxId);
co.setCustID(custID);
co.setOppID(oppID);
co.setDate(date);
co.setStatus(status);
co.setEstimatedValue(estimatedValue);
		
em.persist(co);
em.getTransaction().commit();
```

The last method implemented only in CustomerOpportunity is updateEntity

```
public void updateEntity(List<UriParameter> keyPredicates, Entity requestEntity)
```

This method take two parameters: keyPredicate which is the key of the record we want to modify and requestEntity which are the new values of the row. The method finds the row to modify first and afterwards updates the attributes _status_ and _estimatedValue_.

```
for(UriParameter key: keyPredicates) {
			if(key.getName().equals("id")){
				custumerOpportunity = em.find(CustomerOpportunity.class, Long.parseLong(key.getText()));
			}
			
		}
		
		List<Property> entityPropertiesList= requestEntity.getProperties();
		
		for (Property p: entityPropertiesList) {
			if (p.getName().toString().equals("status")) {
				status = p.getValue().toString(); 
			} else if (p.getName().toString().equals("estimatedValue")){
				estimatedValue = p.getValue().toString();
			}
		}
		
		custumerOpportunity.setStatus(status);
		custumerOpportunity.setEstimatedValue(estimatedValue);
		
		em.getTransaction().commit();
		em.close();
```

**com.eone.services**

This package contains the classes to implement the OData web service.

_OppMngmtEdmProvider_

This class extend _the abstract Olingo class CsdlAbstractEdmProvider, it returns the web service schema and is called everytime the client ask for $metadata informations.

_OppMngmtCollectionProcessor_

This class implements the Olingo interface EntityCollectionProcessor and his method _readEntityCollection_ is called each time the client ask for a GET request for the all entities of a collection.
This method retrieve data from DB using the private method _getData_ (which is not part of the interface implementation)

```
EntityCollection entitySet = getData(edmEntitySet);
```

The method _getData(EdmEntitySet edmEntitySet)_ select the proper CRUD class depending on the collection in the URI (i.e. Customer, Opportinities, CustomerOpportunities.

```
private EntityCollection getData(EdmEntitySet edmEntitySet) {
		
		switch (edmEntitySet.getName()) {
		case OppMngmtEdmProvider.ES_CUSTOMERS_NAME:
			EntityCollection customersCollection = new EntityCollection();
			CustomerCRUD cCRUD = new CustomerCRUD();
		    List<Entity> customerList = customersCollection.getEntities();
		    customerList.addAll(cCRUD.getEntyties());
		    return customersCollection;
		case OppMngmtEdmProvider.ES_CUSTOPTS_NAME:
			EntityCollection customersOptsCollection = new EntityCollection();
			CustomerOpportunityCRUD coCRUD = new CustomerOpportunityCRUD();
		    List<Entity> customerOptsList = customersOptsCollection.getEntities();
		    customerOptsList.addAll(coCRUD.getEntyties());
		    return customersOptsCollection;
		case OppMngmtEdmProvider.ES_OPPORTUNITIES_NAME:
			EntityCollection opportunitiesCollection = new EntityCollection();
			OpportunityCRUD opCRUD = new OpportunityCRUD();
		    List<Entity> opportunityList = opportunitiesCollection.getEntities();
		    opportunityList.addAll(opCRUD.getEntyties());
		    return opportunitiesCollection;
		default:
			return null;
		}
				
	}
```

_OppMngmtEntityProcessor_

this class implements the Olingo interface EntityProcessor. This class have five methods in order to create, delete, update and delete a single entity.

```
public void init(OData arg0, ServiceMetadata arg1)
```

The method initialize Odata data and the service metadata. This informations will be used in the others methods

```
public void createEntity(ODataRequest arg0, ODataResponse arg1, UriInfo arg2, ContentType requestFormat,
			ContentType responseFormat) throws ODataApplicationException, ODataLibraryException
```

This method is called each time a POST request is sent to the web service. The data is prepared and the private method _ putData(EdmEntitySet edmEntitySet, Entity requestEntity)_ is called in order to store data into the db.

```
// 2.2 do the creation in backend, which returns the newly created entity
		Entity createdEntity = putData(edmEntitySet, requestEntity);
```

This is a custom method end is not part of the interface implementation. This method has been created only to keep the code easy to maintain. Once the _putData_ method completed the _createEntity_ method prepare the web service response data.

```
public void readEntity(ODataRequest arg0, ODataResponse arg1, UriInfo arg2, ContentType arg3)
			throws ODataApplicationException, ODataLibraryException
```

This method is called each time a GET request is sent to the web service. The data is prepared and the private method _ getData(edmEntitySet, keyPredicates)_ is called in order to retrieve data from the db.

```
// 2. retrieve the data from backend
		List<UriParameter> keyPredicates = uriResourceEntitySet.getKeyPredicates();
		Entity entity = this.getData(edmEntitySet, keyPredicates);
```

This is a custom method end is not part of the interface implementation. This method has been created only to keep the code easy to maintain. Once the _getDatamethod_ completed the _readEntity_ method prepare the web service response data.

```
public void updateEntity(ODataRequest request, ODataResponse response, UriInfo uriInfo, ContentType requestFormat, ContentType responseFormat)
			throws ODataApplicationException, ODataLibraryException
```

This method is called each time an UPDATE request is sent to the web service. The data is prepared and the private method _updateData(EdmEntitySet edmEntitySet, List<UriParameter> keyPredicates, Entity requestEntity, HttpMethod httpMethod)_ is called in order to update data into the db.

```
// 2.2 do the modification in backend
		  List<UriParameter> keyPredicates = uriResourceEntitySet.getKeyPredicates();
		  // Note that this updateEntity()-method is invoked for both PUT or PATCH operations
		  HttpMethod httpMethod = request.getMethod();
		  
		  updateData(edmEntitySet, keyPredicates, requestEntity, httpMethod);
```

This is a custom method end is not part of the interface implementation. This method has been created only to keep the code easy to maintain.

The others methods (_puData, getData, updateData_) use the CRUDs class in order to access the db.

```
private void updateData(EdmEntitySet edmEntitySet, List<UriParameter> keyPredicates, Entity requestEntity,
			HttpMethod httpMethod) {
		
		if(httpMethod.toString().equals(httpMethod.PUT.toString())) {
			
			switch (edmEntitySet.getName()) {
			case OppMngmtEdmProvider.ES_CUSTOPTS_NAME:
				CustomerOpportunityCRUD coCRUD = new CustomerOpportunityCRUD();
				coCRUD.updateEntity(keyPredicates,requestEntity);
			}
			
		}
		
		
	}

	private Entity getData(EdmEntitySet edmEntitySet, List<UriParameter> keyPredicates) {

		switch (edmEntitySet.getName()) {
		case OppMngmtEdmProvider.ES_CUSTOMERS_NAME:
			CustomerCRUD cCRUD = new CustomerCRUD();
			return cCRUD.getEntity(keyPredicates);
		case OppMngmtEdmProvider.ES_CUSTOPTS_NAME:
			CustomerOpportunityCRUD coCRUD = new CustomerOpportunityCRUD();
			return coCRUD.getEntity(keyPredicates);
		default:
			return null;
		}

	}

	private Entity putData(EdmEntitySet edmEntitySet, Entity requestEntity) {
		
		long CustOppId=0;
		
		switch (edmEntitySet.getName()) {
		case OppMngmtEdmProvider.ES_CUSTOPTS_NAME:
			CustomerOpportunityCRUD coCRUD = new CustomerOpportunityCRUD();
			CustOppId = coCRUD.createEntity(requestEntity.getProperty("custID").getValue().toString(), 
					                    requestEntity.getProperty("oppID").getValue().toString(), 
					                    requestEntity.getProperty("date").getValue().toString(), 
					                    requestEntity.getProperty("status").getValue().toString(),
					                    requestEntity.getProperty("estimatedValue").getValue().toString());
			requestEntity.getProperty("id").setValue(ValueType.PRIMITIVE, CustOppId);
			return (CustOppId!=0)? requestEntity:null;
		default:
			return null;
		}

	}
```
Each method work for every Entity Set of the web service so, in order to decide which CRUD class to use, this methods access the entity set name in the URL request using the method _edmEntitySet.getName()_

_FilterExpressionVisitor_

This class appliy filters to an entity collection. When requesting a list of an entity from a web service, the standard behaviour is to return all entity of the collection. With the query option *$filter* in the URI is possible to apply filters to the list. The web service has to manage this filters by their own. In the _readEntityCollection_ method of the _OppMngmtCollectionProcessor_ class after the reading all entity of the collection if filters exist they will apply using the _FilterExpressionVisitor_ class.

```
// 2nd: fetch the data from backend for this requested EntitySetName
		  // it has to be delivered as EntitySet object
		  EntityCollection entitySet = getData(edmEntitySet);
		  
		  FilterOption filterOption = arg2.getFilterOption();
		  if(filterOption != null) {
			  
			  Expression filterExpression = filterOption.getExpression();
			  
			  try {
				  List<Entity> entityList = entitySet.getEntities();
				  Iterator<Entity> entityIterator = entityList.iterator();

				  // Evaluate the expression for each entity
				  // If the expression is evaluated to "true", keep the entity otherwise remove it from
				  // the entityList
				  while (entityIterator.hasNext()) {
				    // To evaluate the the expression, create an instance of the Filter Expression
				    // Visitor and pass the current entity to the constructor
				    Entity currentEntity = entityIterator.next();
				    FilterExpressionVisitor expressionVisitor = new FilterExpressionVisitor(currentEntity);

				    // Evaluating the expression
				    Object visitorResult = filterExpression.accept(expressionVisitor);
				 // The result of the filter expression must be of type Edm.Boolean
				     if(visitorResult instanceof Boolean) {
				        if(!Boolean.TRUE.equals(visitorResult)) {
				          // The expression evaluated to false (or null), so we have to remove the
				          // currentEntity from entityList
				          entityIterator.remove();
				        }
				     } else {
				         throw new ODataApplicationException("A filter expression must evaulate to type Edm.Boolean", HttpStatusCode.BAD_REQUEST.getStatusCode(), Locale.ENGLISH);
				     }
				  } // End while
				} catch (ExpressionVisitException e) {
				   throw new ODataApplicationException("Exception in filter evaluation",
				                 HttpStatusCode.INTERNAL_SERVER_ERROR.getStatusCode(), Locale.ENGLISH);
				}
		  }
```

**com.eone.web**

This package contain the serlvet implementation of the web service.

_OppMngmtServlet_

This class is illustrated in [SAP Cloud Opportunity Management Java Application](https://github.com/RenatoEone/SAPCloudOpportunityManagement/wiki/SAP-Cloud-Opportunity-Management-Java-Application)