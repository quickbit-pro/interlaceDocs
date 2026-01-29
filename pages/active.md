# Activate Scan-to-Pay for Customer

Merchant use this API to activate
Scan-to-Pay services for customers in specified
countries/currencies. Once activated, customers
can make payments using Scan-to-Pay in those regions.


# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "SCAN TO PAY",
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
    "/open-api/v3/scan2pay/active": {
      "post": {
        "tags": [
          "Customer"
        ],
        "summary": "Activate Scan-to-Pay for Customer",
        "description": "Merchant use this API to activate\nScan-to-Pay services for customers in specified\ncountries/currencies. Once activated, customers\ncan make payments using Scan-to-Pay in those regions.\n",
        "operationId": "active",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "country",
                  "merchantCustomerId"
                ],
                "type": "object",
                "properties": {
                  "country": {
                    "pattern": "^[A-Z]{2}$",
                    "type": "string",
                    "description": "Country code",
                    "example": "VN"
                  },
                  "merchantCustomerId": {
                    "pattern": "^[A-Za-z0-9_-]{1,64}$",
                    "type": "string",
                    "description": "Customer information identifier",
                    "example": "1986466477083709441"
                  }
                },
                "x-readme-ref-name": "ActiveReqDTO"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "success",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Business code, 000000 means success",
                      "example": "000000"
                    },
                    "message": {
                      "type": "string",
                      "description": "Message description",
                      "example": "success"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "merchantCustomerId": {
                          "type": "string",
                          "description": "Unique case identifier for KYC.",
                          "example": "194285785469288448"
                        },
                        "status": {
                          "type": "string",
                          "description": "Activation status",
                          "example": "ACTIVATED"
                        },
                        "country": {
                          "type": "string",
                          "description": "Country code",
                          "example": "HK"
                        }
                      },
                      "description": "Response data, null if error",
                      "x-readme-ref-name": "ActiveRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiResultActiveRespDTO"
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