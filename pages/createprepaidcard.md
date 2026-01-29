# Create Prepaid Card

This is a synchronous API that supports issuing only one card per call.

> Before invoking this API:
>
> 1. Call the “[Get Card BIN](https://developer.interlace.money/v3.0/reference/getcardbins)” API.
> 2. Call the “[Create Cardholder](https://developer.interlace.money/v3.0/reference/createcardholder)” API.

This is a synchronous card issuance API. If the card is issued successfully, it will return the [Card](https://developer.interlace.money/v3.0/docs/infinity-card#card-resource)  resource.

***

## Card Issuance Tutorials

| Mode                        | Documentation Link                                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MoR Mode - Business Use     | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/card-issuance-integration-for-mor-mode-business-use#/">View Docs</Anchor>                                      |
| MoR Mode - Consumer Use     | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-mor-mode-consumer-use#/">View Docs</Anchor>     |
| Gateway Mode - Business Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-business-use#/">View Docs</Anchor> |
| Gateway Mode - Consumer Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-consumer-use#/">View Docs</Anchor> |
| Distributor                 | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/distributor-api-integration#/">View Docs</Anchor>                             |
| Issuing Physical Cards      | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/issuing-physical-cards#/">View Docs</Anchor>                                                                   |

<br />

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
    "/open-api/v3/prepaid-card": {
      "post": {
        "tags": [
          "Card"
        ],
        "summary": "Create Prepaid Card",
        "operationId": "createPrepaidCard",
        "parameters": [
          {
            "name": "Idempotency-Key",
            "in": "header",
            "description": "Universally unique identifier idempotency key. This key is utilized to ensure exactly-once execution of mutating requests.",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "title": "Create Prepaid Card",
                "required": [
                  "accountId",
                  "binId",
                  "cardMode",
                  "cardholderId",
                  "referenceId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account.",
                    "format": "uuid"
                  },
                  "binId": {
                    "type": "string",
                    "description": "The Id of the bin."
                  },
                  "cardMode": {
                    "type": "string",
                    "description": "Card mode. Example: VIRTUAL_CARD",
                    "enum": [
                      "PHYSICAL_CARD",
                      "VIRTUAL_CARD"
                    ]
                  },
                  "useType": {
                    "type": "string",
                    "description": "Custom use type. Example: Online advertising"
                  },
                  "label": {
                    "type": "string",
                    "description": "Custom card label or tag"
                  },
                  "cardholderId": {
                    "type": "string",
                    "description": "cardholder id"
                  },
                  "physicalCardDesignId": {
                    "type": "string",
                    "description": "Physical Card Design ID."
                  },
                  "referenceId": {
                    "type": "string",
                    "description": "A unique identifier assigned by you for each card. This value must be unique per card request and will be used later to query or track the corresponding card."
                  }
                },
                "description": "Create Prepaid Card",
                "x-readme-ref-name": "CreatePrepaidCardReqDTO"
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
                    "cardholderId": "1963922322985988097",
                    "createTime": "1710813276127",
                    "referenceId": "78ad30f2-5794-47r6-b413-62gh699ab203",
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