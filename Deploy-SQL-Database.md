# Deploying a Azure SQL Database using Azure Portal

1. Login to the Azure Portal
2. Navigate to the [Select SQL Deployment Option](https://portal.azure.com/#create/Microsoft.AzureSQL) page
3. Under SQL Databases, ensure the Resource Type is set to "Single Database" and select Create
![image](https://github.com/kizantech/az-webapp-deploy/assets/1055990/84d54b5b-3cdc-4f1e-b419-9e2d61377022)
4. On the Basic tab of the form, under Project Details, select the Azure Subscription you want to deploy the database to.
5. For Resource Group, either select an existing resource group, or select *Create New* and name your resource group
6. Fill in the name for your Database. We recommend that you do not use environment names in Database names. ie: If the database is going to be named MarketData, don't name it MarketData-Dev etc, as it makes migrating data between environments more difficult. Instead set the server name in the next step with the environment name.
7. For Server, select Create New, and fill out the form with the following values:
* Server Name: Create a unique server name here. If you are only going to host a single database, you can use the database name, but you will most likely need a prefix and postfix to make it unique. The server name has to be unique across all of Azure. So for the above example of MarketData, if we use the Kizan company prefix, and we're deploying our dev environment, the database name would be *kz-marketdata-dev* which should be unique.
* Location: select the Azure region you wish to deploy to. This should be the same region you are deploying all resources for your application. If you are doing a multi-region deployment, you should include the region in your naming scheme as well (ie: *kz-marketdata-eastus-dev*)
* Authentication Method: We recommend that you disable SQL Authentication and use only Azure AD Authentication. However, this is going to depend on your corporate cloud security policies, so proceed accordingly.
* Server Admin login: either select the User Principal that will be assigned SA rights to the database, or create your SQL user here.
* Password: if you chose to use SQL Authentication, set a secure password here for the Server Admin login created above.

8. Leave "Want to use SQL Elastic Pool" set to No
9. Under Compute + storage, select Configure Database
10. This tutorial is written for serverless databases, so we're going to leave the Service Tier set to *General Purpose (Most budget-friendly serverless compute)* and set the *Compute Tier* to *Serverless*. Select Apply.
11. Under Backup storage redundancy, choose a redundancy option for the storage account where your backups will be stored.
12. Select Next: Networking at the bottom of the page.
13. On the Networking Tab, for Connectivity Method, if you have an Express Route configured or a VPN setup for accessing Azure Resources, select Private Endpoint, if not, select Public Endpoint. If you select Private Endpoint, you will need to create a Private Endpoint in the next step to continue. You will need a Virtual Network, Subnet, and a Private DNS zone configured in order to proceed. You can always start with a public endpoint and migrate to a private endpoint later if desired. This tutorial will assume you are using a Public endpoint.
14. For Firewall rules, set Add current client IP address to Yes, and leave Allow Azure services and resources to access this server set to No.
![image](https://github.com/kizantech/az-webapp-deploy/assets/1055990/0bdee5ab-415c-4d50-a50a-f7592faa40d2)
15. Under Connection policy, choose the Default connection policy and leave the Minimum TLS version at TLS 1.2
16. Select Next: Security at the bottom of the page.
![image](https://github.com/kizantech/az-webapp-deploy/assets/1055990/4d32926d-fd3d-405f-bffc-c68bf0da7aad)
17. On the Security page, you can choose the start a free trial of Microsoft Defender for SQL, as well as configure Ledger, Managed Identities, and TDE if you desire. This tutorial will not cover these topics. Select Additional Settings at the bottom of the page to continue when ready.
18. On the additional settings tab, Select "None" for *Use existing data* as we will be deploying our own database.
19. Select *Review + create* button at the bottom of the screen.

Wait for the deployment to finish and then we can continue with either Azure Data Studio, SQL Server Management Studio 18.6 or later, or Powershell to run our database scripts to deploy our database.