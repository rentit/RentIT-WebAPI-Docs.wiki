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

     Public Class Quote  
         Public Property Status As QuoteStatus  
         Public Property Currency As String  
         Public Property Language As String  
         Public Property LengthOfRental As Integer  
         Public Property TimeTaken As Double  
         Public Property Reference As QuoteReference  
         Public Property ClientConfig As ClientConfig  
         Public Property Driver As QuoteDriver  
         Public Property PickUpDate As DateTime  
         Public Property DropOffDate As DateTime  
         Public Property PickUpLocation As Location  
         Public Property DropOffLocation As Location  
         Public Property Rates As List(Of Rate)  
         Public Property ErrorsList As List(Of QuoteError)  
     End Class  

     Public Enum QuoteStatus  
        Unknown = 0  
        Error = 1  
        Success = 2  
     End Enum  

     Public Class ClientConfig  
        Public Property ID As Integer  
        Public Property Name As String  
        Public Property InsuranceMandatory As Boolean  
        Public Property ShowBrand As Boolean  
        Public Property ShowCoupon As Boolean  
        Public Property NewsletterSubscribe As Boolean  
     End Class  

     Public Class QuoteDriver  
        Public Property Age As Integer  
        Public Property CountryCode As String  
        Public Property CountryName As String  
        Public Property ConsumerIP As String  
     End Class

     Public Class Rate  
        Public Property Status As RateStatus  
        Public Property Timestamp As DateTime
        Public Property BookingEngine As String  
        Public Property OneWay As ViaggioALasciare  
        Public Property OutOfHour As Boolean  
        Public Property Reference As QuoteReference  
        Public Property BookUrl As String  
        Public Property XmlUrl As String  
        Public Property ApiUrl As String  
        Public Property TermsUrl As String  
        Public Property TermsUrlHtml As String  
        Public Property PickUpOffice As Office  
        Public Property Vehicle As VehicleClass  
        Public Property TotalRate As TotalRateClass  
        Public Property Supplier As SupplierClass  
        Public Property Offers As List(Of String)  
        Public Property VehicleCharges As List(Of VehicleCharge)  
        Public Property Insurances As List(Of Insurance)  
        Public Property Optionals As List(Of Optional)  
     End Class  

     Public Enum RateStatus  
        Unknown = 0  
        Available = 1  
        OnRequest = 2  
        Unavailable = 3  
     End Enum  

     Public Enum ViaggioALasciare  //OneWay  
        NonApplicabile = 0  //not applicable  
        Incluso = 1  //Included  
        NonIncluso = 2  //Not Included  
        NonDeterminato = 3  //Unknown  
     End Enum  

     Public Class Office  
        Public Property OfficeType As UfficioIndirizzoTipo  
        Public Property OfficeTypeName As String  
        Public Property Name As String  
        Public Property Info As String  
     End Class  

     Public Enum UfficioIndirizzoTipo  //OfficeType
        IndirizzoEsatto = 0  //  Desk in Terminal (if location at airport)  
        RaggiungibileAPiedi = 1  //External office, within walking distance
        RaggiungibileConNavetta = 2  //External office, reacheable by shuttle bus
        ConsegnaSuPrenotazione = 3  //Meet and greet  
        RaggiungibileConNavettaAPagamento = 4  //Office reachable by shuttle bus with fee
     End Enum  







