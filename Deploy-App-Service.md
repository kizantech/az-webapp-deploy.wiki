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
1. Go to the Azure Portal
2. Find and navigate to the Web App you created.
3. Go to the Deployment Center link on the left nav.
