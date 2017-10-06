Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Email**  _customer email_
* **Password**  _customer password_
* **ConsumerIP**  _customer IP address_

Endpoint: https://webapi.rent.it/api-ri/Users/Authenticate/  
Usage example:  <https://webapi.rent.it/api-ri/Users/Authenticate/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&Email=email@domain.com&Password=password&ConsumerIP=127.0.0.1>

Returns **String** AuthToken  

**Errors**  
>HttpStatus **400** | **Client Authentication Error**  
>**Empty String** | **User Authentication Error**