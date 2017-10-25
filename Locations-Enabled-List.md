Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_

Endpoint: https://webapi.rent.it/api-ri/Locations/All/  
Usage example:  <https://webapi.rent.it/api-ri/Locations/All/?ClientId=12&APIKey=InsertAPIKeyHere&Language=IT>

Returns **List(of Location)** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  
