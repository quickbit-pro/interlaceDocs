# Delete a budget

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
      "delete": {
        "tags": [
          "Budgets"
        ],
        "summary": "Delete a budget",
        "operationId": "removeBudget",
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
                  "accountId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the account.",
                    "format": "uuid"
                  }
                },
                "x-readme-ref-name": "DeleteBudgetReqDTO"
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
                    "id": "35405282-c2dd-4807-8847-8a8430c4eea7",
                    "accountId": "c83929c5-4ff3-42d4-af6d-56043022ebad",
                    "createTime": "1758005157581",
                    "name": "cccxxxcccc",
                    "balance": {
                      "id": "3814f25a-e293-4795-bfda-9f4b0d089662",
                      "available": "0.00000000",
                      "currency": "USD"
                    },
                    "status": "INACTIVE"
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