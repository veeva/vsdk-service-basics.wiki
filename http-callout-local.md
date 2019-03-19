This samples uses the Vault Java SDK `MessageProcessor` and `HttpService` interfaces to implement this functionality.

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

## Code Logic

This example only operates on source document messages that have a `state` of `crosslink`.

Once the [vSDKCrosslinkDocumentAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKCrosslinkDocumentAction.java) document action adds a `Message` to the outbound queue, Spark sends the `Message` to the target vault's inbound queue where it is processed by a `MessageProcessor` Vault Java SDK class. 

The `MessageProcessor` then processes the messages and makes a local `HttpService` callout to create a crosslink document in the target vault.

In this example, [vSDKMessageProcessor](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/processors/vSDKMessageProcessor.java) contains the `localCreateCrosslink` method to process the inbound queue messages.

### Key Concepts

* The [vSDKLocalHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKLocalHttpCalloutAction.java) - takes user input from the `vSDK User Input Object` and sets new roles on a document. Once the roles have been modified, an HTTP Callout is made to initiate a workflow against the new owner.
* The [HttpCallouts](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/udc/HttpCallouts.java) contains the `localGetLifecycleActions` and `localStartDocWorkflow` methods to start a local HTTP Callout.

#### Change User Roles

#### Local HTTP Callout - Retrieve the Document Lifecycle Actions

Now that user roles have been updated and a new owner exists, the `HttpCallouts.localGetLifecycleActions` directly initiates an `HttpService` callout against the local target vault. 

This is done with `httpService.newLocalHttpRequest()`. The method creates a connection using the user that runs the Vault API call.

The method makes a Vault API call against `https://developer.veevavault.com/api/19.1/#retrieve-user-actions` to determine the name of the required Document Lifecycle Action.

The `HttpRequest` object works similar to other Java based HTTP request libraries. We can set the method, path, header, and body.

Here we use the current document's ID, major version, and minor version to initiate the Vault API call.

For our path, we only have to append the API portion after the DNS - e.g., '/api/v19.1/objects/documents/<docId>/versions/<major_version>/<minor_version>/lifecycle_actions'. The full DNS name is included by default when you create the request against the _Connection_ record.


```java
/** 
 * Runs against a local API connection to locate and verify the correct document workflow.
 * This is necessary so that the proper workflow is started when this method is used.
 * See https://developer.veevavault.com/api/19.1/#retrieve-user-actions for details
 * 
 * @param versionId of the document
 * @param userId of the document owner
 * @param params for API input
 */

public static void localGetLifecycleActions(String versionId, String userId, Map<String,String> params) {
   
	LogService logService = ServiceLocator.locate(LogService.class);
	HttpService httpService = ServiceLocator.locate(HttpService.class);
	
	String[] version_id = StringUtils.split(versionId, "_");
	
	//A `newLocalHttpRequest` is an Http Callout against the same vault (local) using the user that initiated the SDK code.
	//The user must have access to the action being performed or the Vault API will return an access error.
	HttpRequest request = httpService.newLocalHttpRequest()
			.setMethod(HttpMethod.GET)
			.appendPath("/api/v19.1/objects/documents/" + version_id[0] + "/versions/" + version_id[1] + "/" + version_id[2] + "/lifecycle_actions");

...
	
}
```

The `HttpRequest` is now setup and ready to be sent to the source vault. With the `/api/v19.1/objects/documents/<docId>/versions/<major_version>/<minor_version>/lifecycle_actions` endpoint, we want to receive JSON data back so you send the request with the `HttpResponseBodyValueType.JSONDATA` parameter value.

When the `HttpRequest` response from the local vault is received, it can be parsed through using the `JsonService` class.

The response values are used to determine if the required Document Lifecycle Action was located on the current document state and if it was, then initiate the workflow.

* First, the response is parsed into a `JsonData` object
* From the response, the `getJsonObject()` will get the response as a parseable `JsonObject`
    * Here the `getValue` method can be used to retrieve `responseStatus`, `responseDetails`, and `lifecycleActions`
