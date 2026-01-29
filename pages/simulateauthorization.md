# Simulate Card Authorization Requests

Simple endpoint to simulate authorization requests. Only available on `sandbox` environment.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Testing",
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
    "/open-api/v3/vcc/simulate/auth": {
      "post": {
        "tags": [
          "Test"
        ],
        "summary": "Simulate Card Authorization Requests",
        "description": "Simple endpoint to simulate authorization requests. Only available on `sandbox` environment.",
        "operationId": "simulateAuthorization",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "amount",
                  "cardId"
                ],
                "type": "object",
                "properties": {
                  "cardId": {
                    "type": "string",
                    "description": "card id"
                  },
                  "amount": {
                    "maximum": 10000,
                    "type": "string",
                    "description": "USD amount",
                    "example": "10"
                  },
                  "merchantName": {
                    "type": "string",
                    "description": "merchant name",
                    "example": "AMZ *BOX 123"
                  }
                },
                "description": "simulate authorization request",
                "x-readme-ref-name": "SimulateAuthorizationRequest"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "reasonCode": {
                      "type": "string",
                      "description": "reason code"
                    },
                    "responseCode": {
                      "type": "string",
                      "description": "response code"
                    }
                  },
                  "description": "simulate authorization response",
                  "x-readme-ref-name": "SimulateAuthorizationResponse"
                },
                "example": {
                  "reasonCode": "APPROVE",
                  "responseCode": "APPROVE"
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
                  "code": "40001",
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