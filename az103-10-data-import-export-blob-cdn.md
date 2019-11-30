# Move large files
via import/export job to ship data via data box of disks
## create job
* type: import or export; specify subscription; specify resource group
* data:  (v1 storage account(s), nb v2 not supported)
* shipping info: carrier (fedex, ...), return address
* config return shipping data:  

## journal file
prepare, upload journal file 

# blob storage
specify subscription, resource group
* location 
* standard storage only
* security
## container
* can access blobs in blob storage via container(s)
* store files in container and access the files

# CDN content delivery network
## cdn profile
* name, subsc, resource group, price tier
* products: ms, akamai, verizon
### pricing tier - standard microsoft
### cdn endpoint
* can link storage account to endpoint
* can have multiple endpoints
* endpoint is not tied to a specific location
endpoint is public url that points to origin location (hostname)

