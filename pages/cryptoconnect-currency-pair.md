# Get a trade currency pair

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
    "/open-api/v3/cryptoconnect/convert/currency-pair": {
      "get": {
        "operationId": "cryptoconnect-currency-pair",
        "summary": "Get a trade currency pair",
        "description": "Note: Exchange services for BTC/ETH are temporarily not supported.",
        "parameters": [
          {
            "name": "fromCurrency",
            "in": "query",
            "required": true,
            "description": "Currency to convert from, e.g. USDT",
            "schema": {
              "type": "string",
              "enum": [
                "USD",
                "USDC",
                "USDT",
                "WUSD"
              ],
              "x-readme-ref-name": "RfqCurrency"
            },
            "explode": false
          },
          {
            "name": "toCurrency",
            "in": "query",
            "required": true,
            "description": "Currency to convert to, e.g. USDC",
            "schema": {
              "type": "string",
              "enum": [
                "USD",
                "USDC",
                "USDT",
                "WUSD"
              ],
              "x-readme-ref-name": "RfqCurrency"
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
                            "symbol",
                            "baseCurrency",
                            "baseMin",
                            "quoteCurrency",
                            "quoteMin"
                          ],
                          "properties": {
                            "symbol": {
                              "type": "string",
                              "description": "The trading symbol to query"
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
                            "baseMin": {
                              "type": "string",
                              "format": "number",
                              "description": "Minimum amount of base currency"
                            },
                            "baseMax": {
                              "type": "string",
                              "format": "number",
                              "description": "Maximum amount of base currency"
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
                            "quoteMin": {
                              "type": "string",
                              "format": "number",
                              "description": "Minimum amount of quote currency"
                            },
                            "quoteMax": {
                              "type": "string",
                              "format": "number",
                              "description": "Maximum amount of quote currency"
                            }
                          },
                          "x-readme-ref-name": "CurrencyPair"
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
                    "symbol": "USDC-USD",
                    "baseCurrency": "USDC",
                    "baseMin": "0.5",
                    "quoteCurrency": "USD",
                    "quoteMin": "0.5"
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