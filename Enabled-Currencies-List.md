Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_

Endpoint: https://webapi.rent.it/api-ri/Currencies/  
Usage example:  [https://webapi.rent.it/api-ri/Currencies/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f](https://webapi.rent.it/api-ri/Currencies/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f)

Returns **List(of Currency)**  

     Public Class Currency  
        Public Property Code As String  
        Public Property Name As String  
     End Class 