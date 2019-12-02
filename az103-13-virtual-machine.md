# create vm
* Windows server or linux
* subscription & resource group
* region
* image (os)
* size small/medium/... premium disk vcpu#
* username/pw/confirm
* inbound ports rdp
* additional disk (option)
* network 
* ports rdp,http,https
* diagnostics
* shutdown
* backups
* tagging (costs)
## connect to vm
* click on connect link (rdp, ssh for linux)
## vm availability
* fault domains 
* update domains (sched os updates)
* availability zones (by region) - different buildings
* not load balancing
## vm monitoring
* diagnostic settings (cpu,disk,memory,network)
* metrics (graphical)
## vm scale set (vmss)
* vmss name
* os image
* subscription/location
* instances
* autoscale (min/max vm) - applicaton.gateway/loadbalancer

# create vm via powershell
* new az rg 

`New-AzResourceGroup -Name nameforrg -Location Centralus`
* new az vm

```
New-AzVM -ResourceGroupName nameforrg -Name namevm -Location Centralus 
         -VirtualNetworkName vmname -SubnetName default -SecurtityGroupName newnsg
         -PublicIpAddressName myipaddr -OpenPorts "80,443,3389"
```
system will prompt for: 
* username
* pw
defaults: small system, windows 

# start/stop vm in powershell
* start: `Start-AzVM -ResourceGroupName namerg -Name namevm` 
* stop:  `Stop-AzVM -ResourceGroupName namerg -Name namevm`

# Lab

https://handsonlabs.microsoft.com/handsonlabs/SelfPacedLabs#keywords=Virtual%20Machine&page=1&sort=Newest

* Azure Virtual Machine and Compute