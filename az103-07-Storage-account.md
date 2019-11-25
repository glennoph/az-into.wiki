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

## Storage Explorer
* list, upload files to storage account
* copy files