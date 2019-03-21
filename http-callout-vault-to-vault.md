This samples uses the Vault Java SDK `HttpService` and `JsonService` interfaces to implement this functionality. These services are available for making HTTP Callouts from within the Vault Java SDK.

For an example of how to do a CrossLink using async Spark Messaging instead, please see the [vSDK Spark V2V Sample](https://github.com/veeva/vsdk-spark-v2v-sample/wiki).

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

## Code Logic

This example only operates on the `vSDK Http Doctype` document in the `draft` state.

The [vSDKVaultToVaultHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKVaultToVaultHttpCalloutAction.java) document action and [vSDKHttpCallouts](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/udc/vSDKHttpCallouts.java) user-defined class demonstrate how to use an HTTP Callout to make Vault API call between two different vaults.

The example creates CrossLink is the Vault that is defined in the associated `Connection` record, an HTTP Callout is made to first verify that source vault Id and then make a CrossLink document in the target vault.

### Key Concepts

* The [vSDKVaultToVaultHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKVaultToVaultHttpCalloutAction.java) - takes the defined `Connection` defined in the `vSDK Connection` field and uses them to initiate HTTP Callouts. Two HTTP Callouts are then made: 
    * Verify the source vault Id by checking the target vault's `Connection` record
    * Use the source vault Id and `Connection` to create a CrossLink document in the target vault.
* The [vSDKHttpCallouts](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/udc/vSDKHttpCallouts.java) contains the `localGetLifecycleActions` and `localStartDocWorkflow` methods to start a local HTTP Callout.



#### Initiate an External HTTP Callout

The [vSDKVaultToVaultHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKVaultToVaultHttpCalloutAction.java) Document Action gather necessary input information for the `Create Document` Vault API - document Id, document name, document type, source vault Id, and lifecyle.

The code then queries for all the associated `Connection` records on the `vSDK Connection` field and attempts to create a CrossLink against them. The first step of this process is to call the  `vSDKHttpCallouts.v2vHttpQuery` method which retrieves the source vault Id by querying the target `Connection` record.

Note: this step isn't strictly necessary. You can hard-code the source Vault ID (which is a necessary field for creating a CrossLink using the API). The verification of the source ID via the `Connection` record helps to generalize the code for use as an example.  

```java
@DocumentActionInfo(label="SDK: Vault To Vault Http Callout")
public class vSDKVaultToVaultHttpCalloutAction implements DocumentAction {
	
    public void execute(DocumentActionContext documentActionContext) {

    	QueryService queryService = ServiceLocator.locate(QueryService.class);
    	DocumentVersion docVersion = documentActionContext.getDocumentVersions().get(0);
    	Map<String, String> httpParams = VaultCollections.newMap();
    	List<String> connections = VaultCollections.newList();
    	
    	String version_id = docVersion.getValue("id", ValueType.STRING) + "_" + 
    				docVersion.getValue("major_version_number__v", ValueType.NUMBER).toString() + "_" + 
    				docVersion.getValue("minor_version_number__v", ValueType.NUMBER).toString();
    	
    	httpParams.put("docId", docVersion.getValue("id", ValueType.STRING));
    	httpParams.put("docName", docVersion.getValue("name__v", ValueType.STRING));
    	httpParams.put("type", "vSDK HTTP Doctype");
    	httpParams.put("lifecycle", "vSDK HTTP Doctype Lifecycle");
    	
    	String query = "select id, (select api_name__sys, remote_connection_id__sys from document_vsdk_connection__cr) from documents where version_id = '" + version_id + "'";

    	QueryResponse queryResponse = queryService.query(query);
    	
    	queryResponse.streamResults().forEach(qr -> {
            QueryResponse subQueryResponse = qr.getSubqueryResponse("document_vsdk_connection__cr");
            
            subQueryResponse.streamResults().forEach(subqr -> {
            	String connection = subqr.getValue("api_name__sys", ValueType.STRING);
            	String remoteConnectionId = subqr.getValue("remote_connection_id__sys", ValueType.STRING);
            	vSDKHttpCallouts.v2vHttpQuery(httpParams, connection, remoteConnectionId);
            });
        });
    }
}
```
#### Vault to Vault HTTP Callout - Query for Source Vault ID

With the document action started, the `vSDKHttpCallouts.v2vHttpQuery` method directly initiates an `HttpService` callout against the target vault endpoint.

This is done with `httpService.newHttpRequest(connection)`. The method creates a connection using the `Connection` record defined on the document. In this case, it should be `vsdk_v2v_http_connection` which is the `Connection` created during the *Setup*.

```java
HttpService httpService = ServiceLocator.locate(HttpService.class);
HttpRequest request = httpService.newHttpRequest("connection");
```

The HttpRequest object works similar to other Java based HTTP request libraries. We can set the method, path, header, and body.

The body is a [VQL query](https://developer.veevavault.com/vql/#introduction-to-vault-queries) in the standard VQL API format. It queries against the target `connection__sys` object:

`SELECT remote_vault_id__sys FROM connection__sys WHERE id CONTAINS ('remoteConnectionRecordId')`

This VQL query will retrieve the source vault's ID from the target vault. 

For our path, we only have to append the API portion after the DNS - e.g., "/api/v19.1/query". The full DNS name is included by default when you create the request against the Connection record.


```java
//Retrieve the source vault ID from the target's Connection record.
//The Vault to Vault Connection record contain detail for each other remote vault information.
//This step isn't strictly necessary, but the Create Document API endpoint requires the source vault ID.
public static void v2vHttpQuery(Map<String, String> parameters, String connection, String remoteConnectionId) {
	
	LogService logService = ServiceLocator.locate(LogService.class);
	
	//This is a vault to vault Http Request to the input connection
	HttpService httpService = ServiceLocator.locate(HttpService.class);
	HttpRequest request = httpService.newHttpRequest("connection");

	//The configured connection provides the full DNS name. 
	//For the path, you only need to append the API endpoint after the DNS.
	//The query endpoint takes a POST where the BODY is the query itself.
	request.setMethod(HttpMethod.POST);
	request.appendPath("/api/v19.1/query");
	request.setHeader("Content-Type", "application/x-www-form-urlencoded");
	String query = "select remote_vault_id__sys from connection__sys where id contains ('" + remoteConnectionId + "')";
	request.setBodyParam("q", query);
...
}
``` 

Once the request is build, we can send the request and process the Vault APIs response. We want to receive JSON data back so you send the request with the `HttpResponseBodyValueType.JSONDATA` parameter value.

```java
httpService.send(request, HttpResponseBodyValueType.JSONDATA)
```

The JSON response is then parsed, verified, and then the source vault ID is sent to the `vSDKHttpCallouts.v2vCreateCrossLink` method.

```java
public static void v2vHttpQuery(Map<String, String> parameters, String connection, String remoteConnectionId) {
  
...

	//Send the request the target vault. The response received back should be a JSON response.
	//First, the response is parsed into a `JsonData` object
	//From the response, the `getJsonObject()` will get the response as a parseable `JsonObject`
	//    * Here the `getValue` method can be used to retrieve `responseStatus`, `responseDetails`, and `data`
	//The `data` element is an array of JSON data. This is parsed into a `JsonArray` object.
	//    * Each queried record is returned as an element of the array and must be parsed into a `JsonObject`. 
	//    * Individual fields can then be retrieved from each `JsonObject` that is in the `JsonArray`.

	httpService.send(request, HttpResponseBodyValueType.JSONDATA)
	.onSuccess(httpResponse -> {
		
		JsonData response = httpResponse.getResponseBody();
		
		if (response.isValidJson()) {
			String responseStatus = response.getJsonObject().getValue("responseStatus", JsonValueType.STRING);
			
			if (responseStatus.equals("SUCCESS")) {
				JsonArray data = response.getJsonObject().getValue("data", JsonValueType.ARRAY);
				
				logService.info("HTTP Query Request: SUCCESS");
				
				//Retrieve each record returned from the VQL query.
				//Each element of the returned `data` JsonArray is a record with it's queried fields.
				String sourceVaultId = null;
				for (int i = 0; i < data.getSize();i++) {
					JsonObject queryRecord = data.getValue(i, JsonValueType.OBJECT);
					
					sourceVaultId = queryRecord.getValue("remote_vault_id__sys", JsonValueType.STRING);
				}
				
				logService.info("HTTP Query Request: Connection located for source vault {}", sourceVaultId);
				parameters.put("vaultId", sourceVaultId);
				vSDKHttpCallouts.v2vCreateCrosslink(parameters, connection);
			}
...
}
```

#### Vault to Vault HTTP Callout - Creating the target Crosslink Document

With the source Vault ID in hand, the `vSDKHttpCallouts.v2vCreateCrosslink` can directly start an `HttpService` callout against the target vault to create the CrossLink document. 

This is done with `httpService.newHttpRequest(connection)`. The method creates a connection using the `Connection` record defined on the document. In this case, it should be `vsdk_v2v_http_connection` which is the `Connection` created during the *Setup*.

Here we grab the provided `parameters` Map items for the `docId`, `docName`, `type`, `lifecycle`, and `vaultId` and use them to set parameters for the Vault API call.

**Note:** if your Base Document type has any additional required fields, they will have to be manually configured in the code and then redeployed for the functionality to work. This code serves as an example.

```java
/** 
 * Opens a v2v connection to a target vault to create a crosslink document.
 * 
 * **** NOTE ****
 * If your vault has additional required fields, they will need to be set with `setBodyParam`
 * 
 * @param parameters for the API body
 * @param connection that vault is executing the API call against
 */

public static void v2vCreateCrosslink(Map<String, String> parameters, String connection) {
   
	LogService logService = ServiceLocator.locate(LogService.class);
	HttpService httpService = ServiceLocator.locate(HttpService.class);
   
	String docId = parameters.get("docId");
	String docName = parameters.get("docName");
	String type = parameters.get("type");
	String lifecycle =  parameters.get("lifecycle");
	String vaultId =  parameters.get("vaultId");
	
	logService.info("Creating Crosslink for document {} : {} Vault to Vault connection {}", docId, docName, connection);
   
	//Initiate an HTTP Callout against the provided Vault to Vault connection. This record must exist and be active in both vaults.
	//The various required detailed are then set from the provided input data.
	HttpRequest request = httpService.newHttpRequest(connection)
			.setMethod(HttpMethod.POST)
			.appendPath("/api/v19.1/objects/documents")
			.setBodyParam("source_document_id__v",docId)
			.setBodyParam("source_vault_id__v", vaultId)
			.setBodyParam("source_binding_rule__v", "Latest version")
			.setBodyParam("name__v",docName)
			.setBodyParam("type__v",type)
			.setBodyParam("lifecycle__v", lifecycle);

```

After the code has successfully run, there will be a new crosslink document in the target vault that points to the source vault's document that you just ran the `vSDK: Vault to Vault Http Callout` action on.

The code will also output a log message displaying if the creation was successful or not.

```java
public static void v2vCreateCrosslink(Map<String, String> parameters, String connection) {
   
...

 httpService.send(request, HttpResponseBodyValueType.JSONDATA)
            .onSuccess(httpResponse -> {
                int responseCode = httpResponse.getHttpStatusCode();
                logService.info("RESPONSE: " + responseCode);
                logService.info("RESPONSE: " + httpResponse.getResponseBody());
                
                JsonData response = httpResponse.getResponseBody();
                
                if (response.isValidJson()) {
                    String responseStatus = response.getJsonObject().getValue("responseStatus", JsonValueType.STRING);
    				
    				if (responseStatus.equals("SUCCESS")) {
    					logService.info("Successfully created CrossLink for Document ID {}", docId);
    				}
...
}

```