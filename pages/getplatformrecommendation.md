# Query card BIN for high success rate transaction scenarios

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
    "/open-api/v3/cards/consumption-recommendation": {
      "get": {
        "tags": [
          "Common"
        ],
        "summary": "Query card BIN for high success rate transaction scenarios",
        "operationId": "getPlatformRecommendation",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account.",
              "format": "uuid"
            }
          },
          {
            "name": "binId",
            "in": "query",
            "description": "The Id of the bin.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The Id of the bin."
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
                      "type": "array",
                      "description": "result",
                      "items": {
                        "required": [
                          "platformLabel",
                          "successRate"
                        ],
                        "type": "object",
                        "properties": {
                          "successRate": {
                            "type": "number",
                            "description": "transaction success rate"
                          },
                          "platformLabel": {
                            "type": "string",
                            "description": "transaction platform"
                          }
                        },
                        "description": "result",
                        "x-readme-ref-name": "PlatformAndSuccessRateResponse"
                      }
                    }
                  },
                  "x-readme-ref-name": "PlatformRecommendationRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": [
                    {
                      "successRate": 1,
                      "platformLabel": "Shopee"
                    },
                    {
                      "successRate": 1,
                      "platformLabel": "Meituan"
                    },
                    {
                      "successRate": 1,
                      "platformLabel": "Facebook"
                    },
                    {
                      "successRate": 0.8,
                      "platformLabel": "Agoda"
                    }
                  ]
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