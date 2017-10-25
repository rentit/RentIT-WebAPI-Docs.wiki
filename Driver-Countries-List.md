Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_

Endpoint: https://webapi.rent.it/api-ri/DriverCountries/  
Usage example:  <https://webapi.rent.it/api-ri/DriverCountries/?ClientId=12&APIKey=InsertAPIKeyHere&Language=IT>

Returns **List(of Country)**  

     Public Class Country  
        Public Property ISOAlpha2 As String  
        Public Property Name As String  
        Public Property ID As Integer  
        Public Property OriginalName As String  
        Public Property IsUECountry As Boolean  
        Public Property LocationCount As Integer  
     End Class  

**Errors**  
>HttpStatus **400** | **Authentication Error**  
