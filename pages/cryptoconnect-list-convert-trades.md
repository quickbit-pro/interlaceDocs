# List all trades

Searches for convert trades.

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
      "get": {
        "operationId": "cryptoconnect-list-convert-trades",
        "summary": "List all trades",
        "description": "Searches for convert trades.",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "required": false,
            "description": "The UUID of the Trade.",
            "schema": {
              "type": "string",
              "format": "uuid",
              "x-readme-ref-name": "Reference.Common.Types.UUID"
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
            "description": "Trade start time.",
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
            "description": "Trade end time.",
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
                              },
                              "description": "Data list"
                            }
                          },
                          "x-readme-ref-name": "TradePagination"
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
                        "id": "85feff81-b150-4a21-be75-e88498e9d1a6",
                        "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                        "symbol": "USDT-USD",
                        "baseWalletId": "d7bca4df-5671-4250-a644-8811bb1c31fc",
                        "baseCurrency": "USDT",
                        "baseAmount": "99.5",
                        "quoteCurrency": "USD",
                        "quoteAmount": "100",
                        "side": "BUY",
                        "rate": "1",
                        "fee": "0.5",
                        "feeCurrency": "USD",
                        "status": "COMPLETE",
                        "referenceId": "143541d1-2753-4cfb-9e1e-2b57ddf5c27a",
                        "createTime": "1752744004537",
                        "completeTime": "1752744005500"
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
          "Convert"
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