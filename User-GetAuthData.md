Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **ConsumerIP**  _customer IP address_
* **AuthRequest**  _AuthRequest object (see [[MODELS|MODELS]])_

Endpoint: https://webapi.rent.it/api-ri/Users/GetAuthData/  
Usage example: <https://webapi.rent.it/api-ri/Users/GetAuthData/?ClientId=12&APIKey=InsertAPIKeyHere&ConsumerIP=127.0.0.1>  

**AuthRequest** require Http POST  

Returns **AuthData** AuthData object (see [[MODELS|MODELS]])

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **AuthRequest Is Nothing**  
>**Empty Properties** | **User Authentication Error**