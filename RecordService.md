The Vault Java SDK **RecordService** allows developers to manage - create, read, update, and delete - object records from within custom vault extensions.

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

## Trigger Logic

The **[vSDKRecordService](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/vSDKRecordService.java)** trigger demonstrates this functionality by creating two new related records if the inserted record doesn't already have any records related to it. It uses the inserted record's ID to create the related records after it is inserted - i.e., a **AFTER_INSERT** operation.

### Key Concepts

* Create two related "vsdk_service_basics__c" records with the inserted record's ID.
* If the "related_to__c" field is empty, this is an original record and the related records should be created.
* If is not empty, don't create any new records. This indicates that one of the new related records is passing through the trigger.
* The related records will be named "Related to: '<name__v>' 1" and "Related to: '<name__v>' 2"