* The `lifecycleActions` element is an array of JSON data. This is parsed into a `JsonArray` object.
    * Each lifecycle action is returned as an element of the array and must be parsed into a `JsonObject`. 
    * Individual fields can then be retrieved from each `JsonObject` that is in the `JsonArray`.


```java

public static void localGetLifecycleActions(String versionId, String userId, Map<String,String> params) {
   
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
					logService.info("Verifying Lifecycle Actions for document - " + String.join("_", version_id));
					
					JsonArray lifecycleActions = response.getJsonObject().getValue("lifecycle_actions__v", JsonValueType.ARRAY);
					
					for (int count = 0; count < lifecycleActions.getSize(); count++) {
						JsonObject action = lifecycleActions.getValue(count, JsonValueType.OBJECT);
						String actionLabel = action.getValue("label__v", JsonValueType.STRING);
						
						//If the correct action label is located, initiate `localStartDocWorkflow` to start the document workflow.
						if (actionLabel.contains("Start HTTP Workflow")) {
							logService.info("Located the workflow action '{}'", actionLabel);
							String actionName = action.getValue("name__v", JsonValueType.STRING);
							
							HttpCallouts.localStartDocWorkflow(versionId, userId, params, actionName);
						}
					}
				}
				else {
					logService.info("Failed to verify Lifecycle Actions for document - {} ", String.join("_", version_id));
					if (response.getJsonObject().contains("responseMessage") == true) {
						String responseMessage = response.getJsonObject().getValue("responseMessage", JsonValueType.STRING);
						logService.error("ERROR: {}", responseMessage);
						throw new RollbackException("OPERATION_NOT_ALLOWED", "HttpService Error on HTTP Workflow: " + responseMessage);
					}
					if (response.getJsonObject().contains("errors") ==  true) {
						JsonArray errors = response.getJsonObject().getValue("errors", JsonValueType.ARRAY);
						String type = errors.getValue(0, JsonValueType.OBJECT).getValue("type", JsonValueType.STRING);
						String message = errors.getValue(0, JsonValueType.OBJECT).getValue("message", JsonValueType.STRING);
						logService.error("ERROR {}: {}", type, message);
						throw new RollbackException("OPERATION_NOT_ALLOWED", "HttpService Error on HTTP Workflow: " + message);
					}
				}
			}
		})
		.onError(httpOperationError -> {
			int responseCode = httpOperationError.getHttpResponse().getHttpStatusCode();
			logService.info("RESPONSE: " + responseCode);
			logService.info(httpOperationError.getMessage());
			logService.info(httpOperationError.getHttpResponse().getResponseBody());
		})
		.execute();
}
```


#### Local HTTP Callout - Initiate the Document Lifecycle Workflow

If the `HttpCallouts.localGetLifecycleActions` determines that the current document state has an action called `Start HTTP Workflow`, then we can initiate the workflow with `HttpCallouts.localStartDocWorkflow`

```java
...

if (responseStatus.equals("SUCCESS")) {
	logService.info("Verifying Lifecycle Actions for document - " + String.join("_", version_id));
	
	JsonArray lifecycleActions = response.getJsonObject().getValue("lifecycle_actions__v", JsonValueType.ARRAY);
	
	for (int count = 0; count < lifecycleActions.getSize(); count++) {
		JsonObject action = lifecycleActions.getValue(count, JsonValueType.OBJECT);
		String actionLabel = action.getValue("label__v", JsonValueType.STRING);
		
		//If the correct action label is located, initiate `localStartDocWorkflow` to start the document workflow.
		if (actionLabel.contains("Start HTTP Workflow")) {
			logService.info("Located the workflow action '{}'", actionLabel);
			String actionName = action.getValue("name__v", JsonValueType.STRING);
			
			HttpCallouts.localStartDocWorkflow(versionId, userId, params, actionName);
		}
	}
	
...

}
```

