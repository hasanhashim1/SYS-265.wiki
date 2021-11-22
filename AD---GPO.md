# Creating an OU via powershell:
* It wasn't that hard you just need to type the following commands:
  I used "New-ADOrganizationalUnit -Name "Test OU" -Path "DC=hasan,DC=local""

# Deleting an OU via powershell (and any issues)
*I had one issue, it keeps saying that permission was denied to remove it. 
  I used "Remove-ADOrganizationalUnit -Identity "OU=Accounting,DC=FABRIKAM,DC=COM""

