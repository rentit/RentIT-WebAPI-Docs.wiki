Check if a Quote is still valid. **The TTL is about 30 minutes**.

Required parameter  
* **ClientId**  _identification code assigned to the partner_
* **APIKey**  _public key assigned to the partner_
* **{RateID}**  _Value from QuoteReference.RateID_
* **{RateTS}**  _Value from QuoteReference.RateTS_

Endpoint: https://webapi.rent.it/api-ri/Quote/Check/{RateID}/{RateTS}/  
Usage example:  <https://webapi.rent.it/api-ri/Quote/Check/eaadcff2979452b04a673e4e5a906285/20170914115719/?ClientId=12&APIKey=InsertAPIKeyHere>

Returns **Boolean**

**Errors**  
>HttpStatus **400** | **Authentication Error**  
