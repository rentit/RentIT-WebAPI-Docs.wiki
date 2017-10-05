Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **{CountryID}**  _ID of the country (see [[Countries Enabled List|Countries-Enabled-List]])_

Endpoint: https://webapi.rent.it/api-ri/Locations/Country/{CountryID}/  
Usage example:  <https://webapi.rent.it/api-ri/Locations/Country/1/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&Language=IT>

Returns **List(of Location)** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  
