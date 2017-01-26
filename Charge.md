**Note**: You need to specifically be granted access to this API call
## Request Information
>POST /smartmoney/charge
* Consumes : apllication/json
* Produces: application/Json

### Parameters
> chargeRequest 
* json object
* In:Body
* Schema
>
Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>orderCode|<sub>long|<sub>Y||<sub>The return orderCode parameter of /create smartMoney api request method
<sub>cardToken|<sub>string|<sub>Y||<sub>The credit card token from TokenizeCard payment api method

