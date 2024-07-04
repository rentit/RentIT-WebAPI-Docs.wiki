### Version 01.02.29 - 2024/07/04
[[Models|Models]] Add property `CustomerPortal` to `BookingAdditionalInfo`

### Version 01.02.28 - 2024/03/29
[[Models|Models]] Add property `CustomerEmail` to `BookingAdditionalInfo`

### Version 01.02.27 - 2023/11/03
[[Models|Models]] Add property `CreationDateUtc` to `QuoteReference`  
[[Models|Models]] Add property `Electric` to `VehicleClass`  
[[Models|Models]] Add property `ModelGuaranteed` to `VehicleClass`  
[[Models|Models]] Add property `TwoCreditCardRequired` to `VehicleClass`

### Version 01.02.26 - 2023/10/23
[[Models|Models]] Add property `CancelPolicy` to `Rate` + new enum `CancelPolicyType`

### Version 01.02.25 - 2023/09/20
[[Models|Models]] Add property `Code` to `Location`

### Version 01.02.24 - 2023/08/07
[[Models|Models]] Add property `ZeroExcess` to `TotalRateClass`

### Version 01.02.23 - 2023/05/31
[[Models|Models]] Add enum `SeniorDriverPolicy`  
[[Models|Models]] Add property `OneWayCurrency` to `Rate`  
[[Models|Models]] Add property `OneWayAmount` to `Rate`  
[[Models|Models]] Add property `YoungDriverCurrency` to `Rate`  
[[Models|Models]] Add property `YoungDriverAmount` to `Rate`  
[[Models|Models]] Add property `SeniorDriverPolicy` to `Rate`  
[[Models|Models]] Add property `SeniorDriverCurrency` to `Rate`  
[[Models|Models]] Add property `SeniorDriverAmount` to `Rate`  
[[Models|Models]] Add property `OutOfHourCurrency` to `Rate`  
[[Models|Models]] Add property `OutOfHourAmount` to `Rate`  
[[Models|Models]] Add property `OutOfHourIncludedInRate` to `Rate`  
[[Models|Models]] Add property `VendorCarType` to `VehicleClass`

### Version 01.02.22 - 2022/02/11
[[Models|Models]] Add value `Carnect` to `PaymentGateway`

### Version 01.02.21 - 2022/01/14
[[Models|Models]] Add enum `YoungDriverPolicy`  
[[Models|Models]] Add property `YoungDriverPolicy` to `Rate`

### Version 01.02.20 - 2021/07/05
[[Models|Models]] Add enum `VehicleKind`  
[[Models|Models]] Add property `VehicleCategory` to `Quote`  
[[Models|Models]] Add property `VehicleKind ` to `BookingList`

### Version 01.02.19 - 2021/02/05
[[Models|Models]] Add property `SellerName` to `Insurance`  

### Version 01.02.18 - 2021/01/26
[[Supplier Rating|Supplier-Rating]] Changed Endpoint (/SupplierRating/ become /CompanyRating/)  
[[Supplier Rating|Supplier-Rating]] Changed objet type to `Company`  
[[Models|Models]]  Add class `Company`  
[[Models|Models]]  Add class `Answer`  
[[Models|Models]]  Removed class `RatingAziendaFull`  
[[Models|Models]]  Removed class `QuestionResponse`  

### Version 01.02.17 - 2020/06/25
[[Models|Models]] Add property `CheckInAvailable` to `SupplierClass`  
[[Models|Models]] Add property `CheckInUrl` to `SupplierClass`  

### Version 01.02.16 - 2020/05/08
[[Models|Models]] Add property `MapUrl` to `Location`  

### Version 01.02.15- 2020/04/01
[[Models|Models]] Add property `AxervePaymentURL` to `BookingResponse`  
[[Models|Models]] Add enum `PaymentGateway`
[[Models|Models]] Add property `PaymentGatewayPreferred` to `ClientConfig`  

### Version 01.02.14 - 2020/02/26
[[Models|Models]] Add property `StripePaymentURL` to `BookingResponse`  

### Version 01.02.13 - 2019/10/31
[[Models|Models]] Add property `OutOfHour` to `BookingAdditionalInfo`  

### Version 01.02.12 - 2019/10/15
[[Models|Models]] Add property `OriginalStatus` to `BookingAdditionalInfo`  
[[Models|Models]] Add property `SystemCreditCardCharge` to `BookingAdditionalInfo`  
[[Models|Models]] Add property `Invoices` to `BookingAdditionalInfo`  
[[Models|Models]] Add property `InsuranceCertificateUrl` to `BookingAdditionalInfo`  
[[Models|Models]] Add class `Invoice`  

### Version 01.02.11 - 2019/10/15
[[User UpdateUser|User-UpdateUser]] Added method, replaces **User Update [DEPRECATED]**   

### Version 01.02.10 - 2019/10/15
[[User LoadUser|User-LoadUser]] Added method, replaces **User Load [DEPRECATED]**   

### Version 01.02.09 - 2019/08/09
[[User GetAuthData|User-GetAuthData]] Added method, replaces **User Authenticate [DEPRECATED]**   

### Version 01.02.08 - 2019/08/08
[[Models|Models]] Add property `AuthData` to `User`  

### Version 01.02.07 - 2019/08/07
[[Models|Models]] Add class `AuthRequest`  
[[Models|Models]] Add class `AuthData`  

### Version 01.02.06 - 2019/08/01
[[Models|Models]] Add property `EmailPEC` to `User`  
[[Models|Models]] Add property `SDIAccountCode` to `User`  

### Version 01.02.05 - 2019/03/20
[[Models|Models]] Add properties `Phone` to `Office`  
[[Models|Models]] Add properties `Mobile` to `Office`  
[[Models|Models]] Add properties `Email` to `Office`  
[[Models|Models]] Add properties `AtAirport` to `Office`  

### Version 01.02.04 - 2019/03/12
[[Quote Create By IATA|Quote-Create-by-IATA]] Added feature  

### Version 01.02.03 - 2018/08/28
Feature `Driver Create (using UserID)` is not longer available  

### Version 01.02.02 - 2018/08/03
[[User Email Exist|User-Email-Exist]] Added feature 

### Version 01.02.01 - 2018/07/30
[[Models|Models]] Add class `PaymentType`  
[[Models|Models]] Add enum `PaymentTypeGroup`  
[[Models|Models]] Add property `AcceptedPaymentType` to `SupplierClass`  
Starting today every **Quote** return a list of PaymentType in `Supplier.AcceptedPaymentType`

