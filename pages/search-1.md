# Search for acquired payments and refunds

Supports querying multiple payment or refund orders using either the system order number or the merchant order number. Settlement information is not currently available for these orders, and no fee or charge details are provided. A reconciliation (settlement) API will be introduced later as needed.

This is a synchronous issuance API. Upon successful order issuance, the API will immediately return the [Acquiring Query Result Resource](https://developer.interlace.money/v3.0/docs/acquiring#acquiring-payment-query-resource) (including core order information such as order number, amount, and status).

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
      "name": "Query",
      "description": "Acquiring query related APIs"
    }
  ],
  "paths": {
    "/open-api/v3/acquiring/search": {
      "post": {
        "tags": [
          "Query"
        ],
        "summary": "Search for acquired payments and refunds",
        "description": "Supports querying multiple payment or refund orders using either the system order number or the merchant order number. Settlement information is not currently available for these orders, and no fee or charge details are provided. A reconciliation (settlement) API will be introduced later as needed.",
        "operationId": "search",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "page": {
                    "type": "integer",
                    "description": "Current page",
                    "format": "int64",
                    "default": 1
                  },
                  "limit": {
                    "type": "integer",
                    "description": "Limit",
                    "format": "int64",
                    "default": 10
                  },
                  "tradeNo": {
                    "maxLength": 64,
                    "minLength": 10,
                    "type": "string",
                    "description": "Order number",
                    "example": "202506100638470951564431961"
                  },
                  "merchantTradeNo": {
                    "maxLength": 64,
                    "minLength": 10,
                    "type": "string",
                    "description": "Merchant-generated order number, globally unique/idempotent",
                    "example": "d7f9c511-9b7c-4a4c-a3eb-59a28b414d63"
                  },
                  "orderStatus": {
                    "maxLength": 50,
                    "type": "string",
                    "description": "Order status\nPENDING: Order Creation in Progress\nREADY: Waiting for Customer Payment\nPAID: Order Paid\nFAILED: Order Failed\nCANCELED: Order Canceled by Customer\nREFUNDED: Order Refunded\nCANCELING: Order Canceling\nAUTHORIZED: Order Authorized\nREFUNDING: Order Refunding\nCAPTURED: Payment Captured\nCLOSED: Order Closed (Typically due to Expiration)\n",
                    "example": "PENDING",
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
                    "maxLength": 50,
                    "type": "string",
                    "description": "Order type",
                    "example": "PAYMENT",
                    "enum": [
                      "UNDEFINED",
                      "PAYMENT",
                      "REFUND"
                    ]
                  },
                  "subMerchantId": {
                    "maxLength": 64,
                    "type": "string",
                    "description": "Sub-merchant ID (acquiring system sub-merchant ID)",
                    "example": "125324345435443"
                  },
                  "paymentMethod": {
                    "maxLength": 50,
                    "type": "string",
                    "description": "Payment method Type",
                    "example": "CARD"
                  }
                },
                "x-readme-ref-name": "AcquiringSearchReqDTO"
              }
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
                        "total": {
                          "type": "integer",
                          "description": "Total",
                          "format": "int64"
                        },
                        "limit": {
                          "type": "integer",
                          "description": "Limit",
                          "format": "int64"
                        },
                        "page": {
                          "type": "integer",
                          "description": "Current page",
                          "format": "int64"
                        },
                        "records": {
                          "type": "array",
                          "description": "Records",
                          "items": {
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
                              "country": {
                                "type": "string",
                                "description": "Order country"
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
                              "card": {
                                "type": "object",
                                "properties": {
                                  "firstName": {
                                    "type": "string",
                                    "description": "First name"
                                  },
                                  "lastName": {
                                    "type": "string",
                                    "description": "Last name"
                                  },
                                  "pan": {
                                    "type": "string",
                                    "description": "Card number"
                                  }
                                },
                                "description": "Card information",
                                "x-readme-ref-name": "PaymentCardVO"
                              },
                              "customer": {
                                "type": "object",
                                "properties": {
                                  "merchantCustomerId": {
                                    "type": "string",
                                    "description": "Customer ID"
                                  },
                                  "firstName": {
                                    "type": "string",
                                    "description": "First name"
                                  },
                                  "lastName": {
                                    "type": "string",
                                    "description": "Last name"
                                  },
                                  "phoneNumber": {
                                    "type": "string",
                                    "description": "Phone number"
                                  },
                                  "email": {
                                    "type": "string",
                                    "description": "Email"
                                  }
                                },
                                "description": "Customer information",
                                "x-readme-ref-name": "PaymentCustomerVO"
                              },
                              "billAddress": {
                                "type": "object",
                                "properties": {
                                  "addressLine1": {
                                    "type": "string",
                                    "description": "Address line 1"
                                  },
                                  "addressLine2": {
                                    "type": "string",
                                    "description": "Address line 2"
                                  },
                                  "city": {
                                    "type": "string",
                                    "description": "City"
                                  },
                                  "state": {
                                    "type": "string",
                                    "description": "State"
                                  },
                                  "country": {
                                    "type": "string",
                                    "description": "Country abbreviation"
                                  },
                                  "postalCode": {
                                    "type": "string",
                                    "description": "Postal code"
                                  }
                                },
                                "description": "Bill Address information",
                                "x-readme-ref-name": "PaymentBillAddressVO"
                              },
                              "paymentMethod": {
                                "maxLength": 100,
                                "type": "string",
                                "description": "Payment method enums CARD,CRYPTO_CARD"
                              }
                            },
                            "description": "Records",
                            "x-readme-ref-name": "AcquiringSearchVO"
                          }
                        }
                      },
                      "description": "Order pagination query results",
                      "x-readme-ref-name": "PageAcquiringSearchVO"
                    }
                  },
                  "x-readme-ref-name": "AcquiringSearchResultVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "total": 2,
                    "page": 1,
                    "limit": 10,
                    "records": [
                      {
                        "tradeNo": "TXN202508141030000001",
                        "merchantTradeNo": "ORD202508141030000001",
                        "amount": "99.99",
                        "currency": "USD",
                        "country": "US",
                        "orderStatus": "PAID",
                        "orderType": "PAYMENT",
                        "paymentMethod": "CARD",
                        "createTime": "1755264600000",
                        "completeTime": "1755264680000",
                        "merchant": {
                          "subMerchantId": "189169879321"
                        },
                        "card": {
                          "firstName": "John",
                          "lastName": "Smith",
                          "pan": "XXXX-XXXX-XXXX-1111"
                        },
                        "customer": {
                          "merchantCustomerId": "CUST0012345678",
                          "firstName": "John",
                          "lastName": "Smith",
                          "phoneNumber": "+15551234567",
                          "email": "john.smith@example.com"
                        },
                        "billAddress": {
                          "addressLine1": "123 Main Street",
                          "addressLine2": "Apartment 4B",
                          "city": "New York",
                          "state": "NY",
                          "country": "US",
                          "postalCode": "10001"
                        }
                      },
                      {
                        "tradeNo": "TXN202508141025000002",
                        "merchantTradeNo": "ORD202508141025000002",
                        "amount": "149.50",
                        "currency": "EUR",
                        "country": "DE",
                        "orderStatus": "PENDING",
                        "orderType": "PAYMENT",
                        "paymentMethod": "CARD",
                        "createTime": "1755264300000",
                        "completeTime": null,
                        "merchant": {
                          "subMerchantId": "18916987932101"
                        },
                        "card": {
                          "firstName": "Anna",
                          "lastName": "Müller",
                          "pan": "XXXX-XXXX-XXXX-9999"
                        },
                        "customer": {
                          "merchantCustomerId": "CUST0029876543",
                          "firstName": "Anna",
                          "lastName": "Müller",
                          "phoneNumber": "+493012345678",
                          "email": "anna.mueller@example.de"
                        },
                        "billAddress": {
                          "addressLine1": "Musterstrasse 123",
                          "addressLine2": "Apartment 4B",
                          "city": "Berlin",
                          "state": "BE",
                          "country": "DE",
                          "postalCode": "10115"
                        }
                      }
                    ]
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