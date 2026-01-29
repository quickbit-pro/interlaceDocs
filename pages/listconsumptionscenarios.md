# List all Infinity Card transaction scenarios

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
    "/open-api/v3/card/sys/consumption-scenarios": {
      "get": {
        "tags": [
          "Common"
        ],
        "summary": "List all Infinity Card transaction scenarios",
        "operationId": "listConsumptionScenarios",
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
            "name": "limit",
            "in": "query",
            "description": "Limits the number of items to be returned.",
            "required": false,
            "schema": {
              "maximum": 100,
              "minimum": 1,
              "type": "string",
              "description": "Limits the number of items to be returned.",
              "format": "number",
              "example": 10,
              "default": "100"
            },
            "example": 10
          },
          {
            "name": "page",
            "in": "query",
            "description": "The page to be returned, counting from 1 as the first page.",
            "required": false,
            "schema": {
              "minimum": 1,
              "type": "string",
              "description": "The page to be returned, counting from 1 as the first page.",
              "format": "number",
              "example": 1,
              "default": "1"
            },
            "example": 1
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
                        "list": {
                          "type": "array",
                          "description": "List of data items",
                          "items": {
                            "required": [
                              "id",
                              "name"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "integer",
                                "description": "Transaction scenario id",
                                "format": "int32"
                              },
                              "name": {
                                "type": "string",
                                "description": "Transaction scenario name"
                              }
                            },
                            "description": "List of data items",
                            "x-readme-ref-name": "ConsumptionScenario"
                          }
                        },
                        "total": {
                          "type": "integer",
                          "description": "Total number of records",
                          "format": "int64"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "PageResourceConsumptionScenario"
                    }
                  },
                  "description": "consumption scenarios page ",
                  "x-readme-ref-name": "ConsumptionScenariosPageResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": 205,
                        "name": "Uber"
                      },
                      {
                        "id": 43,
                        "name": "Alibaba"
                      }
                    ],
                    "total": 40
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