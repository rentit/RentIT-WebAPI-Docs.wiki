Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **UserID**  _User ID_
* **AuthToken**  _customer AuthToken (see [[User Authenticate|User-Authenticate]])_
* **{BookingEngine}**  _Booking Engine_
* **{BookingID}**  _Booking ID_
* **{BookingCheckCode}**  _Booking Check Code_

Endpoint: https://webapi.rent.it/api-ri/Booking/Load/{BookingEngine}/{BookingID}/{BookingCheckCode}/  
Usage example:  <https://webapi.rent.it/api-ri/Booking/Load/RI/000000000/XXYYZZ/?ClientId=12&APIKey=InsertAPIKeyHere&UserID=0&AuthToken=AuthToken>

Returns **BookingResponse** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **AuthToken Error**  

>Booking.**Reference.HasErrors** = **True** | See Booking.**Reference.ErrorsList** for details
