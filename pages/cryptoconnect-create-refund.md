# Create a blockchain refund

When the blockchain transfer status is "ONHOLD", you should use this endpoint to submit a refund request.
<br />
Note: This endpoint performs a KYA (Know Your Address) check on the submitted address.

# OpenAPI definition

```json
{
  "openapi": "3.0.0",
  "info": {
    "title": "Crypto Connect",
    "version": "v3"
  },
  "externalDocs": {
    "url": "https://developer.interlace.money",
    "description": "Interface Developer"
  },
  "tags": [
    {
      "name": "Blockchain Refund"
    }
  ],
  "paths": {
    "/open-api/v3/cryptoconnect/refunds": {
      "post": {
        "operationId": "cryptoconnect-create-refund",
        "summary": "Create a blockchain refund",
        "description": "When the blockchain transfer status is \"ONHOLD\", you should use this endpoint to submit a refund request.\n<br />\nNote: This endpoint performs a KYA (Know Your Address) check on the submitted address.",
        "parameters": [
          {
            "name": "Idempotency-Key",
            "in": "header",
            "required": false,
            "description": "Universally unique identifier.",
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "The request has succeeded.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "required": [
                    "code",
                    "message",
                    "data"
                  ],
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Message"
                    },
                    "data": {
                      "allOf": [
                        {
                          "type": "object",
                          "required": [
                            "id",
                            "accountId",
                            "referenceId",
                            "transferId",
                            "destination",
                            "amount",
                            "fees",
                            "status",
                            "createTime",
                            "completeTime"
                          ],
                          "properties": {
                            "id": {
                              "type": "string",
                              "description": "Unique ID generated for the entity."
                            },
                            "accountId": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "The UUID of the Account."
                            },
                            "referenceId": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "Merchant unique business identifier (UUID v4)."
                            },
                            "transferId": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "The UUID of the BlockchainTransfer."
                            },
                            "destination": {
                              "allOf": [
                                {
                                  "type": "object",
                                  "required": [
                                    "type",
                                    "chain",
                                    "address"
                                  ],
                                  "properties": {
                                    "type": {
                                      "type": "string",
                                      "enum": [
                                        "BLOCKCHAIN"
                                      ]
                                    },
                                    "chain": {
                                      "allOf": [
                                        {
                                          "type": "string",
                                          "enum": [
                                            "ARB",
                                            "AVAX",
                                            "BASE",
                                            "BNB",
                                            "BTC",
                                            "ETH",
                                            "MATIC",
                                            "OP",
                                            "SOL",
                                            "TON",
                                            "TRX"
                                          ],
                                          "x-readme-ref-name": "Chain"
                                        }
                                      ],
                                      "description": "Blockchains on which the selected currency is supported.For more info, https://developer.interlace.money/v1.0/docs/supported-chains-and-currencies"
                                    },
                                    "address": {
                                      "type": "string",
                                      "description": "An alphanumeric string which indicates the wallet address used to receive the transfer. Will only be set when the transfer source is a blockchain address."
                                    }
                                  },
                                  "description": "Blockchain wallet address",
                                  "title": "Blockchain wallet address",
                                  "x-readme-ref-name": "BlockchainLocation"
                                }
                              ],
                              "description": "A blockchain address."
                            },
                            "amount": {
                              "allOf": [
                                {
                                  "type": "object",
                                  "required": [
                                    "currency",
                                    "amount"
                                  ],
                                  "properties": {
                                    "currency": {
                                      "allOf": [
                                        {
                                          "type": "string",
                                          "enum": [
                                            "BTC",
                                            "ETH",
                                            "USDC",
                                            "USDT",
                                            "WUSD"
                                          ],
                                          "x-readme-ref-name": "Coin"
                                        }
                                      ],
                                      "description": "Currency code for the amount."
                                    },
                                    "amount": {
                                      "type": "string",
                                      "format": "number",
                                      "description": "The transaction amount."
                                    }
                                  },
                                  "x-readme-ref-name": "Money"
                                }
                              ],
                              "description": "The refund amount."
                            },
                            "fees": {
                              "type": "array",
                              "items": {
                                "type": "object",
                                "required": [
                                  "currency",
                                  "amount",
                                  "type"
                                ],
                                "properties": {
                                  "currency": {
                                    "allOf": [
                                      {
                                        "type": "string",
                                        "enum": [
                                          "BTC",
                                          "ETH",
                                          "USDC",
                                          "USDT",
                                          "WUSD"
                                        ],
                                        "x-readme-ref-name": "Coin"
                                      }
                                    ],
                                    "description": "Currency code for the amount."
                                  },
                                  "amount": {
                                    "type": "string",
                                    "format": "number",
                                    "description": "The transaction amount."
                                  },
                                  "type": {
                                    "allOf": [
                                      {
                                        "type": "string",
                                        "enum": [
                                          "GAS"
                                        ],
                                        "x-readme-ref-name": "BlockchainRefundFeeType"
                                      }
                                    ],
                                    "description": "An array of fees applied to a transaction."
                                  }
                                },
                                "x-readme-ref-name": "RefundFee"
                              },
                              "description": "An array of fees applied to a transaction."
                            },
                            "status": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "enum": [
                                    "PENDING",
                                    "COMPLETE",
                                    "FAILED"
                                  ],
                                  "x-readme-ref-name": "BlockchainRefundStatus"
                                }
                              ],
                              "description": "Status of the refund."
                            },
                            "transactionHash": {
                              "type": "string",
                              "description": "A hash that uniquely identifies an on-chain transaction."
                            },
                            "createTime": {
                              "type": "string",
                              "format": "timestamp",
                              "description": "Timestamp."
                            },
                            "completeTime": {
                              "type": "string",
                              "format": "timestamp",
                              "description": "Timestamp."
                            }
                          },
                          "x-readme-ref-name": "BlockchainRefund"
                        }
                      ],
                      "description": "Data"
                    }
                  }
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "1920374827883507713",
                    "transferId": "8fa53e28-ff17-4e5c-867a-639bbb8551e6",
                    "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                    "destination": {
                      "type": "BLOCKCHAIN",
                      "chain": "AVAX",
                      "address": "0x89F9Cfaa0dA076351DdfC6E320bD8df8b538dB17"
                    },
                    "amount": {
                      "amount": "10",
                      "currency": "USDC"
                    },
                    "fees": [
                      {
                        "amount": "3",
                        "currency": "USDC",
                        "type": "GAS"
                      }
                    ],
                    "status": "PENDING",
                    "referenceId": "96478432-d972-496c-a50c-71d32267dd39",
                    "createTime": "1746688012463",
                    "completeTime": "1746688752376"
                  }
                }
              }
            }
          },
          "400": {
            "description": "The server could not understand the request due to invalid syntax.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "allOf": [
                    {
                      "type": "object",
                      "required": [
                        "code",
                        "message"
                      ],
                      "properties": {
                        "code": {
                          "type": "string",
                          "description": "Code"
                        },
                        "message": {
                          "type": "string",
                          "description": "Message"
                        }
                      },
                      "x-readme-ref-name": "Reference.Common.ErrorResult"
                    }
                  ],
                  "example": {
                    "code": "400001",
                    "message": "Invalid parameter"
                  },
                  "x-readme-ref-name": "Reference.Common.InvalidParameterErrorResult"
                }
              }
            }
          },
          "403": {
            "description": "Access is forbidden.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "allOf": [
                    {
                      "type": "object",
                      "required": [
                        "code",
                        "message"
                      ],
                      "properties": {
                        "code": {
                          "type": "string",
                          "description": "Code"
                        },
                        "message": {
                          "type": "string",
                          "description": "Message"
                        }
                      },
                      "x-readme-ref-name": "Reference.Common.ErrorResult"
                    }
                  ],
                  "example": {
                    "code": "403000",
                    "message": "Permission denied"
                  },
                  "x-readme-ref-name": "Reference.Common.ForbiddenErrorResult"
                }
              }
            }
          },
          "409": {
            "description": "The request conflicts with the current state of the server.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "allOf": [
                    {
                      "type": "object",
                      "required": [
                        "code",
                        "message"
                      ],
                      "properties": {
                        "code": {
                          "type": "string",
                          "description": "Code"
                        },
                        "message": {
                          "type": "string",
                          "description": "Message"
                        }
                      },
                      "x-readme-ref-name": "Reference.Common.ErrorResult"
                    }
                  ],
                  "example": {
                    "code": "409000",
                    "message": "{0} conflict"
                  },
                  "x-readme-ref-name": "Reference.Common.ConflictErrorResult"
                }
              }
            }
          }
        },
        "tags": [
          "Blockchain Refund"
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "required": [
                  "referenceId",
                  "accountId",
                  "transferId",
                  "address"
                ],
                "properties": {
                  "referenceId": {
                    "allOf": [
                      {
                        "type": "string",
                        "format": "uuid",
                        "x-readme-ref-name": "Reference.Common.Types.UUID"
                      }
                    ],
                    "description": "Merchant unique business identifier (UUID v4)."
                  },
                  "accountId": {
                    "allOf": [
                      {
                        "type": "string",
                        "format": "uuid",
                        "x-readme-ref-name": "Reference.Common.Types.UUID"
                      }
                    ],
                    "description": "The UUID of the Account."
                  },
                  "transferId": {
                    "allOf": [
                      {
                        "type": "string",
                        "format": "uuid",
                        "x-readme-ref-name": "Reference.Common.Types.UUID"
                      }
                    ],
                    "description": "The UUID of the BlockchainTransfer."
                  },
                  "address": {
                    "type": "string",
                    "description": "An alphanumeric string which indicates the wallet address used to receive the transfer. Will only be set when the transfer source is a blockchain address."
                  }
                },
                "x-readme-ref-name": "CreationBlockchainRefundRequest"
              },
              "example": {
                "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                "referenceId": "96478432-d972-496c-a50c-71d32267dd39",
                "transferId": "8fa53e28-ff17-4e5c-867a-639bbb8551e6",
                "address": "0x89F9Cfaa0dA076351DdfC6E320bD8df8b538dB17"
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
        "in": "header",
        "name": "x-access-token"
      }
    }
  },
  "servers": [
    {
      "url": "https://api-sandbox.interlace.money",
      "description": "Sandbox",
      "variables": {}
    }
  ]
}
```