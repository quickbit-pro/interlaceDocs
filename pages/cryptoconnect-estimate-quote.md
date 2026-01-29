# Get an estimate quote

Preview exchange rates and fees.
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
    "/open-api/v3/cryptoconnect/convert/estimate-quote": {
      "post": {
        "operationId": "cryptoconnect-estimate-quote",
        "summary": "Get an estimate quote",
        "description": "Preview exchange rates and fees.\n<br />\nNote: Exchange services for BTC/ETH are temporarily not supported.",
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
                            "id",
                            "baseCurrency",
                            "baseAmount",
                            "quoteCurrency",
                            "quoteAmount",
                            "side",
                            "rate",
                            "rfqCurrency",
                            "rfqAmount",
                            "fee",
                            "feeCurrency",
                            "quoteTime",
                            "ttlMs"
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
                              "description": "Base currency, e.g. USDT in USDT-USDC"
                            },
                            "baseAmount": {
                              "type": "string",
                              "format": "number",
                              "description": "Base amount for base currency."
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
                              "description": "Quote currency, e.g. USDC in USDT-USDC"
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
                            "quoteTime": {
                              "type": "string",
                              "format": "timestamp",
                              "description": "timestamp."
                            },
                            "ttlMs": {
                              "type": "string",
                              "format": "number",
                              "description": "Offer validity in milliseconds."
                            }
                          },
                          "x-readme-ref-name": "SwapQuotation"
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
                    "id": "60de9a70-e58a-429c-a4de-ca5899f535c3",
                    "baseCurrency": "USDT",
                    "baseAmount": "100",
                    "quoteCurrency": "USD",
                    "quoteAmount": "99.5",
                    "side": "SELL",
                    "rate": "1",
                    "rfqAmount": "100",
                    "rfqCurrency": "USDT",
                    "fee": "0.5",
                    "feeCurrency": "USDT",
                    "ttlMs": "60000",
                    "quoteTime": "1752743982396"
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
          "Convert"
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "required": [
                  "accountId",
                  "baseCurrency",
                  "quoteCurrency",
                  "side",
                  "rfqCurrency",
                  "rfqAmount"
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
                  }
                },
                "x-readme-ref-name": "QuotationRequest"
              },
              "example": {
                "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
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