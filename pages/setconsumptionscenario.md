# Set Infinity Card transaction scenarios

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
    "/open-api/v3/cards/{id}/consumption-scenarios": {
      "post": {
        "tags": [
          "Common"
        ],
        "summary": "Set Infinity Card transaction scenarios",
        "operationId": "setConsumptionScenario",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The UUID of the card.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the card.",
              "format": "uuid"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "scenes",
                  "type"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account.",
                    "format": "uuid"
                  },
                  "scenes": {
                    "type": "array",
                    "description": "Collection of IDs for Infinity Card transaction scenarios",
                    "items": {
                      "type": "integer",
                      "description": "Collection of IDs for Infinity Card transaction scenarios",
                      "format": "int32"
                    }
                  },
                  "type": {
                    "type": "string",
                    "description": "Whitelist or blacklist",
                    "enum": [
                      "WHITE_LIST",
                      "BLACK_LIST"
                    ]
                  }
                },
                "x-readme-ref-name": "UpdateConsumptionScenarioReqDTO"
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
                        "id": {
                          "type": "string",
                          "description": "The UUID of the card."
                        },
                        "accountId": {
                          "type": "string",
                          "description": "The UUID of the Account."
                        },
                        "scenes": {
                          "type": "array",
                          "description": "Collection of IDs for Infinity Card transaction scenarios",
                          "items": {
                            "type": "integer",
                            "description": "Collection of IDs for Infinity Card transaction scenarios",
                            "format": "int32"
                          }
                        },
                        "type": {
                          "type": "string",
                          "description": "Whitelist or blacklist",
                          "enum": [
                            "WHITE_LIST",
                            "BLACK_LIST"
                          ]
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "CardSceneResource"
                    }
                  },
                  "description": "CardSceneResource",
                  "x-readme-ref-name": "CardSceneResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "db3504cb-c9de-47d9-908f-55a8c6604cfc",
                    "accountId": "27b770ec-37a5-44ce-9810-6d6a40ef69d9",
                    "scenes": [
                      205,
                      43
                    ],
                    "type": "WHITE_LIST"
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