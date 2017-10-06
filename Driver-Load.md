Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **UserID**  _User ID_
* **DriverID**  _Driver ID_

Endpoint: https://webapi.rent.it/api-ri/Drivers/Load/  
Usage example:  <https://webapi.rent.it/api-ri/Drivers/Load/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&UserID=0&DriverID=0>

Returns **Driver** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>**null** | **Driver Loading Error**  
