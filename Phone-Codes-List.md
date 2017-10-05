Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_

Endpoint: https://webapi.rent.it/api-ri/PhoneCodes/  
Usage example:  <https://webapi.rent.it/api-ri/PhoneCodes/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&Language=IT>

Returns **List(of PhoneCode)**  

     Public Class PhoneCode  
        Public Property ISOAlpha2 As String  
        Public Property Name As String  
        Public Property PhoneCode As String  
     End Class  

**Errors**  
>HttpStatus **400** | **Authentication Error**  
