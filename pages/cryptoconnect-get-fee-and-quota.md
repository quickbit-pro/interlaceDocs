# Get transfer fee and cross-chain quota

Preview withdrawal fee and cross-chain quota.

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
      "name": "Blockchain Transfer"
    }
  ],
  "paths": {
    "/open-api/v3/cryptoconnect/transfers/fee-and-quota": {
      "post": {
        "operationId": "cryptoconnect-get-fee-and-quota",
        "summary": "Get transfer fee and cross-chain quota",
        "description": "Preview withdrawal fee and cross-chain quota.",
        "parameters": [],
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
                            "crossChainQuota",
                            "crossChainFeeRate",
                            "crossChainAmount",
                            "fees"
                          ],
                          "properties": {
                            "crossChainQuota": {
                              "type": "string",
                              "format": "number",
                              "description": "The portion of the withdrawal exempt from fees."
                            },
                            "crossChainFeeRate": {
                              "type": "string",
                              "format": "number",
                              "description": "The applicable cross-chain fee rate."
                            },
                            "crossChainAmount": {
                              "type": "string",
                              "format": "number",
                              "description": "The portion of the withdrawal subject to cross-chain fees."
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
                                          "GAS",
                                          "CROSS_CHAIN",
                                          "SERVICE"
                                        ],
                                        "x-readme-ref-name": "BlockchainTransferFeeType"
                                      }
                                    ],
                                    "description": "An array of fees applied to a transaction."
                                  }
                                },
                                "x-readme-ref-name": "BlockchainTransferFee"
                              },
                              "description": "The handling fees for the withdrawal."
                            }
                          },
                          "x-readme-ref-name": "BlockchainTransferPreview"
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
                    "crossChainQuota": "0",
                    "crossChainFeeRate": "0.003",
                    "crossChainAmount": "100",
                    "fees": [
                      {
                        "amount": "0.2",
                        "currency": "USDC",
                        "type": "GAS"
                      },
                      {
                        "amount": "0.3",
                        "currency": "USDC",
                        "type": "CROSS_CHAIN"
                      }
                    ]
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
          }
        },
        "tags": [
          "Blockchain Transfer"
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "required": [
                  "accountId",
                  "source",
                  "destination",
                  "amount"
                ],
                "properties": {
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
                  "source": {
                    "allOf": [
                      {
                        "type": "object",
                        "required": [
                          "type",
                          "id"
                        ],
                        "properties": {
                          "type": {
                            "type": "string",
                            "enum": [
                              "WALLET"
                            ]
                          },
                          "id": {
                            "type": "string",
                            "description": "The id of the wallet."
                          }
                        },
                        "description": "CryptoConnect wallet",
                        "title": "CryptoConnect wallet",
                        "x-readme-ref-name": "WalletSourceLocation"
                      }
                    ],
                    "description": "A source of funds.",
                    "title": "Source of transfer - CryptoConnect wallet"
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
                    "description": "A blockchain address.",
                    "title": "Destination of transfer - Blockchain wallet address"
                  },
                  "amount": {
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
                },
                "x-readme-ref-name": "BlockchainTransferPreviewRequest"
              },
              "example": {
                "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                "source": {
                  "type": "WALLET",
                  "id": "d75e6335-a0c8-4be8-bbfe-915931f9344f"
                },
                "destination": {
                  "type": "BLOCKCHAIN",
                  "chain": "ETH",
                  "address": "0x8dc1ff3741037adcaa26c5d648e1afcad325625f"
                },
                "amount": {
                  "currency": "USDC",
                  "amount": "1.2"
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