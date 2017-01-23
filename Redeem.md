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