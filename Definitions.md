# createSmartMoney

<sub>Parameter</sub> |<sub>Type</sub> | <sub>Mandatory</sub> | <sub>Default</sub> | <sub>Description</sub>
------------ | ------------ | ------------ | ------------ | ------------
<sub>amount|<sub>int|<sub>Y||<sub>The amount of each Smart Money in cents (amount in euros x 100).</sub> 
<sub>quantity|<sub>int|<sub>N|<sub>1|<sub>The quantity of Smart Money Objects to create</sub>
<sub>description|<sub>string|<sub>Y||<sub>A description for the SmartMoney code. It will appear in the wallet transaction description field upon redeem</sub>
<sub>escrowAgent|<sub>string(GUID)|<sub>N||<sub>The Merchant ID that may act as an Escrow Agent. If this attribute is not null, the SmartMoney Code will require a release action before it can be redeemed.</sub>
<sub>tags|<sub>string|<sub>N||<sub>Comma delimited list of tags</sub>
<sub>validationRules|<sub>Object([validation](Definitions#validation))|<sub>N||<sub>Validation Rules that apply on smart money redeem</sub>


***

# SmartMoneyResponse
<sub>Parameter</sub> |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>type | <sub>string | <sub>Y ||<sub>**Prepaid**. <sub>The Smart Money will be paid on Create. **PostPaid** The Smart Money will be paid on Redemption (Only Merchants that have a specific role will be able to create SmartMoney codes that allow their wallet to be debited onedeem.) **OrderPaid:** An OrderCode is created and SmartMoney codes will be activated when paid.
<sub>status|<sub>string|<sub>Y||<sub>Pending,Active,Locked,Expired,Redeemed,Cancelled
<sub>amount|<sub>long|<sub>Y||<sub>The amount in cents (amount in euros x 100).
<sub>currency|<sub>string|<sub>Y||<sub>The 3digit ISO code for currency
<sub>description|<sub>string|<sub>Y||<sub>A description for the SmartMoney code. It will appear in the wallet transaction description field upon redeem
<sub>escrowAgent|<sub>string(GUID)|N||<sub>The Merchant ID that may act as an Escrow Agent. If this attribute is not null, the SmartMoney Code will require a release action before it can be redeemed.
<sub>escrowStatus|<sub>string|<sub>N||<sub>Locked,Unlocked
<sub>tags|<sub>Collection(string)|<sub>N||<sub>Comma delimited list of tags
<sub>validationRules|<sub>Object([validation](Definitions#validation))|<sub>N||<sub>Validation Rules that apply on smart money redeem
<sub>smartMoneyCodes|<sub>Collection(string)|<sub>N||<sub>List of smartmoney codes created with sames attributes 


***

# SmartMoney
<sub>Parameter</sub> |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>smartMoneyCode | <sub>long | <sub>Y ||<sub>The Unique 16digit Code (needs to include a check digit for client-side validation)
<sub>type | <sub>string | <sub>Y ||<sub>**Prepaid**. <sub>The Smart Money will be paid on Create. **PostPaid** The Smart Money will be paid on Redemption (Only Merchants that have a specific role will be able to create SmartMoney codes that allow their wallet to be debited onedeem.) **OrderPaid:** An OrderCode is created and SmartMoney codes will be activated when paid.
<sub>status|<sub>string|<sub>Y||<sub>Pending,Active,Locked,Expired,Redeemed,Cancelled
<sub>amount|<sub>long|<sub>Y||<sub>The amount in cents (amount in euros x 100).
<sub>currency|<sub>string|<sub>Y||<sub>The 3digit ISO code for currency
<sub>description|<sub>string|<sub>Y||<sub>A description for the SmartMoney code. It will appear in the wallet transaction description field upon redeem
<sub>escrowAgent|<sub>string(GUID)|N||<sub>The Merchant ID that may act as an Escrow Agent. If this attribute is not null, the SmartMoney Code will require a release action before it can be redeemed.
<sub>escrowStatus|<sub>string|<sub>N||<sub>Locked,Unlocked
<sub>tags|<sub>Collection(string)|<sub>N||<sub>Comma delimited list of tags
<sub>validationRules|<sub>Object([validation](Definitions#validation))|<sub>N||<sub>Validation Rules that apply on smart money redeem


***
# Validation
<sub>Parameter |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>validFrom|<sub>string(UTC datetime)|<sub>N|<sub>Now()|Starting Date that the Smart Money can be redeemed.UTC
<sub>validTo|<sub>string(UTC datetime)|<sub>N|<sub>validFrom+6 months|End Date that the Smart Money can be redeemed.UTC
<sub>days|<sub>Collection(int)|<sub>N|<sub>ALL|<sub>MONDAY, TUESDAY... etc. A SmartMoney code can be redeemed on these days. Multiple values allowed
<sub>redeemAllowedTimeFrom|<sub>string(UTC time)|<sub>N||<sub>Start Time in UTC that Smart Money can be redeemed
<sub>redeemAllowedTimeTo|<sub>string(UTC time)|<sub>N||<sub>End Time in UTC that Smart Money can be redeemed
<sub>merchantCategories|<sub>Collection(string)|<sub>N||<sub>list of MCCs that a smart money code can be redeemed. If this attribute is not null, a SmartMoney code cannot be redeemed in a personal wallet. If No Target Mercnants are specified, this parameter allows a SM Code to be redeemed to every merchant of a specific (or multiple) category ie Gas Stations, Restaurants etc
<sub>forProducts|<sub>Collection(String)|<sub>N||<sub>List of Product SKUs (Merchant specific). It will be validated upon redeem.
<sub>allowedTo|<sub>Object([redeemAllowType](Definitions#redeemallowtype))|<sub>N||<sub>values of the following types: MerchantVat, MobileNumber that will set rules for valid accounts that a SmartMoney code can be redeemed.
<sub>location|<sub>Object([geoFence](Definitions#geofence))|<sub>N||<sub>X, Y and Radius (in meters). Geo location attributes that a smart money code can be redeemed.


***
#RedeemAllowType
<sub>Parameter |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>merchantVat|<sub>Collection(string)|<sub>N|| <sub>List of Merchant Vat.If this value is specified then sm can redeem only in this list of vats
<sub>mobileNumber|<sub>Collection(string)|<sub>N||<sub>List of Mobile.If this value is specified then sm can redeem only in this list of mobiles


***

#GeoFence
<sub>Parameter |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>centreLatitude|<sub>decimal|<sub>N||<sub>Latitude of GeoFence centre
<sub>centreLongitude|<sub>decimal|<sub>N||<sub>Longitude of GeoFence centre
<sub>radius|<sub>int|<sub>N||<sub>Radious of GeoFence in meters

***
#Location
<sub>Parameter |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>latitude|<sub>decimal|<sub>N||<sub>Latitude
<sub>longitude|<sub>decimal|<sub>N||<sub>Longitude


***

#RedeemFee
<sub>Parameter |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>percent|<sub>int|<sub>N||<sub>A percentage of the SmartMoney's value that should be transferred as Fee (with a separate wallet to wallet transfer) from the target Wallet, to the Merchant that requested the redemption.
<sub>amount|<sub>int|<sub>N||<sub>An amount that should be transferred as Fee (with a separate wallet to wallet transfer) from the target Wallet, to the Merchant that requested the redemption. The amount must always be less than the SmartMoney value.
<sub>cap|<sub>int|<sub>N|<sub>If set, then the sum of FeePercent + FeeAmount should not exceed this value
<sub>minimum|<sub>int|<sub>N||<sub>If set, then the sum of FeePercent + FeeAmount must be at least equal to this value
<sub>destinationWalletId|<sub>long|<sub>N||<sub>If fees are set, this attribute specifies the Merchant's Walled ID that the amount should be credited to. If not set, the fee amount should be credited to the Merchant's default Wallet
