Welcome to the siddi wiki!

# Power Shell Commands
 
1. **$PSVersionTable.PSVersion**     -- [To check the version with Major ,Minor ,Patch Release information]

1. **Install-Module -Name Az -AllowClobber**  

1. **Install-Module -Name Az -AllowClobber -Force** 

1. **Get-InstalledModule -Name Az -AllVersions | Select-Object -Property Name, Version**  -- [Every Version of the AZ modules installed] 

1. **Connect-AzAccount**

1. **Get-AzSubscription**

1. **$context =  Get-AzSubscription -SubscriptionId 4cc993b2-e6f2-4129-81e1-7b84cf05044b**