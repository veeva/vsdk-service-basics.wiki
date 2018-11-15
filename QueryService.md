The Vault Java SDK **QueryService** allows developers to execute [VQL queries](https://developer.veevavault.com/vql/#introduction-to-vault-queries) from within custom vault extensions.

## Trigger Logic

The **[vSDKQueryService](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/vSDKQueryService.java)** trigger demonstrates this functionality by issuing a VQL query to determine if a record with the same name already exists in the affected vault. It then uses the queried data to modify fields on the new record before it is inserted - e.g., a **BEFORE_INSERT** operation.

* Issue a VQL query to find existing **vsdk_service_basics__c** records with the same name.
* If a record with the same name is found, set the new record's **name__v** to "Copy of: <name__v> X".
    * Set the new record as related to the original queried record via the **related_to__c** object reference field.
* If a record doesn't exist, insert the record with the **name__v** set as entered in the UI.