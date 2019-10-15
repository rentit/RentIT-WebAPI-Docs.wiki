Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **ConsumerIP**  _customer IP address_
* **AuthData**  _AuthData object (see [[MODELS|MODELS]])_

Endpoint: https://webapi.rent.it/api-ri/Users/LoadUser/  
Usage example:  <https://webapi.rent.it/api-ri/Users/LoadUser/?ClientId=12&APIKey=InsertAPIKeyHere&ConsumerIP=127.0.0.1>  

**AuthData** require Http POST  

Returns **User** object (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **AuthData Error**  
>**Empty Properties** | **User Authentication Error**