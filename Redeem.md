## Request Information
>POST /smartmoney/redeem
* Consumes : apllication/json
* Produces: application/Json

### Parameters
>redeemRequest
* Type:json object
* In:Body
* Schema
>
Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>smartMoneyCode|<sub>long|<sub>Y||<sub>A valid 16digit Smart Money Code that will be redeemed
<sub>location|<sub>Object(location)|<sub>N||<sub>The redeem action should only proceed, if the value entered here (X and Y coordinates) is a valid location within the GeoFence specified in the SmartMoney respective attribute.
<sub>productId|<sub>string|<sub>N||<sub>The redeem action should only proceed if the value entered here matches one of the Product IDs specified in the SmartMoney respective attribute
<sub>fee|<sub>Object(redeemfee)|<sub>N||<sub>The fee object
<sub>targetMerchantVat|<sub>string|<sub>N||<sub>A target Merchant vat (code will be redeemed to the default wallet)
<sub>targetMobile|<sub>string|<sub>N||<sub>A target Personal Mobile No.(Individuals)
<sub>payOutCardToken|<sub>string|<sub>N||<sub>Coupon will be redeemed to this Credit Card
<sub>charges|<sub>string|<sub>N|<sub>BEN|<sub>**BEN:**Redemption charges should be taken out of the Target Wallet. **OUR:**Redemption charges should be taken out of the Redeem Initiator's Wallet

### Sample Request
```
{
  "smartMoneyCode": 5828573445003788,
  "fee": {
    "percent": 350,
    "amount": 0,
    "cap": 2000,
    "minimum": 10,
  },
  "targetMobile": 2164654565,
  "charges": "OUR"
}
```
### Sample Response

```
{
  "smartMoneyCode": 5828573445003788,
  "amount": 1458,
  "type": "OrderPaid",
  "description": "Transfer Money to Burger Place",
  "escrowAgent": null,
  "escrowStatus": "Unlocked",
  "tags": null,
  "validationRules": {
    "validFrom": "2017-01-18T00:00:00",
    "validTo": "2017-01-19T00:00:00",
    "days": [],
    "redeemAllowedTimeFrom": null,
    "redeemAllowedTimeTo": null,
    "merchantCategories": null,
    "forProducts": null,
    "allowedTo": {
      "merchantVat": null,
      "mobileNumber": [
        2164654565
      ]
    },
    "location": null
  },
  "status": "Redeemed",
  "currency": "EUR"
}
```
