Swagger Api Definition
```
{
  "swagger" : "2.0",
  "info" : {
    "description" : "SmartMoney API",
    "version" : "1.0.0",
    "title" : "SmartMoney",
    "contact" : { }
  },
  "security" : [ {
    "VP Authentication" : [ ]
  } ],
  "paths" : {
    "/smartmoney" : {
      "post" : {
        "summary" : "Create",
        "consumes" : [ "application/json" ],
        "produces" : [ "application/json" ],
        "parameters" : [ {
          "in" : "body",
          "name" : "body",
          "required" : false,
          "schema" : {
            "$ref" : "#/definitions/CreateRequest"
          }
        } ],
        "responses" : {
          "200" : {
            "description" : "The Response object off create request",
            "schema" : {
              "$ref" : "#/definitions/CreateResponse"
            }
          },
          "400" : {
            "description" : "Status 400",
            "schema" : {
              "type" : "string"
            }
          }
        }
      },
      "put" : {
        "summary" : "Release",
        "description" : "The Unique 16digit Code",
        "produces" : [ "application/json" ],
        "parameters" : [ {
          "in" : "body",
          "name" : "body",
          "required" : false,
          "schema" : {
            "type" : "string"
          }
        } ],
        "responses" : {
          "200" : {
            "description" : "Status 200",
            "schema" : {
              "$ref" : "#/definitions/SmartMoney"
            }
          }
        }
      }
    },
    "/smartmoney/redeem" : {
      "post" : {
        "summary" : "Redeem",
        "description" : "Redeem SmartMoney Code",
        "consumes" : [ "application/json" ],
        "produces" : [ "application/json" ],
        "parameters" : [ {
          "in" : "body",
          "name" : "body",
          "required" : false,
          "schema" : {
            "$ref" : "#/definitions/RedeemRequest"
          }
        } ],
        "responses" : {
          "200" : {
            "description" : "The SmartMoney Object with its updated Status",
            "schema" : {
              "$ref" : "#/definitions/SmartMoney"
            }
          },
          "400" : {
            "description" : "Smart money code not found or invalid parameters",
            "schema" : {
              "type" : "string"
            }
          }
        }
      }
    },
    "/smartmoney/{smartmoneycode}" : {
      "get" : {
        "summary" : "Lookup",
        "description" : "Lookup Smart Money \nparameter The Unique 16digit Code",
        "produces" : [ "application/json" ],
        "parameters" : [ {
          "name" : "smartmoneycode",
          "in" : "path",
          "description" : "The Unique 16digit Code",
          "required" : true,
          "type" : "string"
        } ],
        "responses" : {
          "200" : {
            "description" : "Status 200",
            "schema" : {
              "$ref" : "#/definitions/SmartMoney"
            }
          },
          "400" : {
            "description" : "Status 400",
            "schema" : {
              "type" : "string"
            }
          }
        }
      },
      "delete" : {
        "summary" : "Cancel",
        "description" : "Cancel SmartMoney Code",
        "produces" : [ "application/json" ],
        "parameters" : [ {
          "name" : "smartmoneycode",
          "in" : "path",
          "description" : "The Unique 16digit Code",
          "required" : true,
          "type" : "string"
        } ],
        "responses" : {
          "200" : {
            "description" : "The smartmoney object with updated status",
            "schema" : {
              "$ref" : "#/definitions/SmartMoney"
            }
          },
          "400" : {
            "description" : "Smart money code not found",
            "schema" : {
              "type" : "string"
            }
          }
        }
      }
    }
  },
  "securityDefinitions" : {
    "VP Authentication" : {
      "description" : "Identity Authentication",
      "type" : "oauth2",
      "scopes" : { }
    }
  },
  "definitions" : {
    "CreateRequest" : {
      "type" : "object",
      "required" : [ "smartMoney" ],
      "properties" : {
        "type" : {
          "type" : "string",
          "description" : "Default Value : Prepaid\n\nPrepaid : The Smart Money will be paid on Create\nPostPaid : The Smart Money will be paid on Redemption (Only Merchants that have a specific role will be able to create SmartMoney codes that allow their wallet to be debited on Redeem.)\nOrderPaid:  An OrderCode is created and SmartMoney codes will be activated when paid."
        },
        "smartMoney" : {
          "type" : "array",
          "description" : "Collection of CreateSmartMoney Objects",
          "items" : {
            "$ref" : "#/definitions/CreateSmartMoney"
          }
        },
        "debitWallet" : {
          "type" : "integer",
          "format" : "int64",
          "description" : "default Wallet will be debited\n\nA valid WalledID of the Authenticated merchant or Reseller. If not specified, the default Wallet will be debited for creating the SmartMoney codes"
        },
        "currency" : {
          "type" : "string",
          "description" : "Default Value:The Merchant's default currency code.\n\nThe 3digit ISO code for currency."
        }
      }
    },
    "CreateSmartMoney" : {
      "type" : "object",
      "required" : [ "amount" ],
      "properties" : {
        "amount" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "The amount in cents (amount in euros x 100). \n\nNote: If you want to create a payment for 100,37 €, you need to pass the value 10037"
        },
        "quantity" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "Default is 1\n\nThe quantity of Smart Money Objects to create"
        },
        "description" : {
          "type" : "string",
          "description" : "A description for the SmartMoney code. It will appear in the wallet transaction description field upon redeem."
        },
        "escrowAgent" : {
          "type" : "string",
          "description" : "The Merchant ID that may act as an Escrow Agent. If this attribute is not null, the SmartMoney Code will require a release action before it can be redeemed."
        },
        "tags" : {
          "type" : "string",
          "description" : "Comma delimited list of tags"
        },
        "validationRules" : {
          "description" : "Validation Rules that apply on smart money redeem",
          "$ref" : "#/definitions/Validation"
        }
      },
      "description" : "The smart money object used in create request"
    },
    "RedeemRequest" : {
      "type" : "object",
      "required" : [ "smartMoneyCode" ],
      "properties" : {
        "smartMoneyCode" : {
          "type" : "integer",
          "format" : "int64",
          "description" : "A valid 16digit Smart Money Code that will be redeemed"
        },
        "location" : {
          "description" : "The redeem action should only proceed, if the value entered here (X and Y coordinates) is a valid location within the GeoFence specified in the SmartMoney respective attribute.",
          "$ref" : "#/definitions/GeoFence"
        },
        "productId" : {
          "type" : "string",
          "description" : "The redeem action should only proceed if the value entered here matches one of the Product IDs specified in the SmartMoney respective attribute"
        },
        "fee" : {
          "description" : "The fees merchants",
          "$ref" : "#/definitions/RedeemFee"
        },
        "targetPersonId" : {
          "type" : "string",
          "description" : "A target Person ID(GUID) (code will be redeemed to the default Personal wallet)"
        },
        "targetWalletId" : {
          "type" : "integer",
          "format" : "int64",
          "description" : "A target Merchant Or Personal Wallet ID"
        },
        "targetMerchantId" : {
          "type" : "string",
          "description" : "A target Merchant ID (GUID) (code will be redeemed to the default wallet)"
        },
        "charges" : {
          "type" : "string",
          "description" : "Default Value : BEN\n\nBEN. Redemption charges should be taken out of the Target Wallet\n\nOUR. Redemption charges should be taken out of the Redeem Initiator's Wallet"
        },
        "chargesSourceWalletId" : {
          "type" : "integer",
          "format" : "int64",
          "description" : "If the Charges attribute is set to OUR, this attribute specifies the Merchant's Walled ID that the amount should be debited from. If not set, the fee amount should be debited from the Merchant's default Wallet"
        }
      },
      "description" : "Redeem SmartMoney Code Request"
    },
    "SmartMoney" : {
      "type" : "object",
      "required" : [ "amount", "smartMoneyCode", "type" ],
      "properties" : {
        "smartMoneyCode" : {
          "type" : "integer",
          "format" : "int64",
          "description" : "The Unique 16digit Code (needs to include a check digit for client-side validation)"
        },
        "amount" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "Amount of each Smart Money"
        },
        "type" : {
          "type" : "string",
          "description" : "Default : Prepaid\n\nPrepaid. The Smart Money will be paid on Create\nPostPaid. The Smart Money will be paid on Redemption (Only Merchants that have a specific role will be able to create SmartMoney codes that allow their wallet to be debited on Redeem.)\nOrderPaid.  An OrderCode is created and SmartMoney codes will be activated when paid."
        },
        "description" : {
          "type" : "string",
          "description" : "A description for the SmartMoney code. It will appear in the wallet transaction description field upon redeem."
        },
        "escrowAgent" : {
          "type" : "string",
          "description" : "The Merchant ID that may act as an Escrow Agent. If this attribute is not null, the SmartMoney Code will require a release action before it can be redeemed."
        },
        "escrowStatus" : {
          "type" : "string",
          "description" : "Locked,Unlocked"
        },
        "tags" : {
          "type" : "string",
          "description" : "Comma delimited list of tags"
        },
        "validationRules" : {
          "description" : "Validation Rules that apply on smart money redeem",
          "$ref" : "#/definitions/Validation"
        },
        "status" : {
          "type" : "string",
          "description" : "AwaitingPayment,\nActive,\nLocked,\nExpired,\nRedeemed,\nCancelled"
        },
        "currency" : {
          "type" : "string",
          "description" : "The 3digit ISO code for currency."
        }
      },
      "description" : "The smart money object "
    },
    "Validation" : {
      "type" : "object",
      "properties" : {
        "validFrom" : {
          "type" : "string",
          "format" : "date",
          "description" : "Default value Now()\n\nTime in UTC"
        },
        "ValidTo" : {
          "type" : "string",
          "format" : "date",
          "description" : "Default value is validFrom+6 months\n\nTime in UTC"
        },
        "days" : {
          "type" : "array",
          "description" : "Default All Days\n\nMONDAY, TUESDAY... etc. A SmartMoney code can be redeemed on these days. Multiple values allowed",
          "items" : {
            "type" : "integer",
            "format" : "int32"
          }
        },
        "redeemAllowedTimeFrom" : {
          "type" : "string",
          "format" : "date",
          "description" : "Start Time in UTC that Smart Money can be redeemed"
        },
        "redeemAllowedTimeTo" : {
          "type" : "string",
          "format" : "date",
          "description" : "End Time in UTC that Smart Money can be redeemed"
        },
        "merchantCategories" : {
          "type" : "array",
          "description" : "Comma delimited list of MCCs that a smart money code can be redeemed. If this attribute is not null, a SmartMoney code cannot be redeemed in a personal wallet. Makis Antypas Should it be derived from the assigned MerchantIDs? Nikiforos Ouranos Both attributes are optional. If No Target Mercnants are specified, this parameter allows a SM Code to be redeemed to every merchant of a specific (or multiple) category ie Gas Stations, Restaurants etc",
          "items" : {
            "type" : "string"
          }
        },
        "forProducts" : {
          "type" : "array",
          "description" : "Comma delimited list of Product SKUs (Merchant specific). It will be validated upon redeem.",
          "items" : {
            "type" : "string"
          }
        },
        "allowedTo" : {
          "description" : "Multiple values of the following types: MerchantVat, MerchantID, PersonID, WalletID, MobileNumber that will set rules for valid accounts that a SmartMoney code can be redeemed.",
          "$ref" : "#/definitions/RedeemAllowTo"
        },
        "location" : {
          "description" : "X, Y and Radius (in meters). Geo location attributes that a smart money code can be redeemed.",
          "$ref" : "#/definitions/GeoFence"
        }
      }
    },
    "GeoFence" : {
      "type" : "object",
      "properties" : {
        "centreLatitude" : {
          "type" : "number",
          "format" : "float",
          "description" : "Latitude of GeoFence centre"
        },
        "centreLongitude" : {
          "type" : "number",
          "format" : "float",
          "description" : "Longitude of GeoFence centre"
        },
        "radius" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "Radious of GeoFence in meters"
        }
      },
      "description" : "X, Y and Radius (in meters). Geo location attributes that a smart money code can be redeemed"
    },
    "RedeemFee" : {
      "type" : "object",
      "properties" : {
        "percent" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "A percentage of the SmartMoney's value that should be transferred as Fee (with a separate wallet to wallet transfer) from the target Wallet, to the Merchant that requested the redemption."
        },
        "amount" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "An amount that should be transferred as Fee (with a separate wallet to wallet transfer) from the target Wallet, to the Merchant that requested the redemption. The amount must always be less than the SmartMoney value."
        },
        "cap" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "If set, then the sum of FeePercent + FeeAmount must be at least equal to this value"
        },
        "minimum" : {
          "type" : "integer",
          "format" : "int32",
          "description" : "If set, then the sum of FeePercent + FeeAmount must be at least equal to this value"
        },
        "destinationWallet" : {
          "type" : "integer",
          "format" : "int64",
          "description" : "If fees are set, this attribute specifies the Merchant's Walled ID that the amount should be credited to. If not set, the fee amount should be credited to the Merchant's default Wallet"
        }
      },
      "description" : "Fees of redeem"
    },
    "RedeemAllowTo" : {
      "type" : "object",
      "properties" : {
        "merchantVat" : {
          "type" : "array",
          "items" : {
            "type" : "string"
          }
        },
        "merchantId" : {
          "type" : "array",
          "description" : "GUID of Merchants",
          "items" : {
            "type" : "string"
          }
        },
        "personId" : {
          "type" : "array",
          "description" : "The GUID person id",
          "items" : {
            "type" : "string"
          }
        },
        "walletId" : {
          "type" : "array",
          "items" : {
            "type" : "integer",
            "format" : "int64"
          }
        },
        "mobileNumber" : {
          "type" : "array",
          "items" : {
            "type" : "string"
          }
        }
      }
    },
    "CreateResponse" : {
      "type" : "object",
      "properties" : {
        "smartMoney" : {
          "type" : "array",
          "description" : "A collection of SmartMoney items created.",
          "items" : {
            "$ref" : "#/definitions/SmartMoney"
          }
        },
        "orderCode" : {
          "type" : "integer",
          "format" : "int64",
          "description" : "Will be returned only in \"OrderPaid\" Smart Money"
        },
        "requestId" : {
          "type" : "string",
          "description" : "A unique guid of api call"
        }
      }
    }
  }
}
```