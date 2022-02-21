* Create a file share as mentioned on [this page](https://github.com/brian-anderson01/Capstone/wiki/Azure-File-Share-Creation) and continue until the Active Directory settings step
* Click "Not Configured", next to Active Directory: at the top of the file shares page
* Now click set up under Active Directory
* Choose "Enable Active Directory authentication" from the steps to complete
* Download and unzip AzFilesHybrid from [here](https://github.com/Azure-Samples/azure-files-samples/releases) on the on-premise DC
* Before running the script make sure that the local user has been added as a Contributor to the Azure storage account
* Now open PowerShell as an admin and run [this script](https://github.com/brian-anderson01/Capstone/blob/main/Docs/AzureFiles.ps1), but replace the placeholder values with your own before running
* 