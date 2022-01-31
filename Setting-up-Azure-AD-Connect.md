### Prerequisites
* To start off, you are going to need a Windows server with ADDS and DNS roles installed
* Once the server has the required setup, continue on to implement Azure AD Connect
### Implementation
* Making server a DC
  * Open server manager and select promote this server to a domain controller
  * Create a new forest and name it
  * Input a password for the DSRM on the next page then leave the rest default and install
  * The server will reboot, once done log back in
  * Set a static IP address on the server and make sure the DNS is set to the server itself
* Setting up Azure AD Connect
  * Start off by adding the Azure DNS server as a forwarder in DNS Manager
    * Open DNS manager and click on your server
    * Right-click it and choose properties, then forwarders
    * Edit or add the forwarder and put in 168.63.129.16
  * Now open Active Directory Domains and Trusts
    * Right click on the top left where it says Active Directory Domains and Trusts and choose properties
    * Now add the domain name of your Azure AD domain as an alternative UPN suffix
  * Open AD users and computers
    * Create a new user named adadmin and make sure to set the logon domain as your Azure domain when setting the user logon name
    * Add the new user to the Enterprise Admins group and close that out
* Install and configure AD Connect
  * Download the AD connect installer from microsoft
  * Run the msi and it should just install AD Connect and then launch it
  * Agree to the terms
  * Click Use express settings, then login with the Azure Admin account
  * Once logged in with the Azure admin account, login with the local enterprise admin account you just created
  * Now, click next and the configuration will load. Leave the box checked to start syncing when the configuration completes
  * Click install and wait while it configures
  * Now if we go to Azure AD on a web browser and choose Azure AD connect we can see the connection status \
![](https://i.imgur.com/B9zSjB5.png)
  * We can also see local synced users by going to the users page
  * Now to test it is syncing, create a new user on the server and check in Azure to see if it appears  
  * Once you have created the user, run the following in powershell `Start-ADSyncSyncCycle -PolicyType Delta`
  * This will sync any changes that have not already been added to Azure
  * To run a full sync you can run `Start-ADSyncSyncCycle -PolicyType Inital` this isn't neccisarry to do for every sync
  * Once the sync is complete the user should show up in the Azure users page and the user shouild be able to login to the azure portal themselves. If they can then Azure AD Connect is working!