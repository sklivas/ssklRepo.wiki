## Request Information
>POST /smartmoney/redeem
* apllication/json

### Parameters
* redeemRequest json object

Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
smartMoneyCode|long|Y||A valid 16digit Smart Money Code that will be redeemed
location|Object(GeoFence)|N||he redeem action should only proceed, if the value entered here (X and Y coordinates) is a valid location within the GeoFence specified in the SmartMoney respective attribute.
productId|string|N||The redeem action should only proceed if the value entered here matches one of the Product IDs specified in the SmartMoney respective attribute
fee|Object(redeemfee)|N||The fee object
targetPersonId|string(GUID)|N||A target Person ID(GUID) (code will be redeemed to the default Personal wallet)
targetWalletId|long|N||A target Merchant Or Personal Wallet ID
targetMerchantId|string(GUID)|A target Merchant ID (GUID) (code will be redeemed to the default wallet)
charges|string|N|BEN|**BEN:**Redemption charges should be taken out of the Target Wallet. **OUR:**Redemption charges should be taken out of the Redeem Initiator's Wallet
chargesSourceWalletId|long|N||If the Charges attribute is set to OUR, this attribute specifies the Merchant's Walled ID that the amount should be debited from. If not set, the fee amount should be debited from the Merchant's default Wallet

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
  "targetWalletID": 2164654565,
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
      "merchantID": null,
      "personID": null,
      "walletID": [
        2164654565
      ],
      "mobileNumber": null
    },
    "location": null
  },
  "status": "Redeemed",
  "currency": "EUR"
}
```
