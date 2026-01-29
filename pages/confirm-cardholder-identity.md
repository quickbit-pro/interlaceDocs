# Confirm cardholder identity

Only Mainland Chinese second-generation ID cards are supported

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
    "/open-api/v3/physical-cards/{id}/cardholder-identity/id-card": {
      "post": {
        "tags": [
          "Physical Card"
        ],
        "summary": "Confirm cardholder identity",
        "description": "Only Mainland Chinese second-generation ID cards are supported",
        "operationId": "confirm-cardholder-identity",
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
                  "accountId",
                  "backAttachmentId",
                  "frontAttachmentId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account."
                  },
                  "frontAttachmentId": {
                    "type": "string",
                    "description": "Attachment id on the front of the ID card."
                  },
                  "backAttachmentId": {
                    "type": "string",
                    "description": "Attachment id on the back of the ID card."
                  }
                },
                "x-readme-ref-name": "ConfirmCardholderIdentityCNRICReqDTO"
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
                        "success": {
                          "type": "boolean"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "VerificationIdCardResource"
                    }
                  },
                  "description": "verification ID Card resource",
                  "x-readme-ref-name": "VerificationIdCardResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "success": true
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