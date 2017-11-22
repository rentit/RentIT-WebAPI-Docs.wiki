Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **AuthToken**  _customer AuthToken (see [[User Authenticate|User-Authenticate]])_
* **WSRequest**  _BookingRequest object (see [[MODELS|MODELS]])_


Endpoint: https://webapi.rent.it/api-ri/Booking/Create/  
Usage example: require Http POST  

Returns **BookingResponse** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>HttpStatus **400** | **AuthToken Error**  

>Booking.**Reference.HasErrors** = **True** | See Booking.**Reference.ErrorsList** for details  
