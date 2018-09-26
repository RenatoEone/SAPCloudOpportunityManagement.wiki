# Software Architecture

## 1 - Service Implementation Packages

In the Service Implementation Packeges there are all the classes the application needs to run the Odata service and access to the DB.

![](https://github.com/RenatoEone/UMLDiagrams/blob/master/uml_scp_opportunity_management/class_diagram_service_impl_scp_opp_mngmt.PNG)

**come.eone.CRUD**

The package com.eone.CRUD contains all DB operation for each DB table and ech class may contains all of the following methods or part of them:

```
public List<Entity> getEntyties() 
```

This method returns all the rows in a table. The returned type is a list of Apche Olingo Entity.

```
public Entity getEntity(List<UriParameter> keyPredicates)
```

This method return a single row of a table, in keyPredicates there is the key to access to the single element of a table