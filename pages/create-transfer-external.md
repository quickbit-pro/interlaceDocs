# Different-Account business transfer

Transfer funds between accounts of different users (cross-business transfer)
 When to call this API  
                    Call /transfer/external when the payer and payee belong to two different platform accounts  
                    (different accountIds).  
                    Example:  
                    - Account A (a merchant) pays 500 USD to Account B (a personal user)  
                    - A marketplace collects 100 EUR commission from the seller’s account and sends it to the marketplace’s own account  
limits:
if payer and payee account are crypto accounts ， support transfer between sub-wallet and master wallet（for the same currency）

if payer and payee account are  infinity Accounts，   support transfers between master merchant account and sub-merchant account/end-customer account  (for the same currency)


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
    "/open-api/v3/business/transfer/external": {
      "post": {
        "tags": [
          "Transfer"
        ],
        "summary": "Different-Account business transfer",
        "description": "Transfer funds between accounts of different users (cross-business transfer)\n When to call this API  \n                    Call /transfer/external when the payer and payee belong to two different platform accounts  \n                    (different accountIds).  \n                    Example:  \n                    - Account A (a merchant) pays 500 USD to Account B (a personal user)  \n                    - A marketplace collects 100 EUR commission from the seller’s account and sends it to the marketplace’s own account  \nlimits:\nif payer and payee account are crypto accounts ， support transfer between sub-wallet and master wallet（for the same currency）\n\nif payer and payee account are  infinity Accounts，   support transfers between master merchant account and sub-merchant account/end-customer account  (for the same currency)\n",
        "operationId": "create-transfer-external",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "amount",
                  "clientTransactionId",
                  "from",
                  "to"
                ],
                "type": "object",
                "properties": {
                  "clientTransactionId": {
                    "type": "string",
                    "description": "Idempotency key provided by the client to ensure uniqueness of the transfer request",
                    "example": "d84a92b5-8fb9-4052-80a3-1b1594ebcf84"
                  },
                  "amount": {
                    "type": "string",
                    "description": "Total transfer amount (Including handling fees)",
                    "example": "100"
                  },
                  "from": {
                    "required": [
                      "accountId",
                      "businessType",
                      "currency",
                      "id"
                    ],
                    "type": "object",
                    "properties": {
                      "id": {
                        "type": "string",
                        "description": "For business account/infinity account, pass balanceId; for crypto connect , pass walletId",
                        "example": "c6c6e3c4-6114-4f73-ac39-a4ca3d67a525"
                      },
                      "accountId": {
                        "type": "string",
                        "description": "The UUID of the Account.",
                        "format": "uuid"
                      },
                      "currency": {
                        "type": "string",
                        "description": "Currency of the account",
                        "example": "USD"
                      },
                      "businessType": {
                        "type": "integer",
                        "description": "Business type of the destination. 0: INFINITY_ACCOUNT, 1: BUSINESS_ACCOUNT, 2: CRYPTO_CONNECT",
                        "format": "int32",
                        "example": 1
                      }
                    },
                    "description": "Transfer destination details (payee information)",
                    "x-readme-ref-name": "TransferInfoExternalReqVO"
                  },
                  "to": {
                    "required": [
                      "accountId",
                      "businessType",
                      "currency",
                      "id"
                    ],
                    "type": "object",
                    "properties": {
                      "id": {
                        "type": "string",
                        "description": "For business account/infinity account, pass balanceId; for crypto connect , pass walletId",
                        "example": "c6c6e3c4-6114-4f73-ac39-a4ca3d67a525"
                      },
                      "accountId": {
                        "type": "string",
                        "description": "The UUID of the Account.",
                        "format": "uuid"
                      },
                      "currency": {
                        "type": "string",
                        "description": "Currency of the account",
                        "example": "USD"
                      },
                      "businessType": {
                        "type": "integer",
                        "description": "Business type of the destination. 0: INFINITY_ACCOUNT, 1: BUSINESS_ACCOUNT, 2: CRYPTO_CONNECT",
                        "format": "int32",
                        "example": 1
                      }
                    },
                    "description": "Transfer destination details (payee information)",
                    "x-readme-ref-name": "TransferInfoExternalReqVO"
                  }
                },
                "x-readme-ref-name": "CreateTransferExternalReqDTO"
              }
            }
          },
          "required": true
        },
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
                      "description": "Response data, null if error",
                      "x-readme-ref-name": "CreateTransferExternalRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiResultCreateTransferExternalRespDTO"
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