Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Email**  _customer email_
* **ConsumerIP**  _customer IP address_

Endpoint: https://webapi.rent.it/api-ri/Users/SendUserPassword/  
Usage example:  <https://webapi.rent.it/api-ri/Users/SendUserPassword/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&Email=email@domain.com&ConsumerIP=127.0.0.1>

Returns **Boolean**  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
