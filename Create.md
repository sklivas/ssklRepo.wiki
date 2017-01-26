**Note**: You need to specifically be granted access to this API call
## Request Information
>POST /smartmoney
* Consumes : apllication/json
* Produces: Application/Json

### Parameters
> createRequest 
* json object
* In:Body
* Schema

Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
type | String | N | Prepaid | <sub>* Prepaid : The Smart Money will be paid on Create<br/> * PostPaid : The Smart Money will be paid on Redemption (Only Merchants that have a specific role will be able to create * SmartMoney codes that allow their wallet to be debited on Redeem.)* OrderPaid:  An OrderCode is created and SmartMoney codes will be activated when paid.</sub>
smartMoney| Collection(CreateSmartMoney)| Y |  | Collection of CreateSmartMoney Objects
debitWalletId| long| N | default Wallet will be debited| A valid WalledID of the Authenticated merchant or Reseller. If not specified, the default Wallet will be debited for creating the SmartMoney codes
currency | string| N | The Merchant's default currency code. | The 3digit ISO code for currency.

## Response Information
* createResponse json object

###Sample Request
```
{
  "type": "OrderPaid",
  "smartMoney": [
    {
      "amount": 1458,
      "quantity": 1,
      "description": "Transfer Money to Burger Place",
      "validationRules": {
        "validFrom": "2017-01-18",
        "validTo": "2017-01-19",
        "days": [],
        "allowedTo": {
          "walletID": [
            2164654565
          ]
        },
      }
    },
    {
      "amount": 655,
      "quantity": 1,
      "description": "Transfer Money to Pizza Place",
      "validationRules": {
        "validFrom": "2017-01-18",
        "validTo": "2017-01-19",
        "days": [],
        "allowedTo": {
          "walletID": [
            64562168452
          ]
        },
      }
    }
  ]
}
```

###Sample Response
```
{
  "smartMoney": [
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
          "merchantID": null,
          "personID": null,
          "walletID": [
            2164654565
          ],
          "mobileNumber": null
        },
        "location": null
      },
      "status": "AwaitingPayment",
      "currency": "EUR"
    },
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
      "status": "AwaitingPayment",
      "currency": "EUR"
    }
  ],
  "orderCode": 6828383415,
  "requestId": "5828573445"
}
```