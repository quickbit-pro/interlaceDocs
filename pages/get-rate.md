# Get exchange rate

Retrieves the current exchange rate between two specified currencies.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Business Transfer",
    "description": "Interface Developer Document",
    "version": "v3"
  },
  "externalDocs": {
    "description": "Interface Developer",
    "url": "https://developer.interlace.money/"
  },
  "servers": [
    {
      "url": "https://api-sandbox.interlace.money",
      "description": "Sandbox"
    }
  ],
  "paths": {
    "/open-api/v3/payment/rate": {
      "get": {
        "tags": [
          "Payouts"
        ],
        "summary": "Get exchange rate",
        "description": "Retrieves the current exchange rate between two specified currencies.",
        "operationId": "get-rate",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the account."
            }
          },
          {
            "name": "fromCurrency",
            "in": "query",
            "description": "From currency.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "From currency.",
              "enum": [
                "CNH",
                "USD",
                "HKD",
                "GBP",
                "EUR",
                "AUD",
                "AED",
                "ILS",
                "CAD",
                "SGD",
                "MYR",
                "JPY",
                "IDR"
              ]
            }
          },
          {
            "name": "toCurrency",
            "in": "query",
            "description": "To currency.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "To currency.",
              "enum": [
                "CNH",
                "USD",
                "HKD",
                "GBP",
                "EUR",
                "AUD",
                "AED",
                "ILS",
                "CAD",
                "SGD",
                "MYR",
                "JPY",
                "IDR"
              ]
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "application/json": {
                "schema": {
                  "required": [
                    "data"
                  ],
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Error code",
                      "example": "400001"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message",
                      "example": "Invalid parameter"
                    },
                    "data": {
                      "required": [
                        "fromCurrency",
                        "rate",
                        "toCurrency"
                      ],
                      "type": "object",
                      "properties": {
                        "rate": {
                          "type": "string",
                          "description": "Transaction rate."
                        },
                        "fromCurrency": {
                          "type": "string",
                          "description": "From currency."
                        },
                        "toCurrency": {
                          "type": "string",
                          "description": "To currency."
                        }
                      },
                      "description": "Data",
                      "x-readme-ref-name": "GetRate"
                    }
                  },
                  "x-readme-ref-name": "GetReteRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "rate": "7.7275",
                    "fromCurrency": "USD",
                    "toCurrency": "HKD"
                  }
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Error code",
                      "example": "400001"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message",
                      "example": "Invalid parameter"
                    }
                  },
                  "x-readme-ref-name": "ErrorResult"
                },
                "example": {
                  "code": "400001",
                  "message": "Invalid parameter"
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
        "description": "API Key",
        "name": "x-access-token",
        "in": "header"
      }
    }
  }
}
```