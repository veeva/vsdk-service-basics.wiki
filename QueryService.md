The Vault Java SDK **QueryService** allows developers to execute [VQL queries](https://developer.veevavault.com/vql/#introduction-to-vault-queries) from within custom vault extensions.

## Trigger Logic

The **[vSDKQueryService](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/vSDKQueryService.java)** trigger demonstrates this functionality by issuing a VQL query to determine if a record with the same name already exists in the affected vault. It then uses the queried data to modify fields on the new record before it is inserted - i.e., a **BEFORE_INSERT** operation.

### Key Concepts

* Issue a VQL query to find existing **vsdk_service_basics__c** records with the same name.
* If a record with the same name is found: 
    * Set the new record's **name__v** to "Copy of: '<name__v>' X".
    * Increment 'X' if the record already has other related "Copy of: '<name__v>' X" records.
    * Set the new record as related to the original queried record via the **related_to__c** object reference field.
* If a record doesn't exist: 
    * Insert the record with the **name__v** set as entered in the UI.

The below code initializes a QueryService object and then issues the following VQL query against the vault:

> select id, name__v, (select id from vsdk_service_basics__cr where name__v like 'Copy of: 'name'%') from vsdk_service_basics__c where name__v like 'name'

This query is looking for a **vsdk_service_basics__c** record that has a name__v matching "name". It is also performing a relationship subquery on the **vsdk_service_basics__cr** relationship (as defined by the related_to__c field) to find "Copy of: 'name'" records that are already related to this record.

```java
//Set the query up. Verify these queries using the API. 
//The QueryService.escape(string) escapes single quotes and backslashes for use within the query.
QueryService queryService = ServiceLocator.locate(QueryService.class);
String query = "select id, name__v, "
	        + "(select id from vsdk_service_basics__cr where name__v like '" + queryService.escape("Copy of: '" + name + "'") + " %') "  
	        + "from vsdk_service_basics__c where name__v like '" + name + "'";
QueryResponse queryResponse = queryService.query(query);
```