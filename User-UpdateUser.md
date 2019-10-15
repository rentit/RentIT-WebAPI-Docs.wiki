Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **ConsumerIP**  _customer IP address_
* **RemoteUser**  _User object (see [[MODELS|MODELS]])_

Endpoint: https://webapi.rent.it/api-ri/Users/UpdateUser/  
Usage example:  <https://webapi.rent.it/api-ri/Users/UpdateUser/?ClientId=12&APIKey=InsertAPIKeyHere&ConsumerIP=127.0.0.1>  

**RemoteUser** require Http POST - **AuthData property is mandatory**  

Returns **Integer** rows affected  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **User Is Nothing**  
>HttpStatus **400** | **AuthData Error**  
>Return **Integer <1** | **User update error**  
