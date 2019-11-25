# create storage account
* subscription/resource group
* name 
* location
* performance: stand (hd) prem (ssd)
* kind: storagev2, blob (can be public)
* replication
* access tier cool (access delay), hot (immed avail)
* security access (ssl)
* **Virtual Networks**: all (publicly access), selected networks (spec vnet, secure)
## Access keys
storage account has 2 access keys.  1) to use now 2) backup in case need to regen first key
* access keys allow full access
## Shared Access Signature - SAS
specify allowed permissions, uses access key
* if regen key then sas is not good
# Lab
https://www.microsoft.com/handsonlabs/selfpacedlabs/details/SP-AZ100002

https://github.com/MicrosoftLearning/AZ-103-MicrosoftAzureAdministrator/blob/master/Instructions/Labs/03%20-%20Implement%20and%20Manage%20Storage%20(az-100-02).md

## Storage Explorer
* list, upload files to storage account
* copy files