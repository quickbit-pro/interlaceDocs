# List all business transfer

Transfer funds between different business accounts.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Business Transfer",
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
    "/open-api/v3/business/transfers": {
      "get": {
        "tags": [
          "Transfer"
        ],
        "summary": "List all business transfer",
        "description": "Transfer funds between different business accounts.",
        "operationId": "get-business-transfer",
        "parameters": [
          {
            "name": "clientTransactionId",
            "in": "query",
            "description": "Idempotency key provided by the client to ensure uniqueness of the transfer request",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Idempotency key provided by the client to ensure uniqueness of the transfer request"
            }
          },
          {
            "name": "currency",
            "in": "query",
            "description": "Currency code (ISO 4217), e.g. USD, EUR",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Currency code (ISO 4217), e.g. USD, EUR"
            }
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the account.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the account."
            }
          },
          {
            "name": "walletId",
            "in": "query",
            "description": "The of the Transfer ID.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The of the Transfer ID."
            }
          },
          {
            "name": "accountTransferType",
            "in": "query",
            "description": "Type of account transfer. SAME_ACCOUNT: Transfer between accounts under the same user. NOT_SAME_ACCOUNT: Transfer between accounts of different users.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Type of account transfer. SAME_ACCOUNT: Transfer between accounts under the same user. NOT_SAME_ACCOUNT: Transfer between accounts of different users."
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
            "description": "The number of pages to be displayed, starting from 1 as the first page.",
            "required": false,
            "schema": {
              "minimum": 1,
              "type": "string",
              "description": "The number of pages to be displayed, starting from 1 as the first page.",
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
                              "clientTransactionId",
                              "completedAt",
                              "createdAt",
                              "from",
                              "id",
                              "status",
                              "to"
                            ],
                            "type": "object",
                            "properties": {
                              "clientTransactionId": {
                                "type": "string",
                                "description": "Idempotency key provided by the client to ensure uniqueness of the transfer request",
                                "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
                              },
                              "id": {
                                "type": "string",
                                "description": "The of the Transfer ID.",
                                "example": "1965738216225083393"
                              },
                              "createdAt": {
                                "type": "string",
                                "description": "Created timestamp.",
                                "example": "1768010400000"
                              },
                              "completedAt": {
                                "type": "string",
                                "description": "Completed timestamp.",
                                "example": "1768010400000"
                              },
                              "from": {
                                "required": [
                                  "accountId",
                                  "amount",
                                  "businessType",
                                  "currency",
                                  "id",
                                  "rate",
                                  "transferId"
                                ],
                                "type": "object",
                                "properties": {
                                  "id": {
                                    "type": "string",
                                    "description": "Source account or wallet ID",
                                    "example": "c6c6e3c4-6114-4f73-ac39-a4ca3d67a525"
                                  },
                                  "transferId": {
                                    "type": "string",
                                    "description": "The UUID of the business transfer ID.",
                                    "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
                                  },
                                  "accountId": {
                                    "type": "string",
                                    "description": "The UUID of the account.",
                                    "example": "a78b8771-5329-4829-88ce-7db14b3b1d0b"
                                  },
                                  "amount": {
                                    "type": "string",
                                    "description": "Transfer amount deducted from the source account",
                                    "example": "100"
                                  },
                                  "rate": {
                                    "type": "string",
                                    "description": "Transfer amount rate",
                                    "example": "1"
                                  },
                                  "currency": {
                                    "type": "string",
                                    "description": "Currency of the source account",
                                    "example": "USD"
                                  },
                                  "businessType": {
                                    "type": "integer",
                                    "description": "Business type of the destination. 0: INFINITY_ACCOUNT, 1: BUSINESS_ACCOUNT, 2: CRYPTO_CONNECT",
                                    "format": "int32",
                                    "example": 1
                                  },
                                  "fees": {
                                    "type": "array",
                                    "items": {
                                      "required": [
                                        "amount",
                                        "currency",
                                        "feeType"
                                      ],
                                      "type": "object",
                                      "properties": {
                                        "feeType": {
                                          "type": "integer",
                                          "description": "Type of fee applied. Possible values:\n0:  (service fee),\n1:  (gas fee),\n2:  (Cross-chain fee),\n3:  (Deposit fee),\n4:  (Bank transfer fee),\n5:  (Markup fee),\n6:  (Currency exchange fee)\n",
                                          "format": "int32",
                                          "example": 0
                                        },
                                        "amount": {
                                          "type": "string",
                                          "description": "Fee amount charged",
                                          "example": "10"
                                        },
                                        "currency": {
                                          "type": "string",
                                          "description": "Currency in which the fee is charged",
                                          "example": "USD"
                                        }
                                      },
                                      "x-readme-ref-name": "BusinessTransferFee"
                                    }
                                  }
                                },
                                "description": "Transfer source details (payer information)",
                                "x-readme-ref-name": "TransferInfoFromVO"
                              },
                              "to": {
                                "required": [
                                  "accountId",
                                  "amount",
                                  "businessType",
                                  "currency",
                                  "id",
                                  "transferId"
                                ],
                                "type": "object",
                                "properties": {
                                  "id": {
                                    "type": "string",
                                    "description": "Destination account or wallet ID",
                                    "example": "c6c6e3c4-6114-4f73-ac39-a4ca3d67a525"
                                  },
                                  "accountId": {
                                    "type": "string",
                                    "description": "The UUID of the account.",
                                    "example": "c6c6e3c4-6114-4f73-ac39-a4ca3d67a524"
                                  },
                                  "transferId": {
                                    "type": "string",
                                    "description": "The UUID of the business transfer ID.",
                                    "example": "c6c6e3c4-6114-4f73-ac39-a4ca3d67a5253"
                                  },
                                  "amount": {
                                    "type": "string",
                                    "description": "Transfer amount credited to the destination account",
                                    "example": "100"
                                  },
                                  "currency": {
                                    "type": "string",
                                    "description": "Currency of the destination account",
                                    "example": "USD"
                                  },
                                  "businessType": {
                                    "type": "integer",
                                    "description": "Business type of the destination. 0: INFINITY_ACCOUNT, 1: BUSINESS_ACCOUNT, 2: CRYPTO_CONNECT",
                                    "format": "int32",
                                    "example": 1
                                  },
                                  "fees": {
                                    "type": "array",
                                    "items": {
                                      "required": [
                                        "amount",
                                        "currency",
                                        "feeType"
                                      ],
                                      "type": "object",
                                      "properties": {
                                        "feeType": {
                                          "type": "integer",
                                          "description": "Type of fee applied. Possible values:\n0:  (service fee),\n1:  (gas fee),\n2:  (Cross-chain fee),\n3:  (Deposit fee),\n4:  (Bank transfer fee),\n5:  (Markup fee),\n6:  (Currency exchange fee)\n",
                                          "format": "int32",
                                          "example": 0
                                        },
                                        "amount": {
                                          "type": "string",
                                          "description": "Fee amount charged",
                                          "example": "10"
                                        },
                                        "currency": {
                                          "type": "string",
                                          "description": "Currency in which the fee is charged",
                                          "example": "USD"
                                        }
                                      },
                                      "x-readme-ref-name": "BusinessTransferFee"
                                    }
                                  }
                                },
                                "description": "Transfer destination details (payee information)",
                                "x-readme-ref-name": "TransferInfoToVO"
                              },
                              "accountTransferType": {
                                "type": "string",
                                "description": "Type of account transfer. SAME_ACCOUNT: Transfer between accounts under the same user. NOT_SAME_ACCOUNT: Transfer between accounts of different users."
                              },
                              "status": {
                                "type": "string",
                                "description": "The current status of the transfer, e.g., CLOSED, FAILED, CANCELED, PROCESSING",
                                "example": "CLOSED"
                              }
                            },
                            "description": "List of data items",
                            "x-readme-ref-name": "CreateTransferInternalRespDTO"
                          }
                        }
                      },
                      "description": "Data wrapper for list results",
                      "x-readme-ref-name": "DataWrapperCreateTransferInternalRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiPageResultCreateTransferInternalRespDTO"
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