# Create a payment order

Create a payment order.
Integration Methods:
1. API-ONLY Integration
   1.1 Card Payments
       1.1.1 Hosted Mode (Supports full hosted/embedded mode)
       1.1.2 Server-to-Server Mode
2. Checkout Page Integration (Supports full hosted mode, embedded mode not supported yet)
   2.1 Create checkout session (Customers choose payment method themselves)
   2.2 Pre-selected payment method

Payment Method Value and ID Mapping:
- CARD:(100002)
- CRYPTO_CARD:(100003)
- USDC:(100007)
- USDT:(100008)


This is a synchronous issuance API. Upon successful order issuance, the API will immediately return the [Acquiring Payment Create Result Resource](https://developer.interlace.money/v3.0/docs/acquiring#acquiring-payment-create-resource) (including core order information such as order number, amount, and initial status).

In addition, if the order status changes subsequently (e.g., from READY to PAID, FAILED, or REFUNDED), the system will send a webhook notification to the merchant’s pre-configured webhook endpoint. The notification payload follows the structure defined in the [Acquiring Order Webhook Data  Resource](https://developer.interlace.money/v3.0/docs/acquiring#acquiring-order-webhook-data-resource) .

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Acquiring",
    "description": "Interface Developer Document",
    "version": "v3"
  },
  "externalDocs": {
    "description": "Interface Developer",
    "url": "https://developer.interlace.money/"
  },
  "servers": [
    {
      "url": "https://api-sandbox.interlace.money",
      "description": "Sandbox"
    }
  ],
  "tags": [
    {
      "name": "Payments",
      "description": "Acquiring payment related APIs"
    }
  ],
  "paths": {
    "/open-api/v3/acquiring/payments": {
      "post": {
        "tags": [
          "Payments"
        ],
        "summary": "Create a payment order",
        "description": "Create a payment order.\nIntegration Methods:\n1. API-ONLY Integration\n   1.1 Card Payments\n       1.1.1 Hosted Mode (Supports full hosted/embedded mode)\n       1.1.2 Server-to-Server Mode\n2. Checkout Page Integration (Supports full hosted mode, embedded mode not supported yet)\n   2.1 Create checkout session (Customers choose payment method themselves)\n   2.2 Pre-selected payment method\n\nPayment Method Value and ID Mapping:\n- CARD:(100002)\n- CRYPTO_CARD:(100003)\n- USDC:(100007)\n- USDT:(100008)\n",
        "operationId": "createPayment",
        "requestBody": {
          "description": "Payment creation request",
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "amount",
                  "country",
                  "currency",
                  "merchantTradeNo"
                ],
                "type": "object",
                "properties": {
                  "merchantTradeNo": {
                    "maxLength": 64,
                    "minLength": 10,
                    "type": "string",
                    "description": "Merchant-generated order number, globally unique/idempotent",
                    "example": "ORDER20250814123456"
                  },
                  "amount": {
                    "pattern": "^\\d+(\\.\\d{1,6})?$",
                    "type": "string",
                    "description": "Order amount in string format, up to 6 decimal places",
                    "example": "99.99"
                  },
                  "currency": {
                    "maxLength": 3,
                    "minLength": 3,
                    "type": "string",
                    "description": "Order currency",
                    "example": "USD"
                  },
                  "country": {
                    "maxLength": 2,
                    "minLength": 2,
                    "type": "string",
                    "description": "Order country",
                    "example": "US"
                  },
                  "paymentDetail": {
                    "type": "object",
                    "properties": {
                      "paymentMethod": {
                        "maxLength": 20,
                        "type": "string",
                        "description": "Payment method enums CARD,CRYPTO_CARD,USDC,USDT"
                      },
                      "paymentMethodId": {
                        "maxLength": 6,
                        "minLength": 6,
                        "type": "string",
                        "description": "Payment method Id, if both paymentMethod and paymentMethodId are provided, paymentMethodId takes precedence",
                        "example": "100003"
                      },
                      "integrationMode": {
                        "maxLength": 7,
                        "minLength": 6,
                        "type": "string",
                        "description": "Integration mode, direct/redirect, default is redirect",
                        "default": "redirect"
                      },
                      "displayMode": {
                        "maxLength": 20,
                        "type": "string",
                        "description": "Display mode, CHECKOUT, IFRAME(EMBEDDED)"
                      },
                      "threeDS": {
                        "type": "object",
                        "properties": {
                          "enable": {
                            "type": "boolean",
                            "description": "Whether to enable 3DS",
                            "default": false
                          }
                        },
                        "description": "3DS configuration parameters",
                        "x-readme-ref-name": "ThreeDomainSecureReqDTO"
                      }
                    },
                    "description": "Payment details",
                    "example": {
                      "paymentMethod": "CARD",
                      "integrationMode": "redirect"
                    },
                    "x-readme-ref-name": "PaymentDetailReqDTO"
                  },
                  "callbackUrls": {
                    "type": "object",
                    "properties": {
                      "success": {
                        "maxLength": 200,
                        "minLength": 5,
                        "type": "string",
                        "description": "URL to redirect after successful payment"
                      },
                      "fail": {
                        "maxLength": 200,
                        "minLength": 5,
                        "type": "string",
                        "description": "URL to redirect after failed payment"
                      },
                      "notify": {
                        "maxLength": 200,
                        "minLength": 5,
                        "type": "string",
                        "description": "Custom notification URL"
                      }
                    },
                    "description": "Callback notification URLs",
                    "example": {
                      "success": "https://merchant.com/success",
                      "fail": "https://merchant.com/fail",
                      "notify": "https://merchant.com/notify"
                    },
                    "deprecated": true,
                    "x-readme-ref-name": "CallbackUrlReqDTO"
                  },
                  "returnUrls": {
                    "type": "object",
                    "properties": {
                      "successUrl": {
                        "maxLength": 200,
                        "minLength": 5,
                        "type": "string",
                        "description": "URL to redirect after successful payment"
                      },
                      "failUrl": {
                        "maxLength": 200,
                        "minLength": 5,
                        "type": "string",
                        "description": "URL to redirect after failed payment"
                      }
                    },
                    "description": "return URLs",
                    "example": {
                      "successUrl": "https://merchant.com/success",
                      "failUrl": "https://merchant.com/fail"
                    },
                    "x-readme-ref-name": "ReturnUrlDTO"
                  },
                  "card": {
                    "type": "object",
                    "properties": {
                      "firstName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "First name"
                      },
                      "lastName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Last name"
                      },
                      "pan": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Card number"
                      },
                      "expireMonth": {
                        "maximum": 12,
                        "minimum": 1,
                        "type": "string",
                        "description": "Expiration month",
                        "example": "9"
                      },
                      "expireYear": {
                        "maximum": 9999,
                        "minimum": 2024,
                        "type": "string",
                        "description": "Expiration year"
                      },
                      "cvv": {
                        "maxLength": 4,
                        "minLength": 3,
                        "type": "string",
                        "description": "CVV"
                      }
                    },
                    "description": "Card information",
                    "example": {
                      "firstName": "John",
                      "lastName": "Doe",
                      "pan": "4111111111111111",
                      "expireMonth": "12",
                      "expireYear": "2025",
                      "cvv": "123"
                    },
                    "x-readme-ref-name": "CardReqDTO"
                  },
                  "customer": {
                    "type": "object",
                    "properties": {
                      "merchantCustomerId": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Customer ID"
                      },
                      "firstName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "First name"
                      },
                      "lastName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Last name"
                      },
                      "dateOfBirth": {
                        "maxLength": 20,
                        "type": "string",
                        "description": "Date of birth",
                        "example": "30-05-2022"
                      },
                      "phoneNumber": {
                        "maxLength": 30,
                        "type": "string",
                        "description": "Phone number"
                      },
                      "idCard": {
                        "maxLength": 64,
                        "type": "string",
                        "description": "ID card"
                      },
                      "idType": {
                        "maxLength": 64,
                        "type": "string",
                        "description": "ID type"
                      },
                      "email": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Email"
                      }
                    },
                    "description": "Customer information",
                    "example": {
                      "merchantCustomerId": "CUST001",
                      "firstName": "John",
                      "lastName": "Doe",
                      "email": "john.doe@example.com",
                      "phoneNumber": "+1234567890"
                    },
                    "x-readme-ref-name": "CustomerReqDTO"
                  },
                  "goods": {
                    "type": "array",
                    "description": "Product list",
                    "example": [
                      {
                        "name": "Product Name",
                        "sku": "SKU123",
                        "quantity": 1,
                        "price": "99.99",
                        "totalAmount": "99.99"
                      }
                    ],
                    "items": {
                      "type": "object",
                      "properties": {
                        "name": {
                          "maxLength": 100,
                          "minLength": 1,
                          "type": "string",
                          "description": "Product name"
                        },
                        "sku": {
                          "maxLength": 255,
                          "type": "string",
                          "description": "Product SKU"
                        },
                        "url": {
                          "maxLength": 2000,
                          "type": "string",
                          "description": "Product URL"
                        },
                        "quantity": {
                          "type": "integer",
                          "description": "Product quantity",
                          "format": "int32"
                        },
                        "price": {
                          "maxLength": 255,
                          "type": "string",
                          "description": "Unit price"
                        },
                        "totalAmount": {
                          "maxLength": 255,
                          "type": "string",
                          "description": "Total amount"
                        },
                        "totalDiscountAmount": {
                          "maxLength": 255,
                          "type": "string",
                          "description": "Total discount amount"
                        },
                        "productType": {
                          "maxLength": 255,
                          "type": "string",
                          "description": "Product type"
                        }
                      },
                      "description": "Product list",
                      "example": [
                        {
                          "name": "Product Name",
                          "sku": "SKU123",
                          "quantity": 1,
                          "price": "99.99",
                          "totalAmount": "99.99"
                        }
                      ],
                      "x-readme-ref-name": "GoodsReqDTO"
                    }
                  },
                  "shippingInfo": {
                    "type": "object",
                    "properties": {
                      "firstName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Shopper's first name"
                      },
                      "lastName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Shopper's last name"
                      },
                      "shippingAddress": {
                        "type": "object",
                        "properties": {
                          "addressLine1": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "Address line 1"
                          },
                          "addressLine2": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "Address line 2"
                          },
                          "city": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "City"
                          },
                          "state": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "State/Province"
                          },
                          "country": {
                            "maxLength": 2,
                            "minLength": 2,
                            "type": "string",
                            "description": "Country code"
                          },
                          "postalCode": {
                            "maxLength": 20,
                            "type": "string",
                            "description": "Postal code"
                          }
                        },
                        "description": "Billing address",
                        "x-readme-ref-name": "BaseAddressReqDTO"
                      }
                    },
                    "description": "Shipping information",
                    "example": {
                      "firstName": "John",
                      "lastName": "Doe",
                      "shippingAddress": {
                        "firstName": "John",
                        "lastName": "Doe",
                        "addressLine1": "123 Main St",
                        "city": "New York",
                        "state": "NY",
                        "country": "US",
                        "postalCode": "10001"
                      }
                    },
                    "x-readme-ref-name": "ShippingInfoReqDTO"
                  },
                  "billInfo": {
                    "type": "object",
                    "properties": {
                      "firstName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Billing person's first name"
                      },
                      "lastName": {
                        "maxLength": 255,
                        "type": "string",
                        "description": "Billing person's last name"
                      },
                      "billAddress": {
                        "type": "object",
                        "properties": {
                          "addressLine1": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "Address line 1"
                          },
                          "addressLine2": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "Address line 2"
                          },
                          "city": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "City"
                          },
                          "state": {
                            "maxLength": 255,
                            "type": "string",
                            "description": "State/Province"
                          },
                          "country": {
                            "maxLength": 2,
                            "minLength": 2,
                            "type": "string",
                            "description": "Country code"
                          },
                          "postalCode": {
                            "maxLength": 20,
                            "type": "string",
                            "description": "Postal code"
                          }
                        },
                        "description": "Billing address",
                        "x-readme-ref-name": "BaseAddressReqDTO"
                      }
                    },
                    "description": "Billing information",
                    "example": {
                      "firstName": "John",
                      "lastName": "Doe",
                      "billAddress": {
                        "firstName": "John",
                        "lastName": "Doe",
                        "addressLine1": "123 Main St",
                        "city": "New York",
                        "state": "NY",
                        "country": "US",
                        "postalCode": "10001"
                      }
                    },
                    "x-readme-ref-name": "BillInfoReqDTO"
                  },
                  "merchant": {
                    "type": "object",
                    "properties": {
                      "subMerchantId": {
                        "maxLength": 64,
                        "type": "string",
                        "description": "Sub-merchant ID (acquiring system sub-merchant ID, long type)"
                      }
                    },
                    "description": "Merchant information",
                    "example": {
                      "subMerchantId": "1814008790800"
                    },
                    "x-readme-ref-name": "MerchantReqDTO"
                  },
                  "additionalInfo": {
                    "type": "object",
                    "properties": {
                      "transferReference": {
                        "maxLength": 50,
                        "minLength": 1,
                        "type": "string",
                        "description": "Merchant transaction ID for AFT and FT transactions"
                      }
                    },
                    "description": "Additional acquiring parameters",
                    "example": {
                      "transferReference": "TRANSFER123"
                    },
                    "x-readme-ref-name": "AdditionalInfoReqDTO"
                  },
                  "description": {
                    "maxLength": 1000,
                    "type": "string",
                    "description": "Merchant-provided information, will be returned as-is",
                    "example": "Additional order information"
                  }
                },
                "x-readme-ref-name": "AcquiringPaymentCreateReqDTO"
              },
              "example": "{\n    \"merchantTradeNo\": \"ORD202508141030000001\",\n    \"amount\": \"99.99\",\n    \"currency\": \"USD\",\n    \"country\": \"US\",\n    \"paymentDetail\": {\n        \"paymentMethod\": \"CARD\",\n        \"paymentMethodId\": \"100003\",\n        \"integrationMode\": \"redirect\",\n        \"threeDS\": {\n            \"enable\": true\n        }\n    },\n   //\"callbackUrls\": { //@Deprecated\n      // \"success\": \"https://merchant.example.com/payment/success\",\n      //  \"fail\": \"https://merchant.example.com/payment/fail\",\n      //  \"notify\": \"https://api.merchant.example.com/webhook/payment\"\n   // },\n    \"returnUrls\": {\n        \"successUrl\": \"https://merchant.example.com/payment/success\",\n        \"failUrl\": \"https://merchant.example.com/payment/fail\"\n    },\n    \"card\": {\n        \"pan\": \"4111111111111111\",\n        \"cvv\": \"123\",\n        \"expireMonth\": \"12\",\n        \"expireYear\": \"2027\",\n        \"firstName\": \"John\",\n        \"lastName\": \"Smith\"\n    },\n    \"customer\": {\n        \"merchantCustomerId\": \"CUST0012345678\",\n        \"firstName\": \"John\",\n        \"lastName\": \"Smith\",\n        \"dateOfBirth\": \"1990-05-15\",\n        \"phoneNumber\": \"+15551234567\",\n        \"idType\": \"PASSPORT\",\n        \"idCard\": \"P12345678\",\n        \"email\": \"john.smith@email.com\"\n    },\n    \"goods\": [\n        {\n            \"name\": \"Wireless Bluetooth Headphones\",\n            \"sku\": \"WBH-2025-BLK\",\n            \"url\": \"https://merchant.example.com/products/wbh-2025-blk\",\n            \"quantity\": 1,\n            \"price\": \"89.99\",\n            \"totalAmount\": \"89.99\",\n            \"totalDiscountAmount\": \"0.00\",\n            \"productType\": \"PHYSICAL\"\n        },\n        {\n            \"name\": \"Shipping Fee\",\n            \"sku\": \"SHIPPING-STANDARD\",\n            \"url\": \"https://merchant.example.com/shipping\",\n            \"quantity\": 1,\n            \"price\": \"10.00\",\n            \"totalAmount\": \"10.00\",\n            \"totalDiscountAmount\": \"0.00\",\n            \"productType\": \"SERVICE\"\n        }\n    ],\n    \"shippingInfo\": {\n        \"firstName\": \"John\",\n        \"lastName\": \"Smith\",\n        \"shippingAddress\": {\n            \"addressLine1\": \"123 Main Street\",\n            \"addressLine2\": \"Apartment 4B\",\n            \"city\": \"New York\",\n            \"state\": \"NY\",\n            \"country\": \"US\",\n            \"postalCode\": \"10001\"\n        }\n    },\n    \"billInfo\": {\n        \"firstName\": \"John\",\n        \"lastName\": \"Smith\",\n        \"billAddress\": {\n            \"addressLine1\": \"123 Main Street\",\n            \"addressLine2\": \"Apartment 4B\",\n            \"city\": \"New York\",\n            \"state\": \"NY\",\n            \"country\": \"US\",\n            \"postalCode\": \"10001\"\n        }\n    },\n    \"merchant\": {\n        \"subMerchantId\": \"189169879321\"\n    },\n    \"additionalInfo\": {\n        \"transferReference\": \"TXREF20250814001\"\n    },\n    \"description\": \"Order for Wireless Bluetooth Headphones\"\n}\n"
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "application/json": {
                "schema": {
                  "required": [
                    "data"
                  ],
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "integer",
                      "description": "Return code",
                      "format": "int32"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "tradeNo": {
                          "type": "string",
                          "description": "Order number"
                        },
                        "merchantTradeNo": {
                          "type": "string",
                          "description": "Merchant order number"
                        },
                        "amount": {
                          "type": "number",
                          "description": "Order amount"
                        },
                        "currency": {
                          "type": "string",
                          "description": "Order currency"
                        },
                        "orderStatus": {
                          "type": "string",
                          "description": "Order status\nPENDING: Order Creation in Progress\nREADY: Waiting for Customer Payment\nPAID: Order Paid\nFAILED: Order Failed\nCANCELED: Order Canceled by Customer\nREFUNDED: Order Refunded\nCANCELING: Order Canceling\nAUTHORIZED: Order Authorized\nREFUNDING: Order Refunding\nCAPTURED: Payment Captured\nCLOSED: Order Closed (Typically due to Expiration)\n",
                          "enum": [
                            "PENDING",
                            "READY",
                            "PAID",
                            "FAILED",
                            "CANCELED",
                            "REFUNDED",
                            "CANCELING",
                            "AUTHORIZED",
                            "REFUNDING",
                            "CAPTURED",
                            "CLOSED"
                          ]
                        },
                        "orderType": {
                          "type": "string",
                          "description": "Order type",
                          "enum": [
                            "UNDEFINED",
                            "PAYMENT",
                            "REFUND"
                          ]
                        },
                        "createTime": {
                          "type": "string",
                          "description": "Order creation time"
                        },
                        "completeTime": {
                          "type": "string",
                          "description": "Order completion time"
                        },
                        "chargeToken": {
                          "type": "string",
                          "description": "Payment token"
                        },
                        "action": {
                          "type": "object",
                          "properties": {
                            "redirectToPay": {
                              "type": "string",
                              "description": "URL to redirect to payment page"
                            },
                            "redirectTo3DS": {
                              "type": "string",
                              "description": "URL to redirect to 3DS page"
                            }
                          },
                          "description": "Next action",
                          "x-readme-ref-name": "PaymentActionVO"
                        },
                        "merchant": {
                          "type": "object",
                          "properties": {
                            "subMerchantId": {
                              "type": "string",
                              "description": "Sub-merchant ID (acquiring system sub-merchant ID)"
                            }
                          },
                          "description": "Merchant information",
                          "x-readme-ref-name": "ApiMerchantVO"
                        },
                        "ticket": {
                          "type": "object",
                          "properties": {
                            "number": {
                              "type": "string",
                              "description": "Ticket number"
                            },
                            "expirationDate": {
                              "type": "string",
                              "description": "Ticket expiration date",
                              "format": "date-time"
                            },
                            "barcode": {
                              "type": "string",
                              "description": "Ticket barcode information"
                            },
                            "format": {
                              "type": "string",
                              "description": "Ticket format"
                            },
                            "currency": {
                              "type": "string",
                              "description": "Currency"
                            },
                            "amount": {
                              "type": "number",
                              "description": "Amount"
                            }
                          },
                          "description": "Ticket information",
                          "x-readme-ref-name": "PaymentTicketVO"
                        },
                        "orderChain": {
                          "type": "object",
                          "properties": {
                            "chainType": {
                              "type": "string",
                              "description": "Cryptocurrency chain type"
                            },
                            "chainAddress": {
                              "type": "string",
                              "description": "Payment chain address"
                            }
                          },
                          "description": "Order chain info",
                          "x-readme-ref-name": "AcquiringChainVO"
                        },
                        "description": {
                          "type": "string",
                          "description": "Merchant-provided information, will be returned as-is"
                        }
                      },
                      "description": "Payment order object",
                      "x-readme-ref-name": "AcquiringPaymentCreateVO"
                    }
                  },
                  "x-readme-ref-name": "AcquiringPaymentCreateResultVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "tradeNo": "202508141030000001",
                    "merchantTradeNo": "ORD202508141030000001",
                    "amount": "99.99",
                    "currency": "USD",
                    "orderStatus": "PENDING",
                    "orderType": "PAYMENT",
                    "createTime": "1755264600000",
                    "completeTime": "1755264680000",
                    "chargeToken": "chtk_1234567890abcdef",
                    "action": {
                      "redirectToPay": "https://checkout.interlace.money/session/abc123",
                      "redirectTo3DS": "https://3ds.interlace.money/verify?token=xyz789"
                    },
                    "merchant": {
                      "subMerchantId": "189169879321"
                    },
                    "ticket": {
                      "number": "TICKET-20250814-001",
                      "expirationDate": "2025-08-15T10:30:00Z",
                      "barcode": "234567890123456789",
                      "format": "CODE128",
                      "amount": "99.99",
                      "currency": "USD"
                    },
                    "orderChain": {
                      "chainType": "ETH",
                      "chainAddress": "0xc6da4cac840d42371d1ff27908883e1703984a9b"
                    },
                    "description": "Order for Wireless Bluetooth Headphones"
                  }
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "integer",
                      "description": "Return code",
                      "format": "int32"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    }
                  },
                  "x-readme-ref-name": "BaseResponse"
                },
                "example": {
                  "code": "400001",
                  "message": "Invalid parameter"
                }
              }
            }
          },
          "500": {
            "description": "Internal Server Error",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "integer",
                      "description": "Return code",
                      "format": "int32"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    }
                  },
                  "x-readme-ref-name": "BaseResponse"
                },
                "example": {
                  "code": "500000",
                  "message": "System error"
                }
              }
            }
          }
        },
        "security": [
          {
            "authHeader": []
          }
        ]
      }
    }
  },
  "components": {
    "securitySchemes": {
      "authHeader": {
        "type": "apiKey",
        "description": "API Key",
        "name": "x-access-token",
        "in": "header"
      }
    }
  }
}
```