Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **UserID**  _User ID_
* **AuthToken**  _customer AuthToken (see [[User Authenticate|User-Authenticate]])_

Endpoint: https://webapi.rent.it/api-ri/Booking/LoadByUser/  
Usage example:  <https://webapi.rent.it/api-ri/Booking/LoadByUser/?ClientId=12&APIKey=InsertAPIKeyHere&UserID=0&AuthToken=AuthToken>  

Returns **List(of BookingResponse)** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **AuthToken Error**  
