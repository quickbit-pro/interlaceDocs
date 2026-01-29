# Create a new sell order

Creates a new sell order in the system.

This endpoint allows partners to initiate a sell order by providing
required details such as currency, amount, and payment information.
Upon successful creation, an order ID and related information will be returned.


# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "SCAN TO PAY",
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
  "paths": {
    "/open-api/v3/scan2pay/orders/sell": {
      "post": {
        "tags": [
          "Orders"
        ],
        "summary": "Create a new sell order",
        "description": "Creates a new sell order in the system.\n\nThis endpoint allows partners to initiate a sell order by providing\nrequired details such as currency, amount, and payment information.\nUpon successful creation, an order ID and related information will be returned.\n",
        "operationId": "orders-create-sell-order",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "country",
                  "fiatAmount",
                  "fiatCurrency",
                  "merchantCustomerId",
                  "merchantTradeNo",
                  "qrContent"
                ],
                "type": "object",
                "properties": {
                  "merchantTradeNo": {
                    "maxLength": 64,
                    "minLength": 10,
                    "type": "string",
                    "description": "Merchant generated order number, globally unique / idempotent",
                    "example": "MERCHANT_ORDER_20250120123456789"
                  },
                  "fiatAmount": {
                    "type": "string",
                    "description": "Order amount in string format, maximum 6 decimal places",
                    "example": "100.5"
                  },
                  "fiatCurrency": {
                    "maxLength": 4,
                    "minLength": 3,
                    "type": "string",
                    "description": "Order currency",
                    "example": "VND",
                    "enum": [
                      "VND",
                      "THB"
                    ]
                  },
                  "country": {
                    "maxLength": 2,
                    "minLength": 2,
                    "type": "string",
                    "description": "Order country",
                    "example": "VN",
                    "enum": [
                      "VN",
                      "TH"
                    ]
                  },
                  "qrContent": {
                    "type": "string",
                    "description": "QR code content",
                    "example": "00020101021226600010com.vnpay..."
                  },
                  "merchantCustomerId": {
                    "type": "string",
                    "description": "Customer ID",
                    "example": "1986466477083709441"
                  }
                },
                "x-readme-ref-name": "CreateSellOrderReqDTO"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "success",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Business code, 000000 means success",
                      "example": "000000"
                    },
                    "message": {
                      "type": "string",
                      "description": "Message description",
                      "example": "success"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "tradeNo": {
                          "type": "string",
                          "description": "Qbit generated order number, globally unique / idempotent",
                          "example": "1965738216225083393"
                        },
                        "merchantTradeNo": {
                          "type": "string",
                          "description": "Merchant generated order number, globally unique / idempotent",
                          "example": "1990313394997170176"
                        },
                        "fiatAmount": {
                          "type": "number",
                          "description": "Order amount in string format, maximum 6 decimal places",
                          "example": 100.5
                        },
                        "fiatCurrency": {
                          "type": "string",
                          "description": "Order currency",
                          "example": "VND",
                          "enum": [
                            "VND",
                            "THB"
                          ]
                        },
                        "country": {
                          "type": "string",
                          "description": "Order country",
                          "example": "VN",
                          "enum": [
                            "VN",
                            "TH"
                          ]
                        },
                        "qrData": {
                          "type": "object",
                          "description": "QR code data"
                        },
                        "merchantCustomerId": {
                          "type": "string",
                          "description": "Customer ID",
                          "example": "1990313394997170176"
                        },
                        "status": {
                          "type": "string",
                          "description": "Order status",
                          "example": "READY",
                          "enum": [
                            "READY",
                            "CLEARING",
                            "PENDING",
                            "PAID",
                            "FAILED"
                          ]
                        },
                        "description": {
                          "type": "string",
                          "description": "Description",
                          "example": "Sell order description"
                        },
                        "createTime": {
                          "type": "string",
                          "description": "Create time (milliseconds)",
                          "example": "1732636500000"
                        },
                        "completeTime": {
                          "type": "string",
                          "description": "Complete time (milliseconds)",
                          "example": "1732636500000"
                        },
                        "type": {
                          "type": "string",
                          "description": "Payment type",
                          "example": "PAYMENT",
                          "enum": [
                            "PAYMENT"
                          ]
                        },
                        "statusCode": {
                          "type": "string",
                          "description": "Error code returned to merchant (currently returned by third party)",
                          "example": "SUCCESS"
                        },
                        "statusMsg": {
                          "type": "string",
                          "description": "Error message returned to merchant (currently returned by third party)",
                          "example": "Transaction completed successfully"
                        }
                      },
                      "description": "Response data, null if error",
                      "x-readme-ref-name": "CreateSellOrderRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiResultCreateSellOrderRespDTO"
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
                      "type": "string",
                      "description": "Error code",
                      "example": "400001"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message",
                      "example": "Invalid parameter"
                    }
                  },
                  "x-readme-ref-name": "ErrorResult"
                }
              }
            }
          }
        },
        "security": [
          {
            "ApiKeyAuth": []
          }
        ]
      }
    }
  },
  "components": {
    "securitySchemes": {
      "ApiKeyAuth": {
        "type": "apiKey",
        "description": "API Key",
        "name": "x-access-token",
        "in": "header"
      }
    }
  }
}
```