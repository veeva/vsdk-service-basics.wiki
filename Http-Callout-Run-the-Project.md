# Run the Project

To see the project in action, follow the steps below. As part of the _Setup_, the required code has already been deployed to your vault. 

There are three parts to this project: 
* Run a Local HTTP Callout to start a document workflow.
* Run an External HTTP Callout to retrieve a set of fields and populate an external ID from an external system.
* Run a Vault to Vault HTTP Callout to create a CrossLink Document in a target vault.

## Prerequisites
1. In the **target** vault, make sure that CrossLink documents are enabled.
    * Navigate to **Business Admin** > **Settings** > **Enable CrossLink Documents** 
2. Verify that the **source** vault's user has access to the source vault.
3. Documentation on CrossLink configuration can be found at [CrossLink Administration](http://vaulthelp.vod309.com/wordpress/?p=23139).

**Note**: if your Base Document type has any additional required fields, they will have to be manually configured in the [vSDKMessageProcessor](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/processors/vSDKMessageProcessor.java) code and then redeployed for the functionality to work. This code serves as an example.


## Source Vault - Create the Document:
1.  In the **source** vault, create a documents with the  **vSDK Http Doctype** type:
    -   From the main page select  **Create > Upload**
    -   Upload the  **vSDK Http Doctype Demo File.txt** file in the  **deploy-vpk/httpcallouts**  directory.
    -   Under the **Choose document type** field, select the **vSDK Http Doctype** type.   
        
    ![image](../uploads/da1acc8546bbd7ed28d908258922c141/image.png)

2. Click **Next**.
3. In the **vSDK Connection** field, select the **vSDK V2V HTTP Connection** created in the *Setup*.

### Local HTTP Callout

1. Navigate to your **vSDK Http Doctype Demo File** document in your source vault.
2. Click the **Actions** menu and the select **SDK: Local Http Callout** user action.
3. In the **vSDK User Input Object** prompt, populate the **Owner**, **Viewer**, and **Editor** with your current user.

    ![image](../uploads/7800a4e3106e7d41d41e6036817d3e7f/image.png)

4. Click **Continue**.
5. After the SDK action has processed, refresh the document web page and the HTTP Workflow will be started.

    ![image](../uploads/0835f6e0bc3439bffb2f602860da5878/image.png)


### External HTTP Callout

1. Navigate to your **vSDK Http Doctype Demo File** document in your source vault.
2. Click the **Actions** menu and the select **SDK: External Http Callout** user action.
3. After the action has completed, refresh the webpage.
4. Verify that the **vSDK HTTP External Id** field is now populated.

    ![image](../uploads/9f22073a46ac092f4a016b2ecc10ef0a/image.png)


### Vault to Vault HTTP Callout

#### Source Vault
1. Navigate to your **vSDK Http Doctype Demo File** document in your source vault.
2. Click the **Actions** menu and the select **SDK: Vault to Vault Http Callout** user action.
3. After the action has completed, refresh the webpage.
4. Verify that the **Related CrossLinks** section is now populated.

    ![image](../uploads/e020eedc7582d9932ae952c9e0571bbd/image.png)

#### Target Vault:
1.  In the **target** vault, navigate to the **Library** tab and locate the new **vSDK Http Doctype demo File**.
2.  This will be a crosslinked document that is linked to the **vSDK Http Doctype demo File* that was just created in the source vault above.


That completes the example. Next steps are to dive into the code logic.

---
