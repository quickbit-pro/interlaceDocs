# Delete Card

Deleted cards cannot be restored.
- For prepaid cards, any remaining balance will be automatically transferred to the Infinity Account.
- If a refund is issued after the card has been deleted, the refunded amount will be transferred to the Infinity Account on a T+1 basis.
- For budget cards, any refund that occurs after deletion will continue to be credited back to the original budget.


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
    "/open-api/v3/cards/{id}": {
      "delete": {
        "tags": [
          "Card"
        ],
        "summary": "Delete Card",
        "description": "Deleted cards cannot be restored.\n- For prepaid cards, any remaining balance will be automatically transferred to the Infinity Account.\n- If a refund is issued after the card has been deleted, the refunded amount will be transferred to the Infinity Account on a T+1 basis.\n- For budget cards, any refund that occurs after deletion will continue to be credited back to the original budget.\n",
        "operationId": "removeCard",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "card id",
            "required": true,
            "schema": {
              "type": "string",
              "description": "card id"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "accountId"
                  }
                },
                "x-readme-ref-name": "CardRequest"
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
                        "id": {
                          "type": "string",
                          "description": "Unique identifier of the card"
                        },
                        "accountId": {
                          "type": "string",
                          "description": "Account ID"
                        },
                        "status": {
                          "type": "string",
                          "description": "Card status. Values: INACTIVE,CONTROL,ACTIVE,PENDING,FROZEN"
                        },
                        "currency": {
                          "type": "string",
                          "description": "Currency code"
                        },
                        "bin": {
                          "type": "string",
                          "description": "Card BIN (Bank Identification Number)"
                        },
                        "userName": {
                          "type": "string",
                          "description": "User name"
                        },
                        "createTime": {
                          "type": "string",
                          "description": "Card creation time"
                        },
                        "cardLastFour": {
                          "type": "string",
                          "description": "Last four digits of the card number"
                        },
                        "billingAddress": {
                          "type": "object",
                          "properties": {
                            "addressLine1": {
                              "type": "string",
                              "description": "First line of the address"
                            },
                            "addressLine2": {
                              "type": "string",
                              "description": "Second line of the address"
                            },
                            "city": {
                              "type": "string",
                              "description": "City"
                            },
                            "country": {
                              "type": "string",
                              "description": "Country"
                            },
                            "postalCode": {
                              "type": "string",
                              "description": "Postal code"
                            },
                            "state": {
                              "type": "string",
                              "description": "State"
                            }
                          },
                          "description": "Card address",
                          "x-readme-ref-name": "AddressResource"
                        },
                        "label": {
                          "type": "string",
                          "description": "Card label"
                        },
                        "balanceId": {
                          "type": "string",
                          "description": "Balance ID"
                        },
                        "budgetId": {
                          "type": "string",
                          "description": "Budget ID (Only for Budget Card)"
                        },
                        "cardholderId": {
                          "type": "string",
                          "description": "Cardholder ID"
                        },
                        "referenceId": {
                          "type": "string",
                          "description": "A unique identifier assigned by you for each card. This value must be unique per card request and will be used later to query or track the corresponding card."
                        },
                        "cardMode": {
                          "type": "string",
                          "description": "Card mode. Example: VIRTUAL_CARD",
                          "enum": [
                            "PHYSICAL_CARD",
                            "VIRTUAL_CARD"
                          ]
                        },
                        "transactionLimits": {
                          "type": "array",
                          "description": "Limit information",
                          "items": {
                            "type": "object",
                            "properties": {
                              "type": {
                                "type": "string",
                                "description": "Type of card spending limit. The quota will reset at 00:00 (GMT+8). Values: DAY,WEEK,MONTH,QUARTER,YEAR,LIFETIME,TRANSACTION,NA"
                              },
                              "value": {
                                "type": "string",
                                "description": "Card spending limit amount"
                              },
                              "currency": {
                                "type": "string",
                                "description": "Currency code"
                              }
                            },
                            "description": "Limit information",
                            "x-readme-ref-name": "TransactionLimitsResource"
                          }
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "CardResource"
                    }
                  },
                  "description": "card resources",
                  "x-readme-ref-name": "CardResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "d8eda079-6ba7-409e-99c8-ab5f83566fbd",
                    "accountId": "78ad30f2-5794-47c7-b413-62cc599ab203",
                    "userName": "John Doe",
                    "currency": "USD",
                    "bin": "411111",
                    "status": "ACTIVE",
                    "cardLastFour": "4567",
                    "label": "Personal Visa",
                    "balanceId": "0d13f168-339b-4b74-a412-07a6ababcd9c",
                    "budgetId": "c0598084-16d9-4426-b98e-382166afb0eb",
                    "cardholderId": "1963922322985988097",
                    "referenceId": "78ad30f2-5794-47r6-b413-62gh699ab203",
                    "createTime": "1710813276127",
                    "billingAddress": {
                      "addressLine1": "123 Main Street",
                      "addressLine2": "Apt 4B",
                      "city": "New York",
                      "state": "NY",
                      "country": "US",
                      "postalCode": "10001"
                    },
                    "transactionLimits": [
                      {
                        "type": "LIFETIME",
                        "value": "5000.00",
                        "currency": "USD"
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