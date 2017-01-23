# SmartMoney
Parameter |Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
smartMoneyCode | long | Y ||The Unique 16digit Code (needs to include a check digit for client-side validation)
type | string | Y ||**Prepaid**. The Smart Money will be paid on Create. **PostPaid** The Smart Money will be paid on Redemption (Only Merchants that have a specific role will be able to create SmartMoney codes that allow their wallet to be debited onedeem.) **OrderPaid:** An OrderCode is created and SmartMoney codes will be activated when paid.
status|string|Y||AwaitingPayment,Active,Locked,Expired,Redeemed,Cancelled
amount|int|Y||The amount in cents (amount in euros x 100).
currency|string|Y||The 3digit ISO code for currency
description|string|Y||A description for the SmartMoney code. It will appear in the wallet transaction description field upon redeem
escrowAgent|string(GUID)|N||The Merchant ID that may act as an Escrow Agent. If this attribute is not null, the SmartMoney Code will require a release action before it can be redeemed.
escrowStatus|string|N||Locked,Unlocked
tags|string|N||Comma delimited list of tags
validationRules|Object(validation)|N||Validation Rules that apply on smart money redeem