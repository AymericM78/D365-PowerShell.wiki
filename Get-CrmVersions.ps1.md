## [Get-CrmVersions.ps1 : click HERE to download the script](https://github.com/AymericM78/D365-PowerShell/blob/master/Get-CrmVersions.ps1)

## Purpose
* Provide a consolidated view on D365 / CDS instances and solutions versions
* Export selected lines to CSV format for Excel.

## Requirements
* User account with admin role on D365/CDS instances
* PowerShell version 4.0 or later
* .NET Framework 4.6.2

## Usage 

### Parameters
Provide the following script parameters before execution: 
* **login** : Specifies the user's identification name associated with the credentials (like '_admin@contoso.com_')
* **password** : Specifies the password for the user name associated with the credentials (like '_IwillNotGiveMyPasswordInPlainTextOnAPublicWebSite_')
* **region** : Deployment Region where your instances are located (_NorthAmerica, EMEA, APAC, SouthAmerica, Oceania, JPN, CAN, IND, and NorthAmerica2_)
* **authType** : Authentication type to connect to Dynamics 365 instance 
   - AD and IFD are permitted for Customer Engagement on-premises instances only.
   - OAuth is permitted for Customer Engagement and on-premises instances.
   - Office365 is permitted for Customer Engagement instances only.

### Execution
Run the script with PowerShell, PowerShell ISE or Visual Studio Code

### Instances selection
Choose which instances you want to compare and click OK: 
![](https://github.com/AymericM78/D365-PowerShell/blob/master/img/Get-CrmVersions%20-%20Instances%20selection.png)

### Solutions selection
You can search by typing some keywords in the header field.
Or you can add some advanded criterias to get more accurate results.
![](https://github.com/AymericM78/D365-PowerShell/blob/master/img/Get-CrmVersions%20-%20Solutions%20selection.png)

You can export solutions information by selecting them, then click OK.

### Excel export
Solutions information are stored in clipboard.
You can paste it to Excel and apply columns transformation with semi-colon separator.
![](https://github.com/AymericM78/D365-PowerShell/blob/master/img/Get-CrmVersions%20-%20Excel.png)
