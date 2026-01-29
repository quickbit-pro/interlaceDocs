# List all wallets

Searches for wallets.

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
      "get": {
        "operationId": "cryptoconnect-list-wallets",
        "summary": "List all wallets",
        "description": "Searches for wallets.",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "required": false,
            "description": "Unique ID generated for the entity.",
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
            "name": "nickname",
            "in": "query",
            "required": false,
            "description": "Wallet nickname.",
            "schema": {
              "type": "string"
            },
            "explode": false
          },
          {
            "name": "currency",
            "in": "query",
            "required": false,
            "description": "Currency code.",
            "schema": {
              "type": "string"
            },
            "explode": false
          },
          {
            "name": "master",
            "in": "query",
            "required": false,
            "description": "Master wallet.",
            "schema": {
              "type": "boolean"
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
                              },
                              "description": "Data list"
                            }
                          },
                          "x-readme-ref-name": "WalletPagination"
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
                    "total": 1,
                    "list": [
                      {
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
                        ],
                        "addresses": [
                          {
                            "currency": "USDC",
                            "chain": "ETH",
                            "address": "0x1634a0793da328321613587c69a0be987866648d",
                            "selected": true
                          }
                        ]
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
          }
        },
        "tags": [
          "Wallets"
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