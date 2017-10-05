Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **Language**  _used language (see [[Languages List|Languages-List]])_
* **{RateID}**  _Value from QuoteReference.RateID_
* **{RateTS}**  _Value from QuoteReference.RateTS_

Endpoint: https://webapi.rent.it/api-ri/Quote/Load/{RateID}/{RateTS}/  
Usage example:  <https://webapi.rent.it/api-ri/Quote/Load/eaadcff2979452b04a673e4e5a906285/20170914115719/?ClientId=12&APIKey=21313d4f-592c-f9aa-8e55-01e929fdd74f&Language=IT>

Returns **Quote** (see [[MODELS|MODELS]])  

**Errors**  
>HttpStatus **400** | **Authentication Error**  

>Quote.**Status** = **QuoteStatus.Error** | See Quote.**ErrorsList** for details
