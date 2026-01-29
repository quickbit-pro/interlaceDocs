# Get Account Balance

Get the balance wallet of business account

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Business Account",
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
    "/open-api/v3/business/accounts/balance": {
      "get": {
        "tags": [
          "Business Account"
        ],
        "summary": "Get Account Balance",
        "description": "Get the balance wallet of business account",
        "operationId": "business-account-balance",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account. ",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account. ",
              "format": "uuid"
            }
          },
          {
            "name": "currency",
            "in": "query",
            "description": "Currency code.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Currency code.",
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
            "name": "id",
            "in": "query",
            "description": "The UUID of the Balance ID.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the Balance ID.",
              "format": "uuid"
            }
          },
          {
            "name": "limit",
            "in": "query",
            "description": "Limits the number of items to be returned.",
            "required": false,
            "schema": {
              "maximum": 10,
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
                        "list",
                        "total"
                      ],
                      "type": "object",
                      "properties": {
                        "total": {
                          "type": "integer",
                          "description": "total number",
                          "format": "int64"
                        },
                        "list": {
                          "type": "array",
                          "description": "data list",
                          "items": {
                            "required": [
                              "accountId",
                              "available",
                              "createTime",
                              "currency",
                              "id",
                              "nickname",
                              "purpose",
                              "type"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "Unique balance ID generated for the entity."
                              },
                              "accountId": {
                                "type": "string",
                                "description": "The UUID of the Account."
                              },
                              "createTime": {
                                "type": "string",
                                "description": "The timestamp."
                              },
                              "nickname": {
                                "type": "string",
                                "description": "The nickname of the Business Account."
                              },
                              "purpose": {
                                "type": "string",
                                "description": "The purpose of the Business Account."
                              },
                              "type": {
                                "type": "integer",
                                "description": "    Sub-account type:\n    0: represents a regular bank account,\n    1: represents a InstaPay wallet\n",
                                "format": "int32"
                              },
                              "currency": {
                                "type": "string",
                                "description": "Currency code."
                              },
                              "available": {
                                "type": "string",
                                "description": "Available balance."
                              }
                            },
                            "description": "data list",
                            "x-readme-ref-name": "GlobalBalance"
                          }
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "GlobalSubAccountPageResponse"
                    }
                  },
                  "x-readme-ref-name": "GlobalSubAccountBalancePageRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": "c6c6e3c4-6114-4f73-ac39-a4ca3d67a525",
                        "accountId": "a78b8771-5329-4829-88ce-7db14b3b1d0b",
                        "available": "7942690.44",
                        "createTime": "1690369188994",
                        "nickname": "USD Account1",
                        "type": 0,
                        "purpose": "Open a new business account",
                        "currency": "USD"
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