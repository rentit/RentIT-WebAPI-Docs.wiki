Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **UserID**  _User ID_
* **AuthToken**  _customer AuthToken (see [[User GetAuthData|User-GetAuthData]])_
* **ConsumerIP**  _Consumer IP_
* **{BookingEngine}**  _Booking Engine_
* **{BookingID}**  _Booking ID_
* **{BookingCheckCode}**  _Booking Check Code_

Endpoint: https://webapi.rent.it/api-ri/Booking/Cancel/{BookingEngine}/{BookingID}/{BookingCheckCode}/  
Usage example - require Http DELETE:  <https://webapi.rent.it/api-ri/Booking/Cancel/XX/000000000/XXYYZZ/?ClientId=12&APIKey=InsertAPIKeyHere&ConsumerIP=0.0.0.0&UserID=0&AuthToken=AuthToken>

Returns **List(Of Message)** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **AuthToken Error**  
