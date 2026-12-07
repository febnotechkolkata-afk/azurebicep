# azurebicep

##  Understand the 5 Core Building Blocks
Every Bicep file is made up of a few standard sections. You do not need to use all of them in every file, and you can put them in any order.
```
Keyword                                      Purpose                                                  Example
param             Inputs passed into the template at deployment time (makes your code reusable).      param location string = 'centralindia'
var               Reusable internal values or expressions calculated inside the file.                 var storageName = 'st${uniqueString(resourceGroup().id)}'
resource          The actual Azure service you want to create or update.                              resource stg 'Microsoft.Storage/storageAccounts@2023-05-01' = {                                                                                                       ... }
module           A pointer to another .bicep file to keep large projects organized.                   module network './network.bicep' = { ... }
output           Values returned to your terminal after deployment finishes.                          output storageId string = stg.id
```

### Anatomy of a resource Block
The most important part of Bicep is the resource declaration. It always follows this exact pattern:
bicep:
```
resource <symbolicName> '<resourceType>@<apiVersion>' = {
  name: '<actualAzureResourceName>'
  location: '<azureRegion>'
  properties: {
    // Configuration settings specific to that Azure service
  }
}

```

    • Symbolic Name: A nickname used only inside your Bicep file so other resources can reference it (e.g., myStorage).
    • Resource Type & API Version: Tells Azure what service to build (VS Code's autocomplete fills this in for you automatically as you type).
Example (storage.bicep):
```
// 1. Parameters (Inputs)
@description('The Azure region where resources will be deployed.')
param location string = resourceGroup().location

@allowed([
  'Standard_LRS'
  'Standard_GRS'
])
param skuName string = 'Standard_LRS'

// 2. Variables (Internal logic)
var storageAccountName = 'mystorage${uniqueString(resourceGroup().id)}'

// 3. Resources (What gets created)
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: skuName
  }
  kind: 'StorageV2'
  properties: {
    accessTier: 'Hot'
    supportsHttpsTrafficOnly: true
  }
}

// 4. Outputs (What gets returned)
output createdStorageName string = storageAccount.name
output storageEndpoint string = storageAccount.properties.primaryEndpoints.blob

```
# Check for syntax or validation errors (What-If preview)
az deployment group what-if \
  --resource-group myResourceGroup \
  --template-file storage.bicep

# Deploy the resources to Azure
az deployment group create \
  --resource-group myResourceGroup \
  --template-file storage.bicep
  
## To convert an Azure Resource Manager (ARM) JSON template into a Bicep file, run the
az bicep decompile --file mainTemplate.json --outfile deploy.bicep  
az bicep decompile-params --file parameters.json --bicep-file template.bicep    

```
az deployment sub create \
  --subscription "<your-student-subscription-id>" \
  --location <azure-region> \
  --template-file <your-file.bicep> \
  --parameters <your-params-file.json-or-bicepparam>


```
