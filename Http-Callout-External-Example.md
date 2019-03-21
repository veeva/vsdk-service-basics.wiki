This samples uses the Vault Java SDK `HttpService` and `JsonService` interfaces to implement this functionality. These services are available for making HTTP Callouts from within the Vault Java SDK.

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

## Code Logic

This example only operates on the `vSDK Http Doctype` document in the `draft` state.

The [vSDKExternalHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKExternalHttpCalloutAction.java) document action and [vSDKHttpCallouts](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/udc/vSDKHttpCallouts.java) user-defined class demonstrate how to use an HTTP Callout to retrieve information from an external system.

Once the [vSDKExternalHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKExternalHttpCalloutAction.java) document action is run, an HTTP Callout is made to retrieve data from an external system.


### Key Concepts

* The [vSDKExternalHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKExternalHttpCalloutAction.java) - runs the `vSDKHttpCallouts.externalHttpCallout` method.
    * Retrieve data from a free open source public API endpoint (https://reqres.in/api/unknown/2)
    * Update the document's external ID `vsdk_http_external_id__c` with the `id`, `name`, and `pantone_value` from the external API response. 
* The [vSDKHttpCallouts](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/udc/vSDKHttpCallouts.java) contains the `externalHttpCallout` method to start a external HTTP Callout.



#### Initiate an External HTTP Callout

The [vSDKExternalHttpCalloutAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKExternalHttpCalloutAction.java) Document Action immediately runs the `vSDKHttpCallouts.externalHttpCallout` method to call the external system's API endpoint.


```java
@DocumentActionInfo(label="SDK: External Http Callout")
public class vSDKExternalHttpCallout implements DocumentAction {
	
    public void execute(DocumentActionContext documentActionContext) {

    	DocumentVersion docVersion = documentActionContext.getDocumentVersions().get(0);
    	
    	String id = docVersion.getValue("id", ValueType.STRING);
    	
    	vSDKHttpCallouts.externalHttpCallout(id);
    }

	public boolean isExecutable(DocumentActionContext documentActionContext) {
	    return true;
	}
}
```


#### External HTTP Callout - Construct the Request

With the document action started, the `vSDKHttpCallouts.externalHttpCallout` method directly initiates an `HttpService` callout against the external endpoint.

This is done with `httpService.newHttpRequest("external_http_callout")`. The method creates a connection using the `external_http_callout` Connection record that was created during the *Setup*. The `URL` field from that Connection record is used as initial path of the request.

Details on the open source endpoint can be found at https://reqres.in/. 

The `HttpRequest` object works similar to other Java based HTTP request libraries. We can set the method, path, header, and body.

Here we are issuing a GET request against `https://reqres.in/api/unknown/2`. 

Our `Connection` URL already has ``https://reqres.in` configured, so we only have to use `appendPath` to append `/api/unknown/2` to complete the API endpoint.

```java
request.appendPath("/api/unknown/2");
```

Optionally, we've also decided to send the current user's Session ID `${Session.SessionId}` in the header. In integration scenarios, the session ID could then be used by the external system to make its own API call into vault.

Information on available tokens for use can be found at https://developer.veevavault.com/sdk/#Integration_Tokens. It should be noted that when a token is used with the HTTP Callout functionality, that you must use `setResolveTokens(true)` on the request or else the token will not be resolved to the true value.


```java
/** 
 * Execute an API call to an external system via the `external_http_callout` connection.
 * This is against a free open source public API endpoint (https://reqres.in/api/unknown/2)
 * The API should return an external ID that is populated on the document (docId).
 * 
 * @param docId of the affected document
 * 
 */

public static void externalHttpCallout(String docId) {
	
	LogService logService = ServiceLocator.locate(LogService.class);
	DocumentService documentService = ServiceLocator.locate((DocumentService.class));
	logService.info("Entered externalHttpCallout method");
	
	//This is an external Http Request to the `external_http_callout`
	//Vault must have a `Connection` with the API name of `external_http_callout`
	//with a URL value of `https://reqres.in/api/unknown/2`.
	HttpService httpService = ServiceLocator.locate(HttpService.class);
	HttpRequest request = httpService.newHttpRequest("external_http_callout");
	
	//The configured connection provides the full DNS name. 
	request.setMethod(HttpMethod.GET);
	request.appendPath("/api/unknown/2");
	request.setHeader("Content-Type", "application/json");
	
	//Required is you want to send a user's SessionId to an external system.
	//This is not necessary for this example.
	//The `setResolveTokens` method resolves the ${Session.SessionId} token to the user's 
	//in-use sesssionId.
	request.setHeader("Authorization", "${Session.SessionId}");
	request.setResolveTokens(true);

...
}
```

The `HttpRequest` is now setup and ready to be sent to the external endpoint. We want to receive JSON data back so you send the request with the `HttpResponseBodyValueType.JSONDATA` parameter value.

When the `HttpRequest` response from the external system is received, it can be parsed through using the `JsonService` class.

The response values are used to determine if the required Document Lifecycle Action was located on the current document state and if it was, then initiate the workflow.

* First, the response is parsed into a `JsonData` object
* From the response, the `getJsonObject()` will get the response as a parseable `JsonObject`
    * Here the `getValue` method can be used to retrieve `id`, `name`, and `pantone_value` returned from the external API


```java
public static void externalHttpCallout(String docId) {
...
	
	//Send the request the external system. The response received back should be a JSON response.
	//First, the response is parsed into a `JsonData` object
	//From the response, the `getJsonObject()` will get the response as a parseable `JsonObject`
	//    * Here the `getValue` method can be used to retrieve `id`, `name`, and `pantone_value` returned from the external API
	httpService.send(request, HttpResponseBodyValueType.JSONDATA)
	.onSuccess(httpResponse -> {
		
		JsonData response = httpResponse.getResponseBody();
		
		//On a success response from the external API, populate the `vsd_http_external_id__c` field in value with:
		//`id`, `name`, and `pantone_value`
		if (response.isValidJson()) {
			if (httpResponse.getHttpStatusCode() == 200) {
				JsonObject data = response.getJsonObject().getValue("data", JsonValueType.OBJECT);
				
				String externalId = data.getValue("id",JsonValueType.NUMBER).toString() + "_"
								  + data.getValue("name",JsonValueType.STRING) + "_"
								  + data.getValue("pantone_value",JsonValueType.STRING);
			
				logService.info("External HTTP Request: SUCCESS");
				logService.info("External HTTP Data: " + externalId);
				
				DocumentVersion docVersion = documentService.newDocumentWithId(docId);
				docVersion.setValue("vsdk_http_external_id__c", externalId);
				documentService.saveDocumentVersions(VaultCollections.asList(docVersion));
			}
			else {
				logService.info("Http Callout Failed.");
			}
			response = null;
		}
		else {
			logService.info("externalHttpCallout error: Received a non-JSON response.");
		}
	})
	.onError(httpOperationError -> {
		logService.info(httpOperationError.getMessage());
		logService.info(httpOperationError.getHttpResponse().getResponseBody());
	}).execute();
	
	request = null;
}  
```

Once the external response is successfully received, the document's `vsdk_http_external_id__c` is set to a value of "{id}_{name}_{pantone_value}" based on the values from the external system.
