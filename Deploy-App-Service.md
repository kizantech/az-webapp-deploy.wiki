# Deploying an Azure Key Vault for storage of secrets and connection strings
### and optionally, Application Settings

1. Login to Azure Portal
2. Select "Create a Resource" button at the top of the ribbon
3. Select "Web App" from the popular service menu (or search if missing)
4. Select the Subscription you wish to use
5. Select the Resource Group you wish to deploy to, or click Create New
6. Create the name of the Web App, this must be unique. This will also double as the URL for the app if you are not using a Reverse Proxy (ie: Azure Front Door) with a custom domain. IE: kz-marketapp-dev (or if you are doing multi-region deployments, kz-marketapp-eastus-dev)
7. Leave the publish type as "Code" if you are using .NET Framework, or select "Docker Container" for .NET 6+
8. Set the Runtime stack to that which matches your application. For all versions of .NET Framework, you should select ASP.NET 4.8
* If you are on .NET 6+, change the Operating System to linux to reduce costs
9. Select the region you wish to deploy the resource. This should be the same region as your database deployment.
10. Select "Create New" for your pricing plan, name and select a pricing plan that matches your expected demands
11. Select the "Networking" tab at the top of the screen
12. Disable Public access if desired (Only if using a VPN or ExpressRoute when accessing Azure)
13. Enable Network Injection if desired, and select the network you created and attached your SQL Database to
14. Select the "Monitoring" tab
15. If desired, either enable or disable Application Insights to configure application logging and monitoring
16. Click Review and Create, and then the Create Button at the bottom of the screen.

At this point Azure will deploy the Web App Service. You should build and publish your application to a "Folder Profile" using Visual Studio.

## Deploying your application

At this point there are two ways to deploy your application to an Azure App Service without using Azure DevOps or GitHub integrations. For development environments, you can use Visual Studio to publish the application directly using the Publish action from the project context menu in Visual Studio 2019 or later. However, this method is unsafe as all code uploaded to the App Service is set to full permissions in order to allow for remote debugging through Visual Studio. This action should only be used during development of the application, and never in a production exposed application as it opens your code to vulnerability attacks.

The recommended method of code deployment for App Services in production is to use either the Azure Powershell script or Azure CLI, in combination with Visual Studio's Folder Deployment to create and deploy a zip file to the App Service. This will properly set all of the files to read-only to properly secure a production deployment.

The script in this repository will deploy code using the Azure Powershell actions. For instructions on how to use the Azure CLI to deploy a zip file, see https://learn.microsoft.com/en-us/azure/app-service/scripts/cli-deploy-ftp

## Connecting your application to your deployed database

On the "Configuration" tab in the resource tray on the left of the screen when you are viewing your deployed App Service, you can add connection strings, and configuration variables here. As long as you are using the standard .NET Framework or .NET 6 Configuration process, the variables you set here will override any values you have set in your web.config or appconfig.json files. Simply add a ConnectionString with the value of your connection string from your SQL Database to the ConnectionStrings list here.

## VNET Integration

It is recommended that you create a VNET, Subnet, and integrate the application and database with the VNET in order to secure communications between the application and database. This is completely optional, and outside of the scope of this document. For more information see - https://learn.microsoft.com/en-us/azure/app-service/configure-vnet-integration-enable