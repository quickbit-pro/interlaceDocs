# Batch delete Card

Deleted cards cannot be restored.
- For prepaid cards, any remaining balance will be automatically transferred to the Infinity Account.
- If a refund is issued after the card has been deleted, the refunded amount will be transferred to the Infinity Account on a T+1 basis.
- For budget cards, any refund that occurs after deletion will continue to be credited back to the original budget.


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
    "/open-api/v3/cards-batch": {
      "delete": {
        "tags": [
          "Card"
        ],
        "summary": "Batch delete Card",
        "description": "Deleted cards cannot be restored.\n- For prepaid cards, any remaining balance will be automatically transferred to the Infinity Account.\n- If a refund is issued after the card has been deleted, the refunded amount will be transferred to the Infinity Account on a T+1 basis.\n- For budget cards, any refund that occurs after deletion will continue to be credited back to the original budget.\n",
        "operationId": "batchRemoveCard",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "type": "array",
                "items": {
                  "required": [
                    "accountId",
                    "cardId"
                  ],
                  "type": "object",
                  "properties": {
                    "accountId": {
                      "type": "string",
                      "description": "account id"
                    },
                    "cardId": {
                      "type": "string",
                      "description": "card id"
                    }
                  },
                  "description": "batch delete card request",
                  "x-readme-ref-name": "BatchDeleteCardRequest"
                }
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
                    "taskId": {
                      "type": "string"
                    }
                  },
                  "description": "batch delete card response",
                  "x-readme-ref-name": "BatchDeleteCardResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "taskId": "2009191717830852610"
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