# THIS METHOD IS DEPRECATED - PLEASE USE [[User UpdateUser|User-UpdateUser]]


>Required parameter  
>* **ClientId**  _identification code assigned to the partner_
>* **APIKey**  _public key assigned to the partner_
>* **ConsumerIP**  _customer IP address_
>* **AuthToken**  _customer AuthToken (see [[User Authenticate|User-Authenticate]])_
>* **User**  _User object (see [[MODELS|MODELS]])_

>Endpoint: https://webapi.rent.it/api-ri/Users/Update/  
>Usage example: <https://webapi.rent.it/api-ri/Update/Create/?ClientId=12&APIKey=InsertAPIKeyHere&ConsumerIP=127.0.0.1&AuthToken=AuthToken>  
>**User** require Http POST  

>Returns **Integer** rows affected  

>**Errors**  
>>HttpStatus **400** | **Client Authentication Error**  
>>HttpStatus **400** | **User Is Nothing**  
>>Return **Integer <1** | **User update error**  
