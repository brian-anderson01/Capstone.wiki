### Overview
The main purpose of this sprint is to get a new local AD server integrated into my existing Azure AD. Once that is done I need to test and make sure they are syncing up and working as expected. I will then look into using AD authentication with Azure file shares.
### Objectives
* Switch from Azure AD DS to a local domain controller
* Setup Azure AD connect on the local server
* Integrate Azure files into the server
* Get AD authentication working with Azure file shares via local AD/Azure hybrid setup
### Tasks
* The following are the tasks to be completed during Sprint 1. These tasks can also be found on the [Kanban Board](https://github.com/brian-anderson01/Capstone/projects/4).
- [x] Create a new local Windows Server VM
- [x] Connect server to Azure AD
- [x] Setup Azure AD connect to sync the local server with Azure AD
- [x] Confirm that Azure AD Connect is syncing properly
- [x] Configure AD so that any new computers that join the domain automatically hybrid join
- [x] Research and implement a way to automatically enroll new devices into Intune
- [ ] Create new Azure file share(s)
- [ ] Integrate Azure files with the server
- [ ] Configure the Azure file share to use AD authentication
- [ ] Get the AD authentication working for Azure file shares, using the hybrid AD DS setup
- [ ] Test the authentication and confirm it is working