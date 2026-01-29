# Get budget transactions list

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
    "/open-api/v3/budgets/transactions": {
      "get": {
        "tags": [
          "Budgets"
        ],
        "summary": "Get budget transactions list",
        "operationId": "getBudgetTransactionList",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "description": "The UUID of the transaction.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the transaction.",
              "format": "uuid"
            }
          },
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
            "name": "clientTransactionId",
            "in": "query",
            "description": "User-provided custom transaction ID.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "User-provided custom transaction ID."
            }
          },
          {
            "name": "cardReferenceId",
            "in": "query",
            "description": "This value corresponds to the unique identifier you assigned when creating the card.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "This value corresponds to the unique identifier you assigned when creating the card."
            }
          },
          {
            "name": "startTime",
            "in": "query",
            "description": "Transaction start time.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Transaction start time.",
              "format": "timestamp"
            }
          },
          {
            "name": "endTime",
            "in": "query",
            "description": "Transaction end time.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Transaction end time.",
              "format": "timestamp"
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
                              "amount",
                              "budgetId",
                              "clientTransactionId",
                              "createTime",
                              "fee",
                              "feeDetails",
                              "id",
                              "status",
                              "transactionDisplayId"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "The UUID of the transaction."
                              },
                              "accountId": {
                                "type": "string",
                                "description": "The UUID of the account."
                              },
                              "budgetId": {
                                "type": "string",
                                "description": "The UUID of the budget."
                              },
                              "cardId": {
                                "type": "string",
                                "description": "The UUID of the card."
                              },
                              "amount": {
                                "type": "string",
                                "description": "Transaction amount"
                              },
                              "fee": {
                                "type": "string",
                                "description": "Transaction fee"
                              },
                              "feeDetails": {
                                "type": "array",
                                "description": "Transaction feeDetails",
                                "items": {
                                  "type": "object",
                                  "properties": {
                                    "amount": {
                                      "type": "string",
                                      "description": "Amount"
                                    },
                                    "currency": {
                                      "type": "string",
                                      "description": "Currency code"
                                    },
                                    "feeType": {
                                      "type": "string",
                                      "description": "Fee Type: 0:Platform Settlement Fee, 1:Apple Pay Fee, 2:ATM Withdrawal Fee, 3:Reversal Fee, 4:Refund Fee"
                                    }
                                  },
                                  "description": "Transaction feeDetails",
                                  "x-readme-ref-name": "FeeDetail"
                                }
                              },
                              "clientTransactionId": {
                                "type": "string",
                                "description": "User-provided custom transaction ID."
                              },
                              "transactionDisplayId": {
                                "type": "string",
                                "description": "Transaction displayId"
                              },
                              "merchantName": {
                                "type": "string",
                                "description": "Merchant name"
                              },
                              "mcc": {
                                "type": "string",
                                "description": "Merchant category code (MCC) ,exists in consumer transactions."
                              },
                              "mccCategory": {
                                "type": "string",
                                "description": "Industry category of MCC,exists in consumer transactions."
                              },
                              "merchantCity": {
                                "type": "string",
                                "description": "Merchant city,exists in consumer transactions."
                              },
                              "merchantCountry": {
                                "type": "string",
                                "description": "Merchant country,exists in consumer transactions."
                              },
                              "merchantState": {
                                "type": "string",
                                "description": "Merchant state/province,exists in consumer transactions."
                              },
                              "merchantZipcode": {
                                "type": "string",
                                "description": "Merchant postal code,exists in consumer transactions."
                              },
                              "merchantMid": {
                                "type": "string",
                                "description": "Merchant identification number (MID),exists in consumer transactions."
                              },
                              "transactionCurrency": {
                                "type": "string",
                                "description": "Original transaction currency"
                              },
                              "transactionAmount": {
                                "type": "string",
                                "description": "Original transaction amount"
                              },
                              "type": {
                                "type": "string",
                                "description": "Transaction type: 0:TransferIn, 1:TransferOut, 2:CreateCardFee, 3:Consumption, 4:Refund, 5:FeeCredit, 6:Fee_Consumption, 7:Declined_Fee, 8:Reversal"
                              },
                              "status": {
                                "type": "string",
                                "description": "Transaction status"
                              },
                              "createTime": {
                                "type": "string",
                                "description": "Transaction time timestamp.",
                                "format": "timestamp"
                              },
                              "detail": {
                                "type": "string",
                                "description": "Transaction detail"
                              },
                              "businessCodeList": {
                                "type": "array",
                                "description": "Business code identifiers. The complete list of supported business codes and their meanings can be found in the [Business Code Reference](https://developer.interlace.money/docs/card-business-code-reference).",
                                "items": {
                                  "type": "integer",
                                  "description": "Business code identifiers. The complete list of supported business codes and their meanings can be found in the [Business Code Reference](https://developer.interlace.money/docs/card-business-code-reference).",
                                  "format": "int32"
                                }
                              },
                              "direction": {
                                "type": "integer",
                                "description": "Transaction direction: 1 - Credit (incoming funds), 2 - Debit (outgoing funds)",
                                "format": "int32"
                              }
                            },
                            "description": "Returned data",
                            "x-readme-ref-name": "BudgetTransaction"
                          }
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "BudgetTransactionPageResponse"
                    }
                  },
                  "x-readme-ref-name": "BudgetTransactionPageRespDTO"
                },
                "example": "{\n    \"code\": \"000000\",\n    \"message\": \"success\",\n    \"data\": {\n        \"total\": \"256\",\n        \"list\": [\n            {\n                \"id\": \"be0d283e-7938-46cf-9983-b343da62f16e\",\n                \"accountId\": \"ba0a5c6d-ee96-4c44-82f1-dc306d325d8e\",\n                \"budgetId\": \"3a815742-f88a-48e2-8379-d8b98d98e025\",\n                \"amount\": \"1.1\",\n                \"fee\": \"0\",\n                \"feeDetails\": [],\n                \"clientTransactionId\": \"\",\n                \"transactionDisplayId\": \"2509051149032450\",\n                \"type\": \"0\",\n                \"direction\": 1,\n                \"businessCodeList\": [1001],\n                \"status\": \"CLOSED\",\n                \"createTime\": \"1757044182928\"\n            },\n            {\n                \"id\": \"a9bfb9ca-93ee-473b-9d62-9a10a65a9a07\",\n                \"accountId\": \"ba0a5c6d-ee96-4c44-82f1-dc306d325d8e\",\n                \"budgetId\": \"3a815742-f88a-48e2-8379-d8b98d98e025\",\n                \"cardId\": \"605bb367-c919-47b6-ae9f-9fcfc2bdd4b5\",\n                \"amount\": \"2\",\n                \"fee\": \"0.03\",\n                \"feeDetails\": [\n                    {\n                        \"amount\": \"0.03\",\n                        \"currency\": \"USD\",\n                        \"feeType\": 0\n                    },\n                    {\n                        \"amount\": \"0\",\n                        \"currency\": \"USD\",\n                        \"feeType\": 1\n                    },\n                    {\n                        \"amount\": \"0\",\n                        \"currency\": \"USD\",\n                        \"feeType\": 2\n                    }\n                ],\n                \"transactionDisplayId\": \"2509031656032281\",\n                \"cardReferenceId\": \"XM-da48e962-6a74-4cc2-ac0\"\n                \"type\": \"3\",\n                \"direction\": 1,\n                \"businessCodeList\": [1001],\n                \"status\": \"PENDING\",\n                \"createTime\": \"1756889790411\",\n                \"detail\": \"temu*luckinccoffee R Shenzhen US\"\n            }\n        ]\n    }\n}\n"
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