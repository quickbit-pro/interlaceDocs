# Get Account Transactions

Get the transaction history of business accounts.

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
    "/open-api/v3/business/accounts/transactions": {
      "get": {
        "tags": [
          "Business Account"
        ],
        "summary": "Get Account Transactions",
        "description": "Get the transaction history of business accounts.",
        "operationId": "get-business-account-transactions",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "description": "The UUID of the id.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the id.",
              "format": "uuid",
              "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
            },
            "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account. ",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account. ",
              "format": "uuid",
              "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
            },
            "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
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
            "name": "businessType",
            "in": "query",
            "description": "Business type: OUTBOUND - outgoing funds, INBOUND - incoming funds",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Business type: OUTBOUND - outgoing funds, INBOUND - incoming funds",
              "example": "INBOUND",
              "enum": [
                "OUTBOUND",
                "INBOUND"
              ]
            },
            "example": "INBOUND"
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
            "description": "success",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Business code, 000000 means success",
                      "example": "000000"
                    },
                    "message": {
                      "type": "string",
                      "description": "Message description",
                      "example": "success"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "total": {
                          "type": "string",
                          "description": "Total number of items",
                          "example": "5"
                        },
                        "list": {
                          "type": "array",
                          "description": "List of data items",
                          "items": {
                            "required": [
                              "fees"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "The UUID of the id.",
                                "format": "uuid",
                                "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
                              },
                              "accountId": {
                                "type": "string",
                                "description": "The UUID of the Account. ",
                                "format": "uuid",
                                "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
                              },
                              "currency": {
                                "type": "string",
                                "description": "Currency code."
                              },
                              "counterparty": {
                                "type": "string",
                                "description": "Counterparty involved in the transaction, such as the other party in a transfer or payment."
                              },
                              "settlementAmount": {
                                "type": "string",
                                "description": "Settlement amount",
                                "example": "100.0"
                              },
                              "transactionDisplayId": {
                                "type": "string",
                                "description": "A globally unique transaction display ID used for presentation purposes."
                              },
                              "fees": {
                                "type": "array",
                                "description": "This field contains details about the fees associated with the transaction. Refer to the Fee Resource for more information.",
                                "items": {
                                  "required": [
                                    "amount",
                                    "currency",
                                    "feeType"
                                  ],
                                  "type": "object",
                                  "properties": {
                                    "currency": {
                                      "type": "string",
                                      "description": "Currency code for the amount."
                                    },
                                    "amount": {
                                      "type": "string",
                                      "description": "Magnitude of the amount, in units of the currency, with a .",
                                      "example": "3.14"
                                    },
                                    "feeType": {
                                      "type": "integer",
                                      "description": "Specifies the handling fee charged for the transaction.\n0: This field represents the handling fee charged by the platform for processing the transaction.\n",
                                      "format": "int32",
                                      "example": 0,
                                      "default": 0,
                                      "enum": [
                                        0
                                      ]
                                    }
                                  },
                                  "description": "This field contains details about the fees associated with the transaction. Refer to the Fee Resource for more information.",
                                  "x-readme-ref-name": "PayoutMoneyBO"
                                }
                              },
                              "businessType": {
                                "type": "string",
                                "description": "Business type of the transaction, such as transfer, payment, or refund.",
                                "example": "OUTBOUND",
                                "enum": [
                                  "OUTBOUND",
                                  "INBOUND"
                                ]
                              },
                              "status": {
                                "type": "string",
                                "description": "Current status of the transaction.",
                                "example": "PENDING",
                                "enum": [
                                  "PENDING",
                                  "REFUNDING",
                                  "CLOSED",
                                  "CANCELLED",
                                  "REJECTED",
                                  "REQUESTED",
                                  "UNKNOWN",
                                  "PAYMENT_FAILED",
                                  "USER_CANCELLED",
                                  "INBOUND_RELATIONSHIP_CONFIRM",
                                  "INBOUND_RELATIONSHIP_CONFIRM_REQUEST"
                                ]
                              },
                              "originTransferId": {
                                "type": "string",
                                "description": "The original transfer order ID associated with the transaction.",
                                "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
                              },
                              "reference": {
                                "type": "string",
                                "description": "Payment remarks or notes associated with the transaction.",
                                "example": "Payment for invoice #12345"
                              },
                              "clientTransactionId": {
                                "type": "string",
                                "description": "System-generated unique identifier for the transaction.",
                                "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
                              }
                            },
                            "description": "List of data items",
                            "x-readme-ref-name": "BusinessAccountTransactionsRespDTO"
                          }
                        }
                      },
                      "description": "Data wrapper for list results",
                      "x-readme-ref-name": "DataWrapperBusinessAccountTransactionsRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiPageResultBusinessAccountTransactionsRespDTO"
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