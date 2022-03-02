### Adding the certificate for authentication
* Start by going to Intune endpoint manager and clicking devices then windows and then configuration profiles
* Click create profile at the top and choose windows 10 and later for the platform
* For profile type choose templates and then from the list choose "trusted certificate" then click create
* Name the profile, I named mine VPN cert, then click next
* Import the `.cer` file that you are going to use with the VPN
* For destination store make sure you set it to Root. This is essential. Then click next
* For assignments add any users or devices that are going to be using the VPN and click next
* Applicability rules can be set so that only devices that have a certain OS or update compliance can receive the cert. If you don't want to apply any rule then just click next to skip this step
* Finally, click create
### Creating the VPN profile
* Return to configuration profiles again, similar to above and click add at the top
* Create a new profile and choose Windows 10 and later for the platform
* For the profile type, choose Templates, then chose VPN from the template list
* Name the profile and then click next
* For the scope choose whichever applies to you, in my case I chose Device
* Now for connection type choose from the list according to the type of tunnel you will be using
* Input the IP or name of your VPN server along with a description and set one as default
* 
