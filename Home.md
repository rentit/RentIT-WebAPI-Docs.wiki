## Welcome to the RentIT-WebAPI-Docs wiki.  
### See [[What's New|What's-New]] for updates recap  

Revision: **01.02.23**  
Date: **2023-05-31**  
Author: **Antonello Franzil**  

The Web API allows to have the information for availability and reservation in a flexible and interoperable format.

With these features it is easy to integrate the data supplied by Rent.it on your own website, in order to personalize them with your personal look and feel and always under your own URL.

For every connection you need a ClientId and APIKey, provided by our IT team.  

PLEASE NOTE: countries and locations showed in the Web API are those enabled for the partner website and not the global of the Rent.it system.

### **Caution! Please serialize all DateTimes as UTC dates (e.g. serialize birthdate as 1985-06-18T00:00:00Z)**

In case of errors the description of the errors will be returned as Http Response Exception.

The features currently included on the system are the following:  

> General
* [[Currencies List|Currencies-List]]
* [[Languages List|Languages-List]]
* [[Driver Countries List|Driver-Countries-List]]
* [[Phone Codes List|Phone-Codes-List]]
* [[Web API Info|Web-API-Info]]

> Locations
* [[Countries Enabled List|Countries-Enabled-List]]
* [[Locations Enabled List|Locations-Enabled-List]]
* [[Locations Enabled By Country List|Locations-Enabled-By-Country-List]]
* [[Locations Enabled By IATA List|Locations-Enabled-By-IATA-List]]
* [[Locations Enabled For Drop Off List|Locations-Enabled-For-Drop-Off-List]]
* [[Location Details|Location-Details]]

> Quotes
* [[Quote Create And Load|Quote-Create-And-Load]]
* [[Quote Create|Quote-Create]]
* [[Quote Create By IATA|Quote-Create-by-IATA]]
* [[Quote Load|Quote-Load]]
* [[Quote Load Single Rate|Quote-Load-Single-Rate]]
* [[Quote Check|Quote-Check]]
* [[Supplier Rating|Supplier-Rating]]

> Users and Drivers
* **[[User GetAuthData|User-GetAuthData]] (replaces User Authenticate DEPRECATED**)
* **[[User LoadUser|User-LoadUser]] (replaces User Load DEPRECATED**)
* [[User Send Password|User-Send-Password]]
* [[User Email Exist|User-Email-Exist]]
* [[User Create|User-Create]]
* **[[User UpdateUser|User-UpdateUser]] (replaces User Update DEPRECATED**)
* [[Driver Load Last|Driver-Load-Last]]
* [[Driver Load by User|Driver-Load-by-User]]
* [[Driver Load|Driver-Load]]
* [[Driver Create|Driver-Create]]

> Bookings
* [[Booking Create|Booking-Create]]
* [[Booking Load|Booking-Load]]
* [[Booking Load By User|Booking-Load-By-User]]
* [[Booking List By User|Booking-List-By-User]]
* [[Booking Status|Booking-Status]]
* [[Booking Cancel|Booking-Cancel]]
