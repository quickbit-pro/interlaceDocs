# Create a wallet

Create a sub wallet.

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
    "/open-api/v3/cryptoconnect/wallets": {
      "post": {
        "operationId": "cryptoconnect-creation-wallet",
        "summary": "Create a wallet",
        "description": "Create a sub wallet.",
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
                            "nickname",
                            "master",
                            "referenceId"
                          ],
                          "properties": {
                            "id": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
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
                            "nickname": {
                              "type": "string",
                              "description": "Wallet nickname."
                            },
                            "master": {
                              "type": "boolean",
                              "description": "The master wallet."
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
                            "balances": {
                              "type": "array",
                              "items": {
                                "type": "object",
                                "required": [
                                  "available",
                                  "currency"
                                ],
                                "properties": {
                                  "available": {
                                    "type": "string",
                                    "format": "number",
                                    "description": "Available balance."
                                  },
                                  "frozen": {
                                    "type": "string",
                                    "format": "number",
                                    "description": "Frozen balance."
                                  },
                                  "currency": {
                                    "allOf": [
                                      {
                                        "type": "string",
                                        "enum": [
                                          "USD",
                                          "BTC",
                                          "ETH",
                                          "USDC",
                                          "USDT",
                                          "WUSD"
                                        ],
                                        "x-readme-ref-name": "Currency"
                                      }
                                    ],
                                    "description": "Currency code."
                                  }
                                },
                                "x-readme-ref-name": "WalletBalance"
                              },
                              "description": "An array containing objects that represent the balance holdings for different currencies within this wallet."
                            },
                            "addresses": {
                              "type": "array",
                              "items": {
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
                              },
                              "description": "An array containing objects that represent deposit addresses associated with this wallet.\nThese addresses are used to receive funds of specific currencies on specific blockchain networks."
                            }
                          },
                          "x-readme-ref-name": "Wallet"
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
                    "id": "907d6edf-0033-4629-bcba-ee0363b5e737",
                    "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                    "nickname": "Developer",
                    "master": false,
                    "referenceId": "907d6edf-0033-4629-bcba-ee0363b5e737",
                    "balances": [
                      {
                        "currency": "USDC",
                        "available": "0",
                        "frozen": "0"
                      },
                      {
                        "currency": "USDT",
                        "available": "0",
                        "frozen": "0"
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
          "Wallets"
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
                  "nickname"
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
                  "nickname": {
                    "type": "string",
                    "description": "Wallet nickname."
                  }
                },
                "x-readme-ref-name": "CreationWalletRequest"
              },
              "example": {
                "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                "referenceId": "907d6edf-0033-4629-bcba-ee0363b5e737",
                "nickname": "Developer"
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