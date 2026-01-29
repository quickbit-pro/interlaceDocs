# Get refund gas fee

Preview blockchain refund gas fee.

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
    "/open-api/v3/cryptoconnect/refunds/fees": {
      "post": {
        "operationId": "cryptoconnect-get-refund-gasfee",
        "summary": "Get refund gas fee",
        "description": "Preview blockchain refund gas fee.",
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
                      "description": "Data"
                    }
                  }
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": [
                    {
                      "amount": "0.2",
                      "currency": "USDC",
                      "type": "GAS"
                    }
                  ]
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
          "Blockchain Refund"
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
                    "description": "Blockchains on which the selected currency is supported.For more info, https://developer.interlace.money/docs/supported-chains-and-currencies"
                  }
                },
                "x-readme-ref-name": "BlockchainRefundPreviewRequest"
              },
              "example": {
                "currency": "USDT",
                "chain": "TRX"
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