# Get Card Summary

### This API can be used to

1. Retrieve the card balance or available credit.
2. Retrieve the configured transaction limit for a budget card.
3. Retrieve the card's cumulative consumption, refund, and reversal amounts.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Infinity Card",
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
    "/open-api/v3/cards/{id}/card-summary": {
      "get": {
        "tags": [
          "Card"
        ],
        "summary": "Get Card Summary",
        "operationId": "cardSummary",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "Card unique identifier (UUID).",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account.",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Return code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "cardId": {
                          "type": "string",
                          "description": "Card ID"
                        },
                        "accountId": {
                          "type": "string",
                          "description": "Account ID"
                        },
                        "balance": {
                          "type": "object",
                          "properties": {
                            "id": {
                              "type": "string",
                              "description": "Balance ID"
                            },
                            "available": {
                              "type": "string",
                              "description": "Available balance"
                            },
                            "currency": {
                              "type": "string",
                              "description": "Currency code (e.g., USD, EUR)"
                            }
                          },
                          "description": "Balance information",
                          "x-readme-ref-name": "Balance"
                        },
                        "status": {
                          "type": "string",
                          "description": "Card status. Values: INACTIVE,CONTROL,ACTIVE,PENDING,FROZEN"
                        },
                        "statistics": {
                          "required": [
                            "authorizationFee"
                          ],
                          "type": "object",
                          "properties": {
                            "consumption": {
                              "type": "string",
                              "description": "Consumption amount"
                            },
                            "reversal": {
                              "type": "string",
                              "description": "Reversal amount"
                            },
                            "reversalFee": {
                              "type": "string",
                              "description": "Reversal fee"
                            },
                            "refund": {
                              "type": "string",
                              "description": "Refund amount"
                            },
                            "refundFee": {
                              "type": "string",
                              "description": "Refund fee"
                            },
                            "netConsumption": {
                              "type": "string",
                              "description": "Net consumption = consumption - (reversal - reversalFee) - (refund - refundFee) + authorizationFee"
                            },
                            "authorizationFee": {
                              "type": "string",
                              "description": "Authorization fee.",
                              "format": "number",
                              "example": "0"
                            },
                            "currency": {
                              "type": "string",
                              "description": "Currency code (e.g., USD, EUR)"
                            }
                          },
                          "description": "Statistics information",
                          "x-readme-ref-name": "Statistics"
                        },
                        "velocityControl": {
                          "type": "object",
                          "properties": {
                            "type": {
                              "type": "string",
                              "description": "Transaction limit type",
                              "enum": [
                                "DAY",
                                "WEEK",
                                "MONTH",
                                "QUARTER",
                                "YEAR",
                                "LIFETIME",
                                "TRANSACTION",
                                "NA"
                              ]
                            },
                            "limit": {
                              "type": "string",
                              "description": "Transaction limit value"
                            },
                            "available": {
                              "type": "string",
                              "description": "Remaining Limit"
                            }
                          },
                          "description": "Transaction velocity control information",
                          "x-readme-ref-name": "VelocityControl"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "CardSummaryResource"
                    }
                  },
                  "description": "Card Summary Resource",
                  "x-readme-ref-name": "CardSuumaryResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "cardId": "d8eda079-6ba7-409e-99c8-ab5f83566fbd",
                    "accountId": "78ad30f2-5794-47c7-b413-62cc599ab203",
                    "status": "ACTIVE",
                    "balance": {
                      "id": "0d13f168-339b-4b74-a412-07a6ababcd9c",
                      "available": "1000.00",
                      "currency": "USD"
                    },
                    "statistics": {
                      "consumption": "500.00",
                      "reversal": "50.00",
                      "reversalFee": "1.00",
                      "refund": "20.00",
                      "refundFee": "0.50",
                      "netConsumption": "428.50",
                      "currency": "USD"
                    },
                    "velocityControl": {
                      "type": "DAY",
                      "limit": "2000.00",
                      "available": "300.00"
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
                  "code": "40001",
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