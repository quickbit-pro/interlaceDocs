# List balance objects

Retrieve all balance-holding objects under your Infinity Account, including Infinity Account, budgets, and prepaid cards.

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
    "/open-api/v3/cards/wallets": {
      "get": {
        "tags": [
          "Common"
        ],
        "summary": "List balance objects",
        "description": "Retrieve all balance-holding objects under your Infinity Account, including Infinity Account, budgets, and prepaid cards.",
        "operationId": "getBalances",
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
            "name": "balanceId",
            "in": "query",
            "description": "The ID of the balance object.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The ID of the balance object.",
              "format": "uuid"
            }
          },
          {
            "name": "objectType",
            "in": "query",
            "description": "Specifies the type of balance object. Object type: 0-Infinity Account balance，1-budget balance，2-prepaid card balance",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Specifies the type of balance object. Object type: 0-Infinity Account balance，1-budget balance，2-prepaid card balance",
              "example": 0,
              "enum": [
                "0",
                "1",
                "2"
              ]
            },
            "example": 0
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
              "default": "100"
            },
            "example": 10
          },
          {
            "name": "page",
            "in": "query",
            "description": "The page to be returned, counting from 0 as the first page.",
            "required": false,
            "schema": {
              "minimum": 1,
              "type": "string",
              "description": "The page to be returned, counting from 0 as the first page.",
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
                            "required": [
                              "accountId",
                              "available",
                              "currency",
                              "id",
                              "objectType",
                              "walletType"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "Unique ID generated for the entity",
                                "example": "1f74664d-7680-4038-ac0f-16e62d7d0372"
                              },
                              "accountId": {
                                "type": "string",
                                "description": "The UUID of the Account",
                                "example": "1f74664d-7680-4038-ac0f-16e62d7d0372"
                              },
                              "createTime": {
                                "type": "string",
                                "description": "Creation time",
                                "example": "1755498145103"
                              },
                              "currency": {
                                "type": "string",
                                "description": "Currency code. Example: USD, EUR, CNY",
                                "example": "USD"
                              },
                              "available": {
                                "type": "string",
                                "description": "Available balance",
                                "example": "12.03"
                              },
                              "walletType": {
                                "type": "string",
                                "description": "Specifies the type of balance object. Object type: 0-Infinity Account balance，1-budget balance，2-prepaid card balance",
                                "example": "0",
                                "enum": [
                                  "0",
                                  "1",
                                  "2"
                                ]
                              },
                              "objectType": {
                                "type": "string",
                                "description": "Specifies the type of balance object. Object type: 0-Infinity Account balance，1-budget balance，2-prepaid card balance",
                                "example": "0",
                                "enum": [
                                  "0",
                                  "1",
                                  "2"
                                ]
                              }
                            },
                            "description": "卡钱包资源实体",
                            "x-readme-ref-name": "CardWalletResource"
                          }
                        },
                        "total": {
                          "type": "integer",
                          "description": "Total number of records",
                          "format": "int64"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "PageResourceCardWalletResource"
                    }
                  },
                  "description": "card wallet resources page",
                  "x-readme-ref-name": "CardWalletPageResource"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": "92826c47-d1cd-475a-a131-81229b4b6814",
                        "accountId": "9f033297-7027-4039-aa1c-b5184586d6cc",
                        "createTime": "1736938719118",
                        "currency": "USD",
                        "walletType": 2,
                        "objectType": 2,
                        "available": "12.03"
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
                  "code": 40000,
                  "message": "Invalid id"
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