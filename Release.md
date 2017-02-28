**Note**: You need to specifically be granted access to this API call
## Request Information
>PUT /smartmoney/{smartmoneycode}
* apllication/json

### Parameters
> smartmoneycode
* in: path
* type : string
* required
* The Unique 16digit Code 

## Responses
>200 OK
* (object) smartMoney

>400
* error Message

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
  "status": "Released",
  "currency": "EUR"
}
```
