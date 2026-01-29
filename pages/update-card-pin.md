# Update PIN

**PIN Code Rules**

1. **Length**<br>
   The PIN must be exactly 6 digits.

2. **No repeated digits**<br>
   It must not contain any sequence of three identical digits.<br>
   Not allowed: `111`, `222`, `999`

3. **No sequential digits**<br>
   No three consecutive increasing or decreasing digits.<br>
   Examples not allowed: `123`, `234`, `789`, `890`, `098`, `321`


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
    "/open-api/v3/cards/{id}/pin": {
      "put": {
        "tags": [
          "Security"
        ],
        "summary": "Update PIN",
        "description": "**PIN Code Rules**\n\n1. **Length**<br>\n   The PIN must be exactly 6 digits.\n\n2. **No repeated digits**<br>\n   It must not contain any sequence of three identical digits.<br>\n   Not allowed: `111`, `222`, `999`\n\n3. **No sequential digits**<br>\n   No three consecutive increasing or decreasing digits.<br>\n   Examples not allowed: `123`, `234`, `789`, `890`, `098`, `321`\n",
        "operationId": "update-card-pin",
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
                  "pin"
                ],
                "type": "object",
                "properties": {
                  "pin": {
                    "maxLength": 6,
                    "minLength": 6,
                    "pattern": "^\\d{6}$",
                    "type": "string",
                    "description": "The pin code used for transaction PIN and ATM PIN. Pin can be 6 digits long."
                  },
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account."
                  }
                },
                "x-readme-ref-name": "UpdatePINReqDTO"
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
                      "x-readme-ref-name": "UpdateCardPinResource"
                    }
                  },
                  "description": "Update Card Pin Response resource",
                  "x-readme-ref-name": "UpdateCardPinResponse"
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