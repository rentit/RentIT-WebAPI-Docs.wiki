# THIS METHOD IS DEPRECATED - PLEASE USE [[User LoadUser|User-LoadUser]]


>Required parameter  
>* **ClientId**  _identification code assigned to the partner_
>* **APIKey**  _public key assigned to the partner_
>* **Email**  _customer email_
>* **AuthToken**  _customer AuthToken (see [[User Authenticate|User-Authenticate]])_
>* **ConsumerIP**  _customer IP address_

>Endpoint: https://webapi.rent.it/api-ri/Users/Load/  
>Usage example:  <https://webapi.rent.it/api-ri/Users/Load/?ClientId=12&APIKey=InsertAPIKeyHere&Email=email@domain.com&AuthToken=AuthToken&ConsumerIP=127.0.0.1>

>Returns **User** (see [[MODELS|MODELS]])  

>**Errors**  
>>HttpStatus **400** | **Client Authentication Error**  
>>**null** | **User Authentication Error**