# Get a budget transactions details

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
    "/open-api/v3/budgets/transactions/{id}": {
      "get": {
        "tags": [
          "Budgets"
        ],
        "summary": "Get a budget transactions details",
        "operationId": "getATransactions",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The UUID of the transaction.",
            "required": true,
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
                  },
                  "description": "budgetTransaction resources",
                  "x-readme-ref-name": "BudgetTransactionResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "6444e0fe-e1f6-4ce0-87b0-192c07dc2b66",
                    "accountId": "27b770ec-37a5-44ce-9810-6d6a40ef69d9",
                    "budgetId": "ceddf229-5091-4280-8722-b5b37a06eb00",
                    "amount": "4",
                    "fee": "0",
                    "feeDetails": [],
                    "clientTransactionId": "1213221321352000801111",
                    "transactionDisplayId": "2508251617000087",
                    "type": "0",
                    "direction": 1,
                    "businessCodeList": [
                      1001
                    ],
                    "status": "CLOSED",
                    "createTime": "1756109834371"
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