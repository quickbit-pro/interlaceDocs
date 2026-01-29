# Create a blockchain address

Generates a new blockchain address for a wallet for a given currency/chain pair.
<br />
Note: Deposit services for BTC/ETH are temporarily not supported.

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
      "name": "Wallets"
    }
  ],
  "paths": {
    "/open-api/v3/cryptoconnect/wallets/{id}/addresses": {
      "post": {
        "operationId": "cryptoconnect-creation-wallet-address",
        "summary": "Create a blockchain address",
        "description": "Generates a new blockchain address for a wallet for a given currency/chain pair.\n<br />\nNote: Deposit services for BTC/ETH are temporarily not supported.",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "description": "The UUID of the Wallet.",
            "schema": {
              "type": "string",
              "format": "uuid",
              "x-readme-ref-name": "Reference.Common.Types.UUID"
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
                            "currency",
                            "chain",
                            "address",
                            "selected"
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
                              "description": "Currency code."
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
                            },
                            "selected": {
                              "type": "boolean",
                              "description": "Marks whether the address is active and displayed on the merchant portal. Only selected = true addresses are visible."
                            }
                          },
                          "x-readme-ref-name": "BlockchainAddress"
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
                    "currency": "USDC",
                    "chain": "ETH",
                    "address": "0x6840238f8b024579e3897103b374b148101e3176",
                    "selected": true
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
          "Wallets"
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "required": [
                  "currency",
                  "chain"
                ],
                "properties": {
                  "currency": {
                    "allOf": [
                      {
                        "type": "string",
                        "enum": [
                          "USDC",
                          "USDT",
                          "WUSD"
                        ],
                        "x-readme-ref-name": "StableCoin"
                      }
                    ],
                    "description": "Currency code."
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
                  }
                },
                "x-readme-ref-name": "WalletAddressCreationRequest"
              },
              "example": {
                "currency": "USDC",
                "chain": "ETH"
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