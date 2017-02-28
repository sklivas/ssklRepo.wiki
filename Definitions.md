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

# SmartMoney
<sub>Parameter</sub> |<sub>Type | <sub>Mandatory | <sub>Default | <sub>Description
------------ | ------------ | ------------ | ------------ | ------------
<sub>smartMoneyCode | <sub>long | <sub>Y ||<sub>The Unique 16digit Code (needs to include a check digit for client-side validation)
<sub>type | <sub>string | <sub>Y ||<sub>**Prepaid**. <sub>The Smart Money will be paid on Create. **PostPaid** The Smart Money will be paid on Redemption (Only Merchants that have a specific role will be able to create SmartMoney codes that allow their wallet to be debited onedeem.) **OrderPaid:** An OrderCode is created and SmartMoney codes will be activated when paid.
<sub>status|<sub>string|<sub>Y||<sub>Pending,Active,Locked,Expired,Redeemed,Cancelled
<sub>amount|<sub>int|<sub>Y||<sub>The amount in cents (amount in euros x 100).
<sub>currency|<sub>string|<sub>Y||<sub>The 3digit ISO code for currency
<sub>description|<sub>string|<sub>Y||<sub>A description for the SmartMoney code. It will appear in the wallet transaction description field upon redeem
<sub>escrowAgent|<sub>string(GUID)|N||<sub>The Merchant ID that may act as an Escrow Agent. If this attribute is not null, the SmartMoney Code will require a release action before it can be redeemed.
<sub>escrowStatus|<sub>string|<sub>N||<sub>Locked,Unlocked
<sub>tags|<sub>Collection(string)|<sub>N||<sub>Comma delimited list of tags
<sub>validationRules|<sub>Object([validation](Definitions#validation))|<sub>N||<sub>Validation Rules that apply on smart money redeem


***
# Validation
Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
validFrom|string(UTC datetime)|N|Now()|Starting Date that the Smart Money can be redeemed.UTC
validTo|string(UTC datetime)|N|validFrom+6 months|End Date that the Smart Money can be redeemed.UTC
days|Collection(int)|N|ALL|MONDAY, TUESDAY... etc. A SmartMoney code can be redeemed on these days. Multiple values allowed
redeemAllowedTimeFrom|string(UTC datetime)|N||Start Time in UTC that Smart Money can be redeemed
redeemAllowedTimeTo|string(UTC datetime)|N||End Time in UTC that Smart Money can be redeemed
merchantCategories|Collection(string)|N||Comma delimited list of MCCs that a smart money code can be redeemed. If this attribute is not null, a SmartMoney code cannot be redeemed in a personal wallet. Makis Antypas Should it be derived from the assigned MerchantIDs? Nikiforos Ouranos Both attributes are optional. If No Target Mercnants are specified, this parameter allows a SM Code to be redeemed to every merchant of a specific (or multiple) category ie Gas Stations, Restaurants etc
forProducts|Collection(String)|N||List of Product SKUs (Merchant specific). It will be validated upon redeem.
allowedTo|Object([redeemAllowType](Definitions#redeemallowtype))|N||Multiple values of the following types: MerchantVat, MerchantID, PersonID, WalletID, MobileNumber that will set rules for valid accounts that a SmartMoney code can be redeemed.
location|Object([geoFence](Definitions#geofence))|N||X, Y and Radius (in meters). Geo location attributes that a smart money code can be redeemed.


***
#RedeemAllowType
Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
merchantVat|Collection(string)|N|| List of Merchant Vat
merchantId|Collection(GUID)|N||List of Merchant GUID
personId|Collection(GUID)|N||List of Persons ID
walletId|Collection(long)|N||List of Wallet ID
mobileNumber|Collection(string)|N||List of Mobile


***

#GeoFence
Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
centreLatitude|number|N||Latitude of GeoFence centre
centreLongitude|number|N||Longitude of GeoFence centre
radius|int|N||Radious of GeoFence in meters

***

#RedeemFee
Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
percent|int|N||A percentage of the SmartMoney's value that should be transferred as Fee (with a separate wallet to wallet transfer) from the target Wallet, to the Merchant that requested the redemption.
amount|int|N||An amount that should be transferred as Fee (with a separate wallet to wallet transfer) from the target Wallet, to the Merchant that requested the redemption. The amount must always be less than the SmartMoney value.
cap|int|N|If set, then the sum of FeePercent + FeeAmount should not exceed this value
minimum|int|N||If set, then the sum of FeePercent + FeeAmount must be at least equal to this value
destinationWalletId|long|N||If fees are set, this attribute specifies the Merchant's Walled ID that the amount should be credited to. If not set, the fee amount should be credited to the Merchant's default Wallet
