# Get a quotation

Retrieves a quotation including the transaction rate, associated fees, and relevant timestamps.

## Tutorial

Before using this API, please refer to the <Anchor label="Integration Guide" target="_blank" href="https://developer.interlace.money/docs/payout-quick-start#/">Integration Guide</Anchor> for sample workflows.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Business Transfer",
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
    "/open-api/v3/payment/quotations": {
      "get": {
        "tags": [
          "Payouts"
        ],
        "summary": "Get a quotation",
        "description": "Retrieves a quotation including the transaction rate, associated fees, and relevant timestamps.",
        "operationId": "quotations",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the account."
            }
          },
          {
            "name": "payeeId",
            "in": "query",
            "description": "Payee id.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Payee id."
            }
          },
          {
            "name": "fromCurrency",
            "in": "query",
            "description": "From currency.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "From currency.",
              "enum": [
                "CNH",
                "USD",
                "HKD",
                "GBP",
                "EUR",
                "AUD",
                "AED",
                "ILS",
                "CAD",
                "SGD",
                "MYR",
                "JPY",
                "IDR"
              ]
            }
          },
          {
            "name": "feeMethod",
            "in": "query",
            "description": "Handling fee bearing method:\n- OUR: The payer bears all fees, and the beneficiary receives the full amount.\n- SHA: The payer and the beneficiary share the fees. The beneficiary will receive the amount minus the beneficiary bank's charges.\nNote: This field is mandatory for SWIFT transfers.\n",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Handling fee bearing method:\n- OUR: The payer bears all fees, and the beneficiary receives the full amount.\n- SHA: The payer and the beneficiary share the fees. The beneficiary will receive the amount minus the beneficiary bank's charges.\nNote: This field is mandatory for SWIFT transfers.\n",
              "enum": [
                "OUR",
                "SHA"
              ]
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
                      "type": "string",
                      "description": "Error code",
                      "example": "400001"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message",
                      "example": "Invalid parameter"
                    },
                    "data": {
                      "required": [
                        "createTime",
                        "expirationTime",
                        "id",
                        "rate"
                      ],
                      "type": "object",
                      "properties": {
                        "id": {
                          "type": "string",
                          "description": "Unique ID generated for the entity."
                        },
                        "rate": {
                          "type": "string",
                          "description": "Transaction rate."
                        },
                        "fees": {
                          "type": "array",
                          "items": {
                            "required": [
                              "amount",
                              "currency",
                              "feeType"
                            ],
                            "type": "object",
                            "properties": {
                              "currency": {
                                "type": "string",
                                "description": "Currency code for the amount."
                              },
                              "amount": {
                                "type": "string",
                                "description": "Magnitude of the amount, in units of the currency, with a .",
                                "example": "3.14"
                              },
                              "feeType": {
                                "type": "integer",
                                "description": "Specifies the handling fee charged for the transaction.\n0: This field represents the handling fee charged by the platform for processing the transaction.\n",
                                "format": "int32",
                                "example": 0,
                                "default": 0,
                                "enum": [
                                  0
                                ]
                              }
                            },
                            "x-readme-ref-name": "PayoutMoneyBO"
                          }
                        },
                        "expirationTime": {
                          "type": "string",
                          "description": "Quotation expiration time.",
                          "format": "timestamp"
                        },
                        "createTime": {
                          "type": "string",
                          "description": "Quotation create time.",
                          "format": "timestamp"
                        }
                      },
                      "description": "Data",
                      "x-readme-ref-name": "Quotation"
                    }
                  },
                  "x-readme-ref-name": "QuotationRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "1887797846103617537",
                    "rate": "1.0000",
                    "fees": [
                      {
                        "amount": "2.00",
                        "currency": "USD",
                        "feeType": 0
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
                },
                "example": {
                  "code": "400001",
                  "message": "Invalid parameter"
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