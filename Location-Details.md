Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **{LocationID}** _ID of the Location (see [[Locations Enabled List|Locations-Enabled-List]])_

Endpoint: https://webapi.rent.it/api-ri/Locations/Details/{LocationID}/  
Usage example:  <https://webapi.rent.it/api-ri/Locations/Details/RI-1/?ClientId=12&APIKey=InsertAPIKeyHere&Language=IT>

Returns **Location** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  
>HttpStatus **200** | **null** if location not found or not enabled for client  
