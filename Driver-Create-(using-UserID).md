Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **ConsumerIP**  _customer IP address_
* **Driver**  _Driver object (see [[MODELS|MODELS]])_

Endpoint: https://webapi.rent.it/api-ri/Drivers/CreateByID/  
Usage example: <https://webapi.rent.it/api-ri/Drivers/CreateByID/?ClientId=12&APIKey=InsertAPIKeyHere&ConsumerIP=127.0.0.1>  
**Driver** require Http POST  

Returns **Integer** new Driver ID  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **Driver Is Nothing**  
>HttpStatus **400** | **UserID Error**  
>Return **Integer <1** | **Driver create error**  
