# Check a payout

Verifies the details of a payout request, including the amount, currency, beneficiary, rate, source of funds, and fee handling method, before execution.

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
    "/open-api/v3/payment/validate-parameters": {
      "post": {
        "tags": [
          "Payouts"
        ],
        "summary": "Check a payout",
        "description": "Verifies the details of a payout request, including the amount, currency, beneficiary, rate, source of funds, and fee handling method, before execution.",
        "operationId": "validate-parameters",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "amount",
                  "amountType",
                  "balanceId",
                  "clientTransactionId",
                  "feeMode",
                  "payeeId",
                  "rateId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the account."
                  },
                  "clientTransactionId": {
                    "type": "string",
                    "description": "Universally unique identifier (UUID v4) client transaction id. This key is utilized to ensure exactly-once execution of mutating requests.",
                    "format": "uuid"
                  },
                  "rateId": {
                    "type": "string",
                    "description": "Rate id"
                  },
                  "payeeId": {
                    "type": "string",
                    "description": "Beneficiary ID"
                  },
                  "balanceId": {
                    "type": "string",
                    "description": "A source of funds."
                  },
                  "memo": {
                    "type": "string",
                    "description": "Transfer remarks and remarks"
                  },
                  "reason": {
                    "type": "string",
                    "description": "Reason and purpose"
                  },
                  "amount": {
                    "type": "string",
                    "description": "Amount.",
                    "example": "200.0"
                  },
                  "amountType": {
                    "type": "string",
                    "description": "With the amount and currency, either the payment amount or the received amount can be used to verify the payout.",
                    "enum": [
                      "PAY",
                      "COLLECT"
                    ]
                  },
                  "feeMode": {
                    "type": "string",
                    "description": "Handling fee bearing method:\n- OUR: The payer bears all fees, and the beneficiary receives the full amount.\n- SHA: The payer and the beneficiary share the fees. The beneficiary will receive the amount minus the beneficiary bank's charges.\nNote: This field is mandatory for SWIFT transfers.\n",
                    "enum": [
                      "OUR",
                      "SHA"
                    ]
                  }
                },
                "x-readme-ref-name": "CheckPayoutParamReqDTO"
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
                        "clientTransactionId"
                      ],
                      "type": "object",
                      "properties": {
                        "clientTransactionId": {
                          "type": "string",
                          "description": "Universally unique identifier (UUID v4) client transaction id. This key is utilized to ensure exactly-once execution of mutating requests.",
                          "format": "uuid"
                        },
                        "id": {
                          "type": "string",
                          "description": "Pre check record ID"
                        },
                        "pass": {
                          "type": "boolean",
                          "description": "Check if it passes"
                        },
                        "detailMessage": {
                          "type": "string",
                          "description": "DetailMessage"
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "CheckPayoutParamRespDTO"
                    }
                  },
                  "x-readme-ref-name": "CheckPayoutRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "detailMessage": "",
                    "pass": "true",
                    "id": "1887797846103617537",
                    "clientTransactionId": "8cc1ee6d-9e8d-4087-a312-ae76e2b0d10b"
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