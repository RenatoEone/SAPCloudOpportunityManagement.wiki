# SAP Cloud Configuration #

Deploy Java Application into SCP, afterwards you need to configure the data source binding and the roles.

## Data source binding ##

In SCP click on the Java application you have delployed. In left menu click on **Data Source Bindings**, click on **New Bindings** button and select your default data base. This will be your default data base where to store your data as defined in web.xml file in the **resource-ref** tag.

If you do not have a data base in SCP already created, yuo need to create it first.

## Roles ##

In SCP click on the Java application you have deployed. In left menu click on **Roles**. Click on **New Role** button inorder to create e new role. You need to create two roles the same you have put in the **role-name** tags in the web.xml file: SalesRep and Admin.

For each role previously created, you need to assign the users they belongs to in the bottom left side of the Roles configuration page in SCP.

After that only authorized users can access to the URLs defined in the **security-constraint** tags in the web.xml file.