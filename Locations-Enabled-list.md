Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_

Endpoint: https://webapi.rent.it/api-ri/Locations/All/  
Usage example:  <https://webapi.rent.it/api-ri/Locations/All/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&Language=IT>

Returns **List(of Location)**  

     Public Class Location  
        Public Property ID As String  
        Public Property Name As String  
        Public Property City As String  
        Public Property IATA As String  
        Public Property Country As New Country  
        Public Property Type As New LocationType  
        Public Property GeoCoordinates As New GeoCoordinatesClass  
     End Class  
     
     Public Class LocationType  
        Public Property Code As LocationCode  
        Public Property Name As String  
        Public Property SortOrder As Integer  
     End Class  
     Public Enum LocationCode  
        Unknown = 0 | Airport = 1 | RailwayStation = 2 | Port = 3 | City = 4  
     End Enum  
     
     Public Class GeoCoordinatesClass  
        Public Property Latitude As Double  
        Public Property Longitude As Double  
     End Class  
     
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
