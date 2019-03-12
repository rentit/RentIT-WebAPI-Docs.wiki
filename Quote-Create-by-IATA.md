Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **PickUpIATA** _IATA code of the PickUp Airpoprt_
* **PickUpDate** _PickUp DateTime (using Sortable DateTime Format - eg 2019-11-10T10:00:00)_
* **DropOffIATA** _IATA code  of the DropOff Airpoprt_
* **DropOffDate** _DropOff DateTime (using Sortable DateTime Format - eg 2019-11-14T10:00:00)_
* **DriverCountryCode** _ISOAlpha2 code of the driver's country of residence (see [[Driver Countries List|Driver-Countries-List]])_
* **DriverAge** _Driver's age at the time of the PickUp_
* **Currency** _Used Currency - Default: (see [[Currencies List|Currencies-List]])_
* **RemoteIP** _customer IP address_

Endpoint: https://webapi.rent.it/api-ri/Quote/CreateByIATA/  
Usage example:  <https://webapi.rent.it/api-ri/Quote/CreateByIATA/?ClientId=12&APIKey=InsertAPIKeyHere&Language=IT&CountryID=1&PickUpIATA=BLQ&PickUpDate=2019-11-10T10:00:00&DropOffIATA=BLQ&DropOffDate=2019-11-14T10:00:00&DriverCountryCode=IT&DriverAge=30&Currency=EUR&RemoteIP=127.0.0.1>

Returns **QuoteReference** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  

>QuoteReference.**HasErrors** = **True** | See QuoteReference.**ErrorsList** for details
