******Note**: You need to specifically be granted access to this API call
## Request Information
>PUT /smartmoney
* apllication/json

### Parameters
releaseRequest Object

Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
smartMoneyCode|long|Y||The Unique 16digit Code

### Sample Request
```
{"smartMoneyCode": 7484687425465478}
```
### Sample Response
```
{
  "smartMoneyCode": 7484687425465478,
  "amount": 655,
  "type": "OrderPaid",
  "description": "Transfer Money to Pizza Place",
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
      "merchantID": null,
      "personID": null,
      "walletID": [
        64562168452
      ],
      "mobileNumber": null
    },
    "location": null
  },
  "status": "Redeemed",
  "currency": "EUR"
}
```
