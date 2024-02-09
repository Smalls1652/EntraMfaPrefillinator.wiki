# Deploying `AuthUpdateApp` to Azure

This is a visualization of all of the resources that will be created for `AuthUpdateApp` in Azure:

![Visualization of the resources created for AuthUpdateApp in Azure](./_images/AuthUpdateApp_Azure_visualization.jpg)

## Prerequisites

You need to have done the following before deploying `AuthUpdateApp`:

- [[Creating the Entra ID App Registration|Creating the Entra ID App Registration]]

## Deploying through the Azure portal

Click on the button below to deploy the resources to Azure:

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3a%2f%2fraw.githubusercontent.com%2fSmalls1652%2fEntraMfaPrefillinator%2fmain%2finfrastructure%2fauthupdateapp%2fdeploy_authupdate-app.json)

The following properties **need to be set**:

- `Resource Base Name`
    * This is what all of the resources names' will start with.
- `Entra Id App Client Id`
    * This is the **Application (client) ID** of the app registration you created earlier.
- `Entra Id App Tenant Id`
    * This is the **Directory (tenant) ID** of the app registration you created earlier.
- `Entra Id App Client Secret`
    * This is the **client secret** for the app registration you created earlier.

You can modify the other properties to suit your needs.
