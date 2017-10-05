Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **{SupplierID}** _ID of the Supplier_

Endpoint: https://webapi.rent.it/api-ri/Quote/SupplierRating/{SupplierID}/  
Usage example:  <https://webapi.rent.it/api-ri/Quote/SupplierRating/293/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&Language=IT>

Returns **RatingAziendaFull** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  
