Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **AuthToken**  _customer AuthToken (see [[MODELS|MODELS]] - see [[User Authenticate|User-Authenticate]])_
* **Driver**  _Driver object (see [[MODELS|MODELS]])_

Endpoint: https://webapi.rent.it/api-ri/Drivers/Create/  
Usage example: <https://webapi.rent.it/api-ri/Drivers/Create/?ClientId=12&APIKey=InsertAPIKeyHere&AuthToken=AuthToken>  
**Driver** require Http POST  

Returns **Integer** new Driver ID  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **Driver Is Nothing**  
>Return **Integer <1** | **Driver create error**  