The `HttpCallouts.localStartDocWorkflow` uses the `https://developer.veevavault.com/api/19.1/#initiate-user-action` API to start the workflow.

As with the previous HTTP Callout, this uses the current document's ID, major version, and minor version to initiate the Vault API call against a `HttpService.newLocalHttpRequest()` connection. The code then uses the new owner from the role change as the workflows *Approver* and appends any additional body parameters.

```java
/**
 * Runs against a local API connection to initiate a document workflow
 * The workflow is initiated for the "userId" which is the owner of the document.
 * See https://developer.veevavault.com/api/19.1/#initiate-user-action for details.
 * 
 * @param versionId of the document
 * @param userId of the document owner
 * @param params for API input
 * @param action starts the document workflow
*/

public static void localStartDocWorkflow(String versionId, String userId, Map<String,String> params, String action) {
   
	LogService logService = ServiceLocator.locate(LogService.class);
	HttpService httpService = ServiceLocator.locate(HttpService.class);
	
	String[] version_id = StringUtils.split(versionId, "_");
   
	//A `newLocalHttpRequest` is an Http Callout against the same vault (local) using the user that initiated the SDK code.
	//The user must have access to the action being performed or the Vault API will return an access error.
	HttpRequest request = httpService.newLocalHttpRequest()
			.setMethod(HttpMethod.PUT)
			.appendPath("/api/v19.1/objects/documents/" + version_id[0] + "/versions/" + version_id[1] + "/" + version_id[2] + "/lifecycle_actions/" + action)
			.setBodyParam("Approver", "user:" + userId);	

	for (String key : params.keySet()) {
		request.setBodyParam(key,params.get(key));
	}

...

```

As done previously, a Json Data response is received and then processed for the JsonData, JsonObject, and JsonArray classes.

```java
public static void localStartDocWorkflow(String versionId, String userId, Map<String,String> params, String action) {
   
...

   httpService.send(request, HttpResponseBodyValueType.JSONDATA)
            .onSuccess(httpResponse -> {
                int responseCode = httpResponse.getHttpStatusCode();
                logService.info("RESPONSE: " + responseCode);
                logService.info("RESPONSE: " + httpResponse.getResponseBody());
                
				JsonData response = httpResponse.getResponseBody();
				
				//This API call just initiates a workflow. Log success or errors messages depending on the results of the call.
				if (response.isValidJson()) {
					String responseStatus = response.getJsonObject().getValue("responseStatus", JsonValueType.STRING);
					
					if (responseStatus.equals("SUCCESS")) {
						logService.info("Starting HTTP  Workflow for document - " + String.join("_", version_id));
					}
					else {
						logService.info("Failed to start HTTP Workflow for document - {} ", String.join("_", version_id));
						if (response.getJsonObject().contains("responseMessage") == true) {
							String responseMessage = response.getJsonObject().getValue("responseMessage", JsonValueType.STRING);
							logService.error("ERROR: {}", responseMessage);
		        	        throw new RollbackException("OPERATION_NOT_ALLOWED", "HttpService Error on HTTP Workflow: " + responseMessage);
						}
						if (response.getJsonObject().contains("errors") ==  true) {
							JsonArray errors = response.getJsonObject().getValue("errors", JsonValueType.ARRAY);
							String type = errors.getValue(0, JsonValueType.OBJECT).getValue("type", JsonValueType.STRING);
							String message = errors.getValue(0, JsonValueType.OBJECT).getValue("message", JsonValueType.STRING);
							logService.error("ERROR {}: {}", type, message);
		        	        throw new RollbackException("OPERATION_NOT_ALLOWED", "HttpService Error on HTTP Workflow: " + message);
						}
					}
				}
            })
            .onError(httpOperationError -> {
                int responseCode = httpOperationError.getHttpResponse().getHttpStatusCode();
                logService.info("RESPONSE: " + responseCode);
                logService.info(httpOperationError.getMessage());
                logService.info(httpOperationError.getHttpResponse().getResponseBody());
            })
            .execute();

...

}
```