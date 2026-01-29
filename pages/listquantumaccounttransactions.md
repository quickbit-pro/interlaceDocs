# List all Infinity Account transactions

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
    "/open-api/v3/infinity-account/transactions": {
      "get": {
        "tags": [
          "Infinity Account"
        ],
        "summary": "List all Infinity Account transactions",
        "operationId": "listQuantumAccountTransactions",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "description": "Unique ID generated for the entity.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Unique ID generated for the entity."
            }
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account. (The default value is master account id)",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account. (The default value is master account id)"
            }
          },
          {
            "name": "status",
            "in": "query",
            "description": "The status of the transaction.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The status of the transaction.",
              "enum": [
                "PENDING",
                "CLOSED",
                "FAIL"
              ]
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
                          "items": {
                            "required": [
                              "accountId",
                              "amount",
                              "createTime",
                              "currency",
                              "fee",
                              "id",
                              "status",
                              "type"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "Unique ID generated for the entity."
                              },
                              "accountId": {
                                "type": "string",
                                "description": "The UUID of the Account."
                              },
                              "currency": {
                                "type": "string",
                                "description": "Currency code",
                                "default": "USD",
                                "enum": [
                                  "USD"
                                ]
                              },
                              "amount": {
                                "type": "string",
                                "description": "Magnitude of the amount"
                              },
                              "fee": {
                                "type": "string",
                                "description": "Transaction fee"
                              },
                              "type": {
                                "type": "integer",
                                "description": "    Transaction type mapping:\n    0 - External recharge to account\n    1 - Card issuance fee\n    2 - Transfer out from group to infinity account\n    3 - Transfer out from card to infinity account\n    4 - Transfer in to infinity account\n    5 - Transfer out from infinity account\n    6 - Transfer out to virtual USD (cryptocurrency)\n    7 - Transfer in from particle financing\n    8 - Transfer in from cryptocurrency USD wallet\n    9 - Transfer in from interlace USD wallet\n    10 - Recharge to group\n    11 - Recharge to card\n    12 - Transfer in from global account\n    13 - Transfer out to global account\n    14 - Transfer in from master account (master to sub-account)\n    15 - Transfer out to master account (sub-account to master)\n    16 - Transfer in from cryptocurrency to infinity account wallet\n    17 - Liquidation fee\n    18 - Infinity account monthly bill deduction\n",
                                "format": "int32"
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
                              },
                              "status": {
                                "type": "string",
                                "description": "Transaction status",
                                "enum": [
                                  "PENDING",
                                  "CLOSED",
                                  "FAIL"
                                ]
                              },
                              "createTime": {
                                "type": "string",
                                "description": "Transaction creation time. timestamp format."
                              }
                            },
                            "x-readme-ref-name": "QuantumAccountTransaction"
                          }
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "QuantumAccountTransactionPageResponse"
                    }
                  },
                  "x-readme-ref-name": "QuantumAccountTransactionPageRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": "1f74664d-7680-4038-ac0f-16e62d7d0372",
                        "accountId": "a1d699e1-d1a7-4125-9953-4f03be19f6b3",
                        "currency": "USD",
                        "amount": "100",
                        "fee": "0",
                        "type": 1,
                        "direction": 1,
                        "businessCodeList": [
                          1001
                        ],
                        "status": "CLOSED",
                        "createTime": "1755498145103"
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
                  "message": "Invalid transaction id"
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