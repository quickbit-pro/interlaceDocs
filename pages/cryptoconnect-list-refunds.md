# List all blockchain refunds

Searches for blockchain refunds.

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
      "get": {
        "operationId": "cryptoconnect-list-refunds",
        "summary": "List all blockchain refunds",
        "description": "Searches for blockchain refunds.",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "required": false,
            "description": "Unique ID generated for the BlockchainRefund.",
            "schema": {
              "type": "string"
            },
            "explode": false
          },
          {
            "name": "accountId",
            "in": "query",
            "required": true,
            "description": "The UUID of the Account.",
            "schema": {
              "type": "string",
              "format": "uuid",
              "x-readme-ref-name": "Reference.Common.Types.UUID"
            },
            "explode": false
          },
          {
            "name": "transferId",
            "in": "query",
            "required": false,
            "description": "transferId",
            "schema": {
              "type": "string",
              "format": "uuid",
              "x-readme-ref-name": "Reference.Common.Types.UUID"
            },
            "explode": false
          },
          {
            "name": "transactionHash",
            "in": "query",
            "required": false,
            "description": "A hash that uniquely identifies the onchain transaction.",
            "schema": {
              "type": "string"
            },
            "explode": false
          },
          {
            "name": "referenceId",
            "in": "query",
            "required": false,
            "description": "Merchant unique business identifier (UUID v4).",
            "schema": {
              "type": "string",
              "format": "uuid",
              "x-readme-ref-name": "Reference.Common.Types.UUID"
            },
            "explode": false
          },
          {
            "name": "startTime",
            "in": "query",
            "required": false,
            "description": "Transaction start time.",
            "schema": {
              "type": "string",
              "format": "timestamp"
            },
            "explode": false
          },
          {
            "name": "endTime",
            "in": "query",
            "required": false,
            "description": "Transaction end time.",
            "schema": {
              "type": "string",
              "format": "timestamp"
            },
            "explode": false
          },
          {
            "name": "limit",
            "in": "query",
            "required": false,
            "description": "Limits the number of items to be returned.",
            "schema": {
              "type": "integer",
              "format": "int64",
              "minimum": 1,
              "maximum": 100,
              "default": 10
            },
            "explode": false
          },
          {
            "name": "page",
            "in": "query",
            "required": false,
            "description": "The page to be returned, counting from 1 as the first page.",
            "schema": {
              "type": "integer",
              "format": "int64",
              "minimum": 1,
              "default": 1
            },
            "explode": false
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
                            "total",
                            "list"
                          ],
                          "properties": {
                            "total": {
                              "type": "integer",
                              "format": "int64",
                              "minimum": 0,
                              "description": "Total number"
                            },
                            "list": {
                              "type": "array",
                              "items": {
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
                              },
                              "description": "Data list"
                            }
                          },
                          "x-readme-ref-name": "BlockchainRefundPagination"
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
                    "list": [
                      {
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
                        "transactionHash": "0x55c51cfaa709d49da074634e630904b2f8a140524acfebfe73d9c600f80a6a16",
                        "referenceId": "96478432-d972-496c-a50c-71d32267dd39",
                        "createTime": "1746688012463",
                        "completeTime": "1746688752376"
                      }
                    ],
                    "total": 1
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
          }
        },
        "tags": [
          "Blockchain Refund"
        ],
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