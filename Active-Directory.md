**Computer Used**
* DC01

**Steps on DC01**
* Invoke powershell by typing in powershell
* Install domain services by typing: Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
* Install and make forest by typing: Install-ADDSForest -DomainName [Insert domain name]

**Steps on MGMT01**
* Join it to yourname.local by making DNS the AD IP address

**Creation of Domain Admin User**

AdminForUs
Standard Login Password (Same as Champuser)



