# List all budgets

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
    "/open-api/v3/budgets": {
      "get": {
        "tags": [
          "Budgets"
        ],
        "summary": "List all budgets",
        "operationId": "getBudgets",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the account.",
              "format": "uuid"
            }
          },
          {
            "name": "id",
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
                              "balance",
                              "createTime",
                              "id",
                              "name",
                              "status"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "The UUID of the budget."
                              },
                              "accountId": {
                                "type": "string",
                                "description": "The UUID of the account."
                              },
                              "createTime": {
                                "type": "string",
                                "description": "Creation time timestamp.",
                                "format": "timestamp"
                              },
                              "name": {
                                "type": "string",
                                "description": "Budget name."
                              },
                              "balance": {
                                "required": [
                                  "available",
                                  "currency",
                                  "id"
                                ],
                                "type": "object",
                                "properties": {
                                  "id": {
                                    "type": "string",
                                    "description": "The UUID of the Balance."
                                  },
                                  "available": {
                                    "type": "string",
                                    "description": "Available balance."
                                  },
                                  "currency": {
                                    "type": "string",
                                    "description": "The currency of the Balance."
                                  }
                                },
                                "description": "The Balance of the Budget.",
                                "x-readme-ref-name": "BudgetBalance"
                              },
                              "status": {
                                "type": "string",
                                "description": "Budget status.",
                                "enum": [
                                  "ACTIVE",
                                  "INACTIVE",
                                  "FROZEN"
                                ]
                              }
                            },
                            "description": "Returned data",
                            "x-readme-ref-name": "Budget"
                          }
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "BudgetPageResponse"
                    }
                  },
                  "x-readme-ref-name": "BudgetPageRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "total": "17",
                    "list": [
                      {
                        "id": "54d5137f-a9cb-4112-a2d2-6f8836a52b86",
                        "accountId": "27b770ec-37a5-44ce-9810-6d6a40ef69d9",
                        "createTime": "1755674046913",
                        "name": "test0015",
                        "balance": {
                          "id": "0382c8be-4ba0-43f3-8a7c-8342d84346fc",
                          "available": "0.00000000",
                          "currency": "USD"
                        },
                        "status": "ACTIVE"
                      },
                      {
                        "id": "c3d128a5-b101-438a-9a9b-2a250722fc09",
                        "accountId": "27b770ec-37a5-44ce-9810-6d6a40ef69d9",
                        "createTime": "1715052191701",
                        "name": "12345",
                        "balance": {
                          "id": "43b22083-39f9-4122-845f-0b29b931b14b",
                          "available": "0.00000000",
                          "currency": "USD"
                        },
                        "status": "INACTIVE"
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