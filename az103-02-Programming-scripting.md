# Azure Portal
* gui - https://portal.azure.com
# Scripting
* azure cloud shell for pwsh or bash
* need to know both pwsh & bash
## Powershell core
[azure powershell ref](https://docs.microsoft.com/en-us/powershell/azure/)
### pwsh naming pattern for vm
```
Get-AzVM
New-AzVM
Remove-AzVM
```
## Bash/cli
[azure cli reference](https://docs.microsoft.com/en-us/cli/azure/)
### cli naming pattern for vm
```
az vm list
az vm create
az vm delete
```
# json 
* templating 

## Uses/why
* automation
* commit scripts to git
* scripts are doc

# powershell core & az
* pwsh core is cross platform
* Install Module Az w/update and version upgrade:

`Install-Module -Name Az -AllowClobber -Force`

# Assignment - todo
1. install powershell core - `https://github.com/PowerShell/PowerShell/releases`  v6.2
2. install az module - `Install-Module -Name Az -AllowClobber -Force`
3. connect to az account - `Connect-AzAccount`  & use browser 

## portal navigation
* [ms-azure-lab](https://www.microsoft.com/handsonlabs/selfpacedlabs/details/SP-AZ100000)
