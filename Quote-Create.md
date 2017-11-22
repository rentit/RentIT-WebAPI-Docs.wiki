Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **RemoteIP** _customer IP address_
* **CountryID** _ID of the country (see [[Countries Enabled List|Countries-Enabled-List]])_ 
* **PickUpLocationID** _ID of the PickUp Location (see [[Locations Enabled List|Locations-Enabled-List]])_
* **PickUpDate** _PickUp DateTime (using Sortable DateTime Format - eg 2017-11-10T10:00:00)_
* **DropOffLocationID** _ID of the DropOff Location (see [[Locations Enabled For Drop Off List|Locations-Enabled-For-Drop-Off-List]] if different from the PickUp Location)_
* **DropOffDate** _DropOff DateTime (using Sortable DateTime Format - eg 2017-11-14T10:00:00)_
* **DriverCountryCode** _ISOAlpha2 code of the driver's country of residence (see [[Driver Countries List|Driver-Countries-List]])_
* **DriverAge** _Driver's age at the time of the PickUp_
* **Currency** _Used Currency - Default: (see [[Currencies List|Currencies-List]])_
* **UserID** _UserID if available, set to 0 if not available_

Endpoint: https://webapi.rent.it/api-ri/Quote/Create/  
Usage example:  <https://webapi.rent.it/api-ri/Quote/Create/?ClientId=12&APIKey=InsertAPIKeyHere&Language=IT&RemoteIP=127.0.0.1&CountryID=1&PickUpLocationID=RI-4&PickUpDate=2017-11-10T10:00:00&DropOffLocationID=RI-4&DropOffDate=2017-11-14T10:00:00&DriverCountryCode=IT&DriverAge=30&Currency=EUR&UserID=0>

Returns **QuoteReference** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  

>QuoteReference.**HasErrors** = **True** | See QuoteReference.**ErrorsList** for details
