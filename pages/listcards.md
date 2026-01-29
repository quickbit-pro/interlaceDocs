# List all cards

Fetch detailed information for cards. This includes card status, person card status, limits, and any other relevant data. But nothing sensitive.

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
    "/open-api/v3/card-list": {
      "get": {
        "tags": [
          "Card"
        ],
        "summary": "List all cards",
        "description": "Fetch detailed information for cards. This includes card status, person card status, limits, and any other relevant data. But nothing sensitive.",
        "operationId": "listCards",
        "parameters": [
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
          },
          {
            "name": "cardId",
            "in": "query",
            "description": "The UUID of the Card.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the Card.",
              "format": "uuid"
            }
          },
          {
            "name": "budgetId",
            "in": "query",
            "description": "The UUID of the budget.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the budget.",
              "format": "uuid"
            }
          },
          {
            "name": "cardholderId",
            "in": "query",
            "description": "The ID of the cardholder.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The ID of the cardholder."
            }
          },
          {
            "name": "label",
            "in": "query",
            "description": "Custom card label or tag",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Custom card label or tag"
            }
          },
          {
            "name": "referenceId",
            "in": "query",
            "description": "Optional filter parameter. When provided, only the card with the matching referenceId will be returned. This value corresponds to the unique identifier you assigned when creating the card.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Optional filter parameter. When provided, only the card with the matching referenceId will be returned. This value corresponds to the unique identifier you assigned when creating the card."
            }
          },
          {
            "name": "limit",
            "in": "query",
            "description": "Limits the number of items to be returned.",
            "required": false,
            "schema": {
              "maximum": 100,
              "minimum": 1,
              "type": "string",
              "description": "Limits the number of items to be returned.",
              "format": "number",
              "example": 10,
              "default": "10"
            },
            "example": 10
          },
          {
            "name": "page",
            "in": "query",
            "description": "The page to be returned, counting from 1 as the first page.",
            "required": false,
            "schema": {
              "minimum": 1,
              "type": "string",
              "description": "The page to be returned, counting from 1 as the first page.",
              "format": "number",
              "example": 1,
              "default": "1"
            },
            "example": 1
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
                        "list": {
                          "type": "array",
                          "description": "List of data items",
                          "items": {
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
                        "total": {
                          "type": "integer",
                          "description": "Total number of records",
                          "format": "int64"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "PageResourceCardResource"
                    }
                  },
                  "description": "card resources list",
                  "x-readme-ref-name": "CardListResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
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
                            "value": "5000",
                            "currency": "USD"
                          }
                        ]
                      }
                    ],
                    "total": 1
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
                  "code": "40000",
                  "message": "Invalid card id"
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