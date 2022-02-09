### SCEPman App Registration
Follow [this guide](https://docs.scepman.com/scepman-configuration/azure-app-registration) to register the SCEPman app in Azure. I linked the guide directly, as the documentation and screenshots are well made as is.



### Adding the root certificate to Intune
* Navigate to Intune Endpoint manager and click devices
* Click "configuration profiles" then click "+ Create profile"
* Choose Windows 10 and later for the profile, then choose template for the profile type
* Scroll down and choose "Trusted Certificate"
* Name the profile, then click next
* Choose the VPN root certificate `.cer` file and upload it
  * Set the destination store as Root then click next
* In assignments, add the users and devices the certificate should be added to then click next
* Skip Applicability Rules by clicking next
* Finally, click create

