# List all physical card fees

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
    "/open-api/v3/physical-cards/fees": {
      "get": {
        "tags": [
          "Physical Card"
        ],
        "summary": "List all physical card fees",
        "operationId": "getPhysicalCardFees",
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
          },
          {
            "name": "zone",
            "in": "query",
            "description": "country (ISO 3166-1 alpha-2), province or region",
            "required": false,
            "schema": {
              "type": "string",
              "description": "country (ISO 3166-1 alpha-2), province or region"
            }
          },
          {
            "name": "toMailCardCount",
            "in": "query",
            "description": "Number of physical cards to be mailed (1-100).",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Number of physical cards to be mailed (1-100)."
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
            "description": "The page to be returned, counting from 0 as the first page.",
            "required": false,
            "schema": {
              "minimum": 1,
              "type": "string",
              "description": "The page to be returned, counting from 0 as the first page.",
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
                      "items": {
                        "required": [
                          "amount",
                          "currency",
                          "feeType"
                        ],
                        "type": "object",
                        "properties": {
                          "amount": {
                            "type": "string",
                            "description": "Magnitude of the amount."
                          },
                          "currency": {
                            "type": "string",
                            "description": "Currency code for the amount."
                          },
                          "feeType": {
                            "type": "string",
                            "description": "fee type: 0-Card Production Fee，1-Card Mailing Fee",
                            "example": "0",
                            "enum": [
                              "0",
                              "1"
                            ]
                          }
                        },
                        "x-readme-ref-name": "Fee"
                      }
                    }
                  },
                  "x-readme-ref-name": "FeeListRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": [
                    {
                      "amount": 2,
                      "currency": "USD",
                      "feeType": "0"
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
                  "code": -1,
                  "message": "Request is abnormal, contact customer service"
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