# Update a budget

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
    "/open-api/v3/budgets/{id}": {
      "patch": {
        "tags": [
          "Budgets"
        ],
        "summary": "Update a budget",
        "operationId": "updateBudget",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The UUID of the budget.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the budget.",
              "format": "uuid"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "name"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the account.",
                    "format": "uuid"
                  },
                  "name": {
                    "maxLength": 100,
                    "minLength": 1,
                    "type": "string",
                    "description": "Budget name."
                  }
                },
                "x-readme-ref-name": "UpdateBudgetReqDTO"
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
                  },
                  "description": "budget resources",
                  "x-readme-ref-name": "BudgetResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "e9561c9f-a7f6-4356-b2fe-4a4984c33c01",
                    "accountId": "c83929c5-4ff3-42d4-af6d-56043022ebad",
                    "createTime": "1758005368531",
                    "name": "test name11222322222333",
                    "balance": {
                      "id": "a95b3d17-c8a4-4036-9898-13123d47c79f",
                      "available": "0.00000000",
                      "currency": "USD"
                    },
                    "status": "ACTIVE"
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