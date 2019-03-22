## **Introduction**

The HTTP Callout section of the **vsdk-service-basics** project covers how to use HTTP Callouts for local, Vault-to-Vault, and external use. The project will step through:

* Setup of the necessary Vault to Vault components
    * Vault _Connection_ records
    * Various Vault components for the sample project
* Sample Code for:
    * Example code for initiating a HTTP Callout against a local vault's API to start a document workflow.
    * Example code for initiating an HTTP Callout to an external API endpoint.
    * Example code for initiating a Vault to Vault HTTP Callout to create a CrossLink document in a target vault.

For documentation on HTTP Callouts, please see [HTTP Callout](https://developer.veevavault.com/sdk/#HTTP_Callout).

**You will need two sandbox vaults to run through this project.**


## **Setup**

There are two main steps to setup this project for use.
1.  Create _Connection_ records in the source and target vaults that link them together.
2.  Import the _vault packages_ to create necessary components. 

The project contains separate vault packages (VPK) in the "deploy-vpk" directory with the necessary Objects and Vault Java SDK code. One is for your *source* vault - the vault where you want to send messages from - and the second one is for your *target* vault - the vault where you want the messages to be delivered.

### **Create Connections**

The *Connection* object is used to create records that define connections between different vaults or between a vault and an external system.

In this use case, we will create an *external* connection and Vault to Vault records to link a *source* vault to a *target* vault.

#### External Connection

1.  Log in and navigate to **Admin** > **Connections** tab > **Connections** and click **Create**
2.  Choose the **External** connection type. Select **Continue**.
3.  Enter **External Http Callout** in the **Name** field. 
4.  Enter **external_http_callout** in the **API Name** field. 
5.  Enter `https://reqres.in/api/unknown/2` in the **URL** field. 
6.  Select **Save**.

    ![image](uploads/8f023270ed2f23dbb8cf1dcd17843ca9/image.png)

#### Vault to Vault Connection

##### First, in the source vault

1.  Log in and navigate to **Admin** > **Connections** tab > **Connections** and click **Create**
2.  Choose the **Vault to Vault** connection type. Select **Continue**.
3.  Enter **vSDK V2V Http Connection** in the **Name** field. 
4.  Enter **vsdk_v2v_http_connection** in the **API Name** field. 
5.  Enter your target vault's ID in the **Remote Vault Id** field. 
6.  Select your vault owner as the **Authorized Connection User**.
7.  Select **Save**.

    ![image](uploads/cccdd5727b8ae4a2d51e371461dcc928/image.png)

8. From the **Actions** menu of the new connection record, select **Download Connection File**

    *  This connection file is uploaded into the target vault to authorize a connection back to the source vault.
    
    ![image](uploads/df9294f1b4b38bace21c1ed52bee7624/image.png)


##### Next, in the target vault

1.  Log in and navigate to **Admin** > **Connections** tab > **Connections** and click **Create**
2.  Choose the **Vault to Vault** connection type. Select **Continue**.
3.  Enter **vSDK V2V Http Connection** in the **Name** field. 
4.  Enter **vsdk_v2v_http_connection** in the **API Name** field. 
5.  Select your vault owner as the **Authorized Connection User**.
6.  Select **Save**.
7. From the **Actions** menu of the new connection record, select **Connect from File**

    ![image](uploads/b2b46bbf6df2c646efb2420a03be5e88/image.png)

8. At the prompt, select **Choose** and locate the connection file you downloaded from your source vault.
9. Select **Continue**.

After a successful upload of the connection file, the connections in both vaults should have a Lifecycle State of "Active" and the "Remote Vault Details" section should be populated.

The connection between vaults is now validated and ready for use!


### **Import Vault Packages**

The VPKs need to be deployed to your vault prior to debugging these use cases. 

#### First, you need to download the project

1.  Clone or download the sample Maven project [vSDK Service Basics project](https://github.com/veeva/vsdk-service-basics) from GitHub.
2.  Run through the [Getting Started](https://developer.veevavault.com/sdk/#Getting_Started) guide to set up your deployment environment.


#### **Source and Target vaults** - deploy the required components

1.  In the **source** vault, log in and navigate to **Admin > Deployment > Inbound Packages** and click **Import**.
2.  Select the following file:  

    > Document action code and object component:  `<PROJECT_DIRECTORY>\deploy-vpk\httpcallouts\code\vsdk-http-sample-code.vpk`.

3.  From the **Actions** menu, select **Review & Deploy**. Vault displays a list of all code components in the package.  
4.  Review the prompts to deploy the package. You will receive an email when the deployment is complete.
5.  Repeat steps 1-4 for **one** of the following vault **document** components VPKs. This should match your vault type:

    > **Base** Vault components:  `<PROJECT_DIRECTORY>\deploy-vpk\httpcallouts\components\Base_vsdk-http-sample-components.vpk`

    > **Quality** Vault components:  `<PROJECT_DIRECTORY>\deploy-vpk\httpcallouts\components\Quality_vsdk-http-sample-components.vpk`

    > **Multichannel** Vault components:  `<PROJECT_DIRECTORY>\deploy-vpk\httpcallouts\components\Multichannel_vsdk-http-sample-components.vpk`

    > **Clinical** Vault components:  `<PROJECT_DIRECTORY>\deploy-vpk\httpcallouts\components\Clinical_vsdk-http-sample-components.vpk`

    > **RIM** Vault components:  `<PROJECT_DIRECTORY>\deploy-vpk\httpcallouts\components\RIM_vsdk-http-sample-components.vpk`

6. Navigate to the **Admin > Configuration > Document Lifecycles > vSDK HTTP Doctype Lifecycle > Workflow** tab.
7. Select the **HTTP Workflow**, and click the **Make configuration active** link.

    ![image](uploads/714ca8adaa53dfc3bdb76cc67de2d582/image.png)

8. In the **target** vault, repeat steps 1-5. This step in needed for the Vault to Vault example.

Once the packages have been deployed, you will want to review the configuration and understand the normal behavior so you can observe the effects of the sample code.


Below is a rundown of the included components.

##### Objects

-   vSDK User Input Object (vsdk_user_input_object__c)

##### Document Types

-   vSDK Http Doctype

##### Document Fields

-   vSDK Http External Id (vsdk_http_external_id__c)
-   vSDK Connection (vsdk_connection__c)

#### Picklists

-   vSDK Models (vsdk_models__c)
-   vSDK Integration Status (vsdk_integration_status__c)

##### Lifecycles

-  vSDK Http Doctype Lifecycle


##### Workflows

-  vSDK Http Doctype Workflow (vsdk_http_doctype_lifecycle__c.http_workflow__c)


##### Code
Source Vault:
-  SDK: Local Http Callout - com.veeva.vault.custom.actions.vSDKLocalHttpCalloutAction
-  SDK: Vault to Vault Http Callout - com.veeva.vault.custom.actions.vSDKVaultToVaultHttpCalloutAction
-  SDK: External Http Callout - com.veeva.vault.custom.actions.vSDKExternalHttpCalloutAction

## **Next Steps**

### HTTP Callout Sample Code

- [Run the project](../wiki/Httpcallout-Run-the-Project) provides details of how to run the project.
- [Local HTTP Callout Code logic](../wiki/Http-Callout-Local-Example) provides a detailed understanding of local HTTP Callouts.
- [External HTTP Callout Code logic](../wiki/Http-Callout-External-Example) provides a detailed understanding of external HTTP Callouts.
- [Vault-to-Vault HTTP Callout Code logic](../wiki/Http-Callout-Vault-to-Vault-Example) provides a detailed understanding of Vault-to-Vault HTTP Callouts.
