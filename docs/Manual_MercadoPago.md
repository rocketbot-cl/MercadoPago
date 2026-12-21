<<<<<<< HEAD




# MercadoPago
  
Module for interacting with Mercado Pago from Rocketbot.  

*Read this in other languages: [English](Manual_MercadoPago.md), [Português](Manual_MercadoPago.pr.md), [Español](Manual_MercadoPago.es.md)*
  
![banner](imgs/Banner_MercadoPago.jpg)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  
=======
# MercadoPago
  
Module to work with MercadoPago  

*Read this in other languages: [English](Manual_MercadoPago.md), [Español](Manual_MercadoPago.es.md).*
  
![banner](imgs/Banner_MercadoPago.png)
## How to install this module
  
__Download__ and __install__ the content in 'modules' folder in Rocketbot path  

>>>>>>> origin/qa


## Description of the commands

### Login
  
Input the access token
|Parameters|Description|example|
| --- | --- | --- |
<<<<<<< HEAD
|Access Token|| |
|Optional timeout (seconds)|Timeout for requests to Mercado Pago, in seconds. Default 60 seconds.|60|
=======
|Access Token|MercadoPago access token|token|
>>>>>>> origin/qa

### Search Payments
  
Get the ids of all payments
|Parameters|Description|example|
| --- | --- | --- |
<<<<<<< HEAD
|External Reference ID|| |
|Criteria|| |
|Sort|| |
|Variable|| |
=======
|External Reference ID|External Reference ID of the payment|id|
|Criteria|Search criteria|criteria|
|Sort|Sort by|sort|
|Variable|Variable to store all payment ids|result|
>>>>>>> origin/qa

### Get Payment
  
Get the details of a payment
|Parameters|Description|example|
| --- | --- | --- |
<<<<<<< HEAD
|Payment Id|| |
|Variable|| |
=======
|Payment Id|Payment ID to search|id|
|Variable|Variable to store the payment details|result|
>>>>>>> origin/qa
