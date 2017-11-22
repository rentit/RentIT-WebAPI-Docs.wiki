Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **UserID**  _User ID_
* **AuthToken**  _customer AuthToken (see [[User Authenticate|User-Authenticate]])_

Endpoint: https://webapi.rent.it/api-ri/Drivers/LoadLast/  
Usage example:  <https://webapi.rent.it/api-ri/Drivers/LoadLast/?ClientId=12&APIKey=InsertAPIKeyHere&UserID=0&AuthToken=AuthToken>

Returns **Driver** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>**null** | **Driver Loading Error**  
