Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **UserID**  _User ID_
* **AuthToken**  _customer AuthToken (see [[User Authenticate|User-Authenticate]])_
* **DriverID**  _Driver ID_

Endpoint: https://webapi.rent.it/api-ri/Drivers/Load/  
Usage example:  <https://webapi.rent.it/api-ri/Drivers/Load/?ClientId=12&APIKey=InsertAPIKeyHere&UserID=0&AuthToken=AuthToken&DriverID=0>

Returns **Driver** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>**null** | **Driver Loading Error**  
