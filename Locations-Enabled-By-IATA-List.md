Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **{IATA}**  _IATA code of the airport_

Endpoint: https://webapi.rent.it/api-ri/Locations/IATA/{IATA}/  
Usage example:  <https://webapi.rent.it/api-ri/Locations/IATA/MXP/?ClientId=12&APIKey=InsertAPIKeyHere&Language=IT>

Returns **List(of Location)** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  