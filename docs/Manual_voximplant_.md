



# Voximplant
  
Module for sending SMS with Voximplant  

*Read this in other languages: [English](Manual_voximplant_.md), [Português](Manual_voximplant_.pr.md), [Español](Manual_voximplant_.es.md)*
  
![banner](imgs/Banner_voximplant_.png)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  


## Description of the commands

### Send SMS
  
Send SMS
|Parameters|Description|example|
| --- | --- | --- |
|Credentials|VoxImplant credentials file|C:/Users/User/credentials.json|
|Origin Number|Origin number|447443332211|
|Destination Number|Destination number|56955555555|
|Message|Message to send|Test Message|
|Optional timeout (seconds)|Maximum wait time for a response from Voximplant, in seconds. Default 60 seconds.|60|
  
