# Query an acquiring refunds

Supports querying a single refund order using either the system order number or the merchant order number.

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
    "/open-api/v3/acquiring/refunds": {
      "get": {
        "tags": [
          "Query"
        ],
        "summary": "Query an acquiring refunds",
        "description": "Supports querying a single refund order using either the system order number or the merchant order number.",
        "operationId": "refundsQuery",
        "parameters": [
          {
            "name": "tradeNo",
            "in": "query",
            "required": true,
            "schema": {
              "maxLength": 64,
              "minLength": 10,
              "type": "string",
              "description": "Order number",
              "example": "202506100638470951564431961"
            }
          },
          {
            "name": "merchantTradeNo",
            "in": "query",
            "required": true,
            "schema": {
              "maxLength": 64,
              "minLength": 10,
              "type": "string",
              "description": "Merchant-generated order number, globally unique/idempotent",
              "example": "d7f9c511-9b7c-4a4c-a3eb-59a28b414d63"
            }
          }
        ],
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
                        "country": {
                          "type": "string",
                          "description": "Refund order country (required, length 2)"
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
                        "paymentMethod": {
                          "maxLength": 100,
                          "type": "string",
                          "description": "Payment method enums CARD,CRYPTO_CARD"
                        }
                      },
                      "description": "Refund order object",
                      "x-readme-ref-name": "AcquiringRefundQueryVO"
                    }
                  },
                  "x-readme-ref-name": "AcquiringRefundQueryResultVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "tradeNo": "TXN202508141030000001",
                    "merchantTradeNo": "ORD202508141030000001",
                    "amount": "99.99",
                    "currency": "USD",
                    "country": "US",
                    "orderStatus": "REFUNDED",
                    "orderType": "REFUND",
                    "paymentMethod": "CARD",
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