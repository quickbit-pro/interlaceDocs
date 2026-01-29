# Create a trade

Create convert trade.
<br />
Note: Exchange services for BTC/ETH are temporarily not supported.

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
      "name": "Convert"
    }
  ],
  "paths": {
    "/open-api/v3/cryptoconnect/convert/trades": {
      "post": {
        "operationId": "cryptoconnect-create-convert-trade",
        "summary": "Create a trade",
        "description": "Create convert trade.\n<br />\nNote: Exchange services for BTC/ETH are temporarily not supported.",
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
                            "symbol",
                            "baseWalletId",
                            "baseCurrency",
                            "baseAmount",
                            "quoteCurrency",
                            "quoteAmount",
                            "side",
                            "rate",
                            "fee",
                            "feeCurrency",
                            "status",
                            "createTime",
                            "completeTime"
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
                            "symbol": {
                              "type": "string",
                              "description": "The trading symbol."
                            },
                            "baseWalletId": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "The UUID of the Wallet. (The default value is the master wallet id)"
                            },
                            "baseCurrency": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "enum": [
                                    "USDC",
                                    "USDT",
                                    "WUSD"
                                  ],
                                  "x-readme-ref-name": "BaseCurrency"
                                }
                              ],
                              "description": "Base currency. e.g. USDT in USDT-USDC"
                            },
                            "baseAmount": {
                              "type": "string",
                              "format": "number",
                              "description": "Base amount for base currency."
                            },
                            "quoteWalletId": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "The UUID of the Wallet. (The default value is the master wallet id)"
                            },
                            "quoteCurrency": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "enum": [
                                    "USD",
                                    "USDC"
                                  ],
                                  "x-readme-ref-name": "QuoteCurrency"
                                }
                              ],
                              "description": "Quote currency. e.g. USDC in USDT-USDC"
                            },
                            "quoteAmount": {
                              "type": "string",
                              "format": "number",
                              "description": "Quote amount for quote currency."
                            },
                            "side": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "enum": [
                                    "SELL",
                                    "BUY"
                                  ],
                                  "x-readme-ref-name": "Side"
                                }
                              ],
                              "description": "Trade side based on baseCurrency."
                            },
                            "rate": {
                              "type": "string",
                              "format": "number",
                              "description": "Trade rate."
                            },
                            "fee": {
                              "type": "string",
                              "format": "number",
                              "description": "Trade fee."
                            },
                            "feeCurrency": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "enum": [
                                    "USD",
                                    "USDC",
                                    "USDT",
                                    "WUSD"
                                  ],
                                  "x-readme-ref-name": "RfqCurrency"
                                }
                              ],
                              "description": "Fee currency."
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
                                  "x-readme-ref-name": "TradeStatus"
                                }
                              ],
                              "description": "Trade status."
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
                          "x-readme-ref-name": "Trade"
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
                    "id": "85feff81-b150-4a21-be75-e88498e9d1a6",
                    "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                    "symbol": "USDT-USD",
                    "baseWalletId": "d7bca4df-5671-4250-a644-8811bb1c31fc",
                    "baseCurrency": "USDT",
                    "baseAmount": "100",
                    "quoteCurrency": "USD",
                    "quoteAmount": "99.5",
                    "side": "SELL",
                    "rate": "1",
                    "fee": "0.5",
                    "feeCurrency": "USDT",
                    "status": "COMPLETE",
                    "referenceId": "143541d1-2753-4cfb-9e1e-2b57ddf5c27a",
                    "createTime": "1752744004537",
                    "completeTime": "1752744005500"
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
          "Convert"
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
                  "baseCurrency",
                  "quoteCurrency",
                  "side",
                  "rfqCurrency",
                  "rfqAmount"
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
                  "baseWalletId": {
                    "allOf": [
                      {
                        "type": "string",
                        "format": "uuid",
                        "x-readme-ref-name": "Reference.Common.Types.UUID"
                      }
                    ],
                    "description": "The UUID of the Wallet. (The default value is the master wallet id)"
                  },
                  "baseCurrency": {
                    "allOf": [
                      {
                        "type": "string",
                        "enum": [
                          "USDC",
                          "USDT",
                          "WUSD"
                        ],
                        "x-readme-ref-name": "BaseCurrency"
                      }
                    ],
                    "description": "Base currency, e.g. USDT in USDT-USD"
                  },
                  "quoteWalletId": {
                    "allOf": [
                      {
                        "type": "string",
                        "format": "uuid",
                        "x-readme-ref-name": "Reference.Common.Types.UUID"
                      }
                    ],
                    "description": "The UUID of the Wallet. (The default value is the master wallet id)"
                  },
                  "quoteCurrency": {
                    "allOf": [
                      {
                        "type": "string",
                        "enum": [
                          "USD",
                          "USDC"
                        ],
                        "x-readme-ref-name": "QuoteCurrency"
                      }
                    ],
                    "description": "Quote currency, e.g. USD in USDT-USD"
                  },
                  "side": {
                    "allOf": [
                      {
                        "type": "string",
                        "enum": [
                          "SELL",
                          "BUY"
                        ],
                        "x-readme-ref-name": "Side"
                      }
                    ],
                    "description": "Trade side based on baseCurrency."
                  },
                  "rfqCurrency": {
                    "allOf": [
                      {
                        "type": "string",
                        "enum": [
                          "USD",
                          "USDC",
                          "USDT",
                          "WUSD"
                        ],
                        "x-readme-ref-name": "RfqCurrency"
                      }
                    ],
                    "description": "Request for quotations currency."
                  },
                  "rfqAmount": {
                    "type": "string",
                    "format": "number",
                    "description": "Request for quotations amount."
                  },
                  "quoteId": {
                    "type": "string",
                    "description": "Quote ID. (Return id of the estimate quote interface)"
                  }
                },
                "x-readme-ref-name": "CreationTradeRequest"
              },
              "example": {
                "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                "referenceId": "143541d1-2753-4cfb-9e1e-2b57ddf5c27a",
                "baseCurrency": "USDT",
                "quoteCurrency": "USD",
                "side": "SELL",
                "rfqCurrency": "USDT",
                "rfqAmount": "100"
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