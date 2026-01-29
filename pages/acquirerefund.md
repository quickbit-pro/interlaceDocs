# Create an acquiring refunds

 A transaction is eligible for a refund only after it has been successfully paid.
 Multiple partial refunds are allowed, but the total refunded amount must not exceed the original transaction amount.
 For multiple partial refunds, only one refund request for the same transaction may be in progress at any given time;
 the next refund can only be initiated after the current one has been completed.


This is a synchronous issuance API. Upon successful order issuance, the API will immediately return the [Acquiring Refund Result Resource](https://developer.interlace.money/v3.0/docs/acquiring#acquiring-refund-response-resource) (including core order information such as order number, amount, and initial status).

In addition, if the order status changes subsequently (e.g., from READY to PAID, FAILED, or REFUNDED), the system will send a webhook notification to the merchant’s pre-configured webhook endpoint. The notification payload follows the structure defined in the [Acquiring Order Webhook Data  Resource](https://developer.interlace.money/v3.0/docs/acquiring#acquiring-order-webhook-data-resource).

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
      "name": "Refunds",
      "description": "Acquiring refunds related APIs"
    }
  ],
  "paths": {
    "/open-api/v3/acquiring/refunds": {
      "post": {
        "tags": [
          "Refunds"
        ],
        "summary": "Create an acquiring refunds",
        "description": " A transaction is eligible for a refund only after it has been successfully paid.\n Multiple partial refunds are allowed, but the total refunded amount must not exceed the original transaction amount.\n For multiple partial refunds, only one refund request for the same transaction may be in progress at any given time;\n the next refund can only be initiated after the current one has been completed.\n",
        "operationId": "acquireRefund",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "amount",
                  "merchantTradeNo",
                  "reason",
                  "sourceMerchantTradeNo"
                ],
                "type": "object",
                "properties": {
                  "merchantTradeNo": {
                    "maxLength": 64,
                    "minLength": 10,
                    "type": "string",
                    "description": "Merchant-generated order number, globally unique/idempotent",
                    "example": "d7f9c511-9b7c-4a4c-a3eb-59a28b414d63"
                  },
                  "sourceMerchantTradeNo": {
                    "maxLength": 64,
                    "minLength": 10,
                    "type": "string",
                    "description": "Merchant Order Number of the Source Order",
                    "example": "202506100638470951564431961"
                  },
                  "amount": {
                    "pattern": "^\\d+(\\.\\d{1,6})?$",
                    "type": "string",
                    "description": "Order amount in string format, up to 6 decimal places",
                    "example": "10.0"
                  },
                  "reason": {
                    "maxLength": 100,
                    "minLength": 1,
                    "type": "string",
                    "description": "Reason for Refund",
                    "example": "out of stock"
                  }
                },
                "x-readme-ref-name": "AcquiringPaymentRefundReqDTO"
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
                        "tradeNo": {
                          "type": "string",
                          "description": "Refund order number"
                        },
                        "merchantTradeNo": {
                          "type": "string",
                          "description": "Merchant refund order number"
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
                          "description": "Refund order creation time"
                        },
                        "completeTime": {
                          "type": "string",
                          "description": "Refund order completion time"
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
                        "description": {
                          "type": "string",
                          "description": "Merchant-provided information, will be returned as-is"
                        }
                      },
                      "description": "Refund order object",
                      "x-readme-ref-name": "AcquiringPaymentRefundVO"
                    }
                  },
                  "x-readme-ref-name": "AcquiringPaymentRefundResultVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "tradeNo": "202508141030000001",
                    "merchantTradeNo": "ORD202508141030000001",
                    "amount": "99.99",
                    "currency": "USD",
                    "country": "US",
                    "orderStatus": "REFUNDING",
                    "orderType": "REFUND",
                    "createTime": "1755268200000",
                    "completeTime": "1755268280000",
                    "merchant": {
                      "subMerchantId": "189169879321"
                    }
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