# Creating an OU via Powershell:
* It wasn't that hard you just need to type the following commands:
  I used "New-ADOrganizationalUnit -Name "Test OU" -Path "DC=hasan,DC=local""

# Deleting an OU via PowerShell (and any issues):
*I had one issue, it keeps saying that permission was denied to remove it. 
  I used "Remove-ADOrganizationalUnit -Identity "OU=Accounting,DC=FABRIKAM,DC=COM""

# Moving Items to a new OU (via PowerShell or GUI):
* Move-ADObject is what I use. OU protection must not be applied to the target OU.  To remove it, use the following command:
"Move-ADObject -Identity "OU=Test OU,DC=hasan,DC=local" -TargetPath "OU=sofware,DC=hasan,DC=local""

# Searching the Event Log using Powershell
Here I used the GPResult /H command to view a full report about it. When calling /H, specify the filename and location where the file should be saved.
The command I used is "GPRESULT /H GPReport.html"
