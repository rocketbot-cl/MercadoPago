



# MercadoPago
  
Module for interacting with Mercado Pago from Rocketbot.  

*Read this in other languages: [English](Manual_MercadoPago.md), [Português](Manual_MercadoPago.pr.md), [Español](Manual_MercadoPago.es.md)*
  
![banner](imgs/Banner_MercadoPago.jpg)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  


## Description of the commands

### Login
  
Input the access token
|Parameters|Description|example|
| --- | --- | --- |
|Access Token|| |
|Optional timeout (seconds)|Maximum time to establish a connection with Mercado Pago, in seconds. Default 30 seconds.|30|

### Search Payments
  
Get the ids of all payments
|Parameters|Description|example|
| --- | --- | --- |
|External Reference ID|| |
|Criteria|| |
|Sort|| |
|Variable|| |

### Get Payment
  
Get the details of a payment
|Parameters|Description|example|
| --- | --- | --- |
|Payment Id|| |
|Variable|| |
