     Public Class Currency  
        Public Property Code As String  
        Public Property Name As String  
     End Class 


     Public Class Language
        Public Property Code As String  
        Public Property Name As String  
        Public Property Culture As String  
     End Class  


     Public Class PhoneCode  
        Public Property ISOAlpha2 As String  
        Public Property Name As String  
        Public Property PhoneCode As String  
     End Class  


     Public Class Country  
        Public Property ISOAlpha2 As String  
        Public Property Name As String  
        Public Property ID As Integer  
        Public Property OriginalName As String  
        Public Property IsUECountry As Boolean  
        Public Property LocationCount As Integer  
     End Class   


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
        Unknown = 0  
        Airport = 1  
        RailwayStation = 2  
        Port = 3  
        City = 4  
     End Enum  


     Public Class GeoCoordinatesClass  
        Public Property Latitude As Double  
        Public Property Longitude As Double  
     End Class  


     Public Class QuoteReference  
        Public Property RateID As String  
        Public Property RateTS As String  
        Public Property RequestID As String  
        Public Property HasErrors As Boolean  
        Public Property ErrorsList As List(Of QuoteError)  
     End Class  


     Public Class QuoteError  
         Public Property Code As Integer  
         Public Property Message As String  
     End Class  

