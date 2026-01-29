# Generate cardholder identity URL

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
    "/open-api/v3/physical-cards/{id}/cardholder-identity/url": {
      "post": {
        "tags": [
          "Physical Card"
        ],
        "summary": "Generate cardholder identity URL",
        "operationId": "cardholder-identity",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The UUID of the Card.",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account."
                  }
                },
                "x-readme-ref-name": "CardholderIdentityUrlReqDTO"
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
                        "verificationUrl": {
                          "type": "string",
                          "description": "URL for real-name authentication"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "VerificationURLResource"
                    }
                  },
                  "description": "verification URL resource",
                  "x-readme-ref-name": "VerificationUrlResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "verificationUrl": "https://verify-sandbox.plaid.com/verify/idv_eVwhpLi528jzhb?key=993e582080c96c70e6b36a040765846f"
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