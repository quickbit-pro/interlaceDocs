# Webhook call

This API provides a manual retry mechanism for webhook events that were not successfully delivered. Clients can call this endpoint to trigger a resend attempt for specified webhook records, ensuring reliable message delivery in cases where automatic delivery has failed.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Core Resource",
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
    "/open-api/v3/webhook/call": {
      "post": {
        "tags": [
          "Common Interface"
        ],
        "summary": "Webhook call",
        "description": "This API provides a manual retry mechanism for webhook events that were not successfully delivered. Clients can call this endpoint to trigger a resend attempt for specified webhook records, ensuring reliable message delivery in cases where automatic delivery has failed.",
        "operationId": "getWebhookCall",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "webhookIds"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "Account ID",
                    "example": "ca0a5c6d-ee96-4c44-82f1-dc306d325d8e"
                  },
                  "webhookIds": {
                    "type": "array",
                    "description": "Webhook IDs",
                    "items": {
                      "type": "string",
                      "description": "Webhook IDs"
                    }
                  }
                },
                "x-readme-ref-name": "WebhookCallDTO"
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
                  "code": "200",
                  "message": "message",
                  "data": {}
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