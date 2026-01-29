# Cancel a payment order

Cancel an existing payment order. This interface can be called to cancel the payment
for non-card payment scenarios or other cases when the payment is not completed.
After cancellation is completed, the status will change to canceled, and the original
payment link (including checkout page and iframe mode) will become invalid and
cannot be used for payment anymore.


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
    "/open-api/v3/acquiring/payments/cancel": {
      "post": {
        "tags": [
          "Payments"
        ],
        "summary": "Cancel a payment order",
        "description": "Cancel an existing payment order. This interface can be called to cancel the payment\nfor non-card payment scenarios or other cases when the payment is not completed.\nAfter cancellation is completed, the status will change to canceled, and the original\npayment link (including checkout page and iframe mode) will become invalid and\ncannot be used for payment anymore.\n",
        "operationId": "cancelPayment",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "merchantTradeNo"
                ],
                "type": "object",
                "properties": {
                  "merchantTradeNo": {
                    "maxLength": 64,
                    "minLength": 10,
                    "type": "string",
                    "description": "Merchant trade number to be cancelled, globally unique/idempotent",
                    "example": "d7f9c511-9b7c-4a4c-a3eb-59a28b414d63"
                  },
                  "reason": {
                    "maxLength": 255,
                    "type": "string",
                    "description": "Cancellation reason",
                    "example": "Customer request"
                  }
                },
                "x-readme-ref-name": "AcquiringPaymentCancelReqDTO"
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
                        }
                      },
                      "description": "Payment order object",
                      "x-readme-ref-name": "AcquiringPaymentCancelVO"
                    }
                  },
                  "x-readme-ref-name": "AcquiringPaymentCancelResultVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "tradeNo": "202508141030000001",
                    "merchantTradeNo": "ORD202508141030000001",
                    "amount": "99.99",
                    "currency": "USD",
                    "orderStatus": "CANCELED",
                    "orderType": "PAYMENT",
                    "createTime": "1755264600000",
                    "completeTime": "1755264680000"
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