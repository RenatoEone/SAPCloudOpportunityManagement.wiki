# Software Architecture

## 1 - Service Implementation Packages

In the Service Implementation Packeges there are all the classes the application needs to run the Odata service and access to the DB.

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/class_diagram_service_impl_scp_opp_mngmt.PNG)

**com.eone.CRUD**

The package com.eone.CRUD contains all DB operation for each DB table and ech class may contains all of the following methods or part of them:

```
public List<Entity> getEntyties() 
```

This method returns all the rows in a table. The returned type is a list of Apche Olingo Entity.

```
public Entity getEntity(List<UriParameter> keyPredicates)
```

This method return a single row of a table, in keyPredicates there is the key to access to the single element of a table.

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

Aftewards we can save the new row using the org.persistence.CustomerOpportunity.class.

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

