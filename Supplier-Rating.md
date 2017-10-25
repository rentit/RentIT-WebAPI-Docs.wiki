Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **{SupplierID}** _ID of the Supplier_

Endpoint: https://webapi.rent.it/api-ri/Quote/SupplierRating/{SupplierID}/  
Usage example:  <https://webapi.rent.it/api-ri/Quote/SupplierRating/293/?ClientId=12&APIKey=InsertAPIKeyHere&Language=IT>

Returns **RatingAziendaFull** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  
