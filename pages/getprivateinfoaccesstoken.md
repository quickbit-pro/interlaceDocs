# Get Card Access Token

This endpoint generates a one-time access token for a specific card.
The access token is required by the Interlace iframe component to securely retrieve and display sensitive card information (such as card number, expiration date, and CVV).

The token is valid for 5 minutes.

The token is single-use only — once consumed, it cannot be reused.

For clients without PCI DSS Level 1 certification, sensitive card data is never exposed directly through this API response; decryption and rendering are handled exclusively by the iframe component.

For clients with PCI DSS Level 1 certification, alternative integration options may be available subject to compliance approval.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Infinity Card",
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
    "/open-api/v3/cards/{id}/private-info/access-token": {
      "get": {
        "tags": [
          "Iframe"
        ],
        "summary": "Get Card Access Token",
        "description": "This endpoint generates a one-time access token for a specific card.\nThe access token is required by the Interlace iframe component to securely retrieve and display sensitive card information (such as card number, expiration date, and CVV).\n\nThe token is valid for 5 minutes.\n\nThe token is single-use only — once consumed, it cannot be reused.\n\nFor clients without PCI DSS Level 1 certification, sensitive card data is never exposed directly through this API response; decryption and rendering are handled exclusively by the iframe component.\n\nFor clients with PCI DSS Level 1 certification, alternative integration options may be available subject to compliance approval.",
        "operationId": "getPrivateInfoAccessToken",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The UUID of the Card.",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account.",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Return code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "accessToken": {
                          "type": "string"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "PrivateInfoAccessTokenResource"
                    }
                  },
                  "x-readme-ref-name": "PrivateInfoAccessTokenResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "accessToken": "0f44c35ee86e8e5633e0ea3b43f9d05c95f82e82922e4e1de54b5aaa4aa5859e"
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
                  "code": "40000",
                  "message": "Invalid card id"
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