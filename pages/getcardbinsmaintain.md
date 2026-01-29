# List all card BINs under maintenance

Get Infinity Card BINs under maintenance, which may affect transactions.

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
    "/open-api/v3/card/bins/maintain": {
      "get": {
        "tags": [
          "Card Bin"
        ],
        "summary": "List all card BINs under maintenance",
        "description": "Get Infinity Card BINs under maintenance, which may affect transactions.",
        "operationId": "getCardBinsMaintain",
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
                              "bin",
                              "currencies",
                              "id",
                              "network",
                              "purchaseLimit",
                              "supportPhysicalCard",
                              "type",
                              "verification"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "The id of the bin."
                              },
                              "bin": {
                                "type": "string",
                                "description": "The bank identification number (BIN), the first 6 digits of the card."
                              },
                              "type": {
                                "type": "string",
                                "description": "The type of the CardBin. type: 0-Budget Card，1-Prepaid Card",
                                "example": "0",
                                "enum": [
                                  "0",
                                  "1"
                                ]
                              },
                              "currencies": {
                                "type": "array",
                                "description": "Card Base Currency.",
                                "items": {
                                  "type": "string",
                                  "description": "Card Base Currency."
                                }
                              },
                              "network": {
                                "type": "string",
                                "description": "The network of the card.(VISA, Master)"
                              },
                              "verification": {
                                "required": [
                                  "avs",
                                  "threeDs"
                                ],
                                "type": "object",
                                "properties": {
                                  "avs": {
                                    "type": "boolean",
                                    "description": "Whether AVS check is supported"
                                  },
                                  "threeDs": {
                                    "type": "boolean",
                                    "description": "Whether to support 3DS verification"
                                  }
                                },
                                "description": "Validation information",
                                "x-readme-ref-name": "CardBinVerification"
                              },
                              "purchaseLimit": {
                                "required": [
                                  "day",
                                  "lifetime",
                                  "single"
                                ],
                                "type": "object",
                                "properties": {
                                  "day": {
                                    "type": "string",
                                    "description": "Daily purchase limit (/ indicates no limit)"
                                  },
                                  "single": {
                                    "type": "string",
                                    "description": "Single purchase limit (/ indicates no limit)"
                                  },
                                  "lifetime": {
                                    "type": "string",
                                    "description": "Lifetime purchase limit (/ indicates no limit)\n\ntime period never expires\nTotal purchase limit during the life of the card"
                                  }
                                },
                                "description": "Purchase Limit",
                                "x-readme-ref-name": "CardBinPurchaseLimit"
                              },
                              "supportPhysicalCard": {
                                "type": "boolean",
                                "description": "Is support physicalCard"
                              },
                              "extend": {
                                "type": "object",
                                "properties": {
                                  "isSupportGoogleWallet": {
                                    "type": "boolean",
                                    "description": "is support google wallet"
                                  },
                                  "isSupportApplePay": {
                                    "type": "boolean",
                                    "description": "is support apple pay"
                                  }
                                },
                                "description": "extend information",
                                "x-readme-ref-name": "CardBinExtendDTO"
                              }
                            },
                            "description": "List of data items",
                            "x-readme-ref-name": "CardBin"
                          }
                        },
                        "total": {
                          "type": "integer",
                          "description": "Total number of records",
                          "format": "int64"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "PageResourceCardBin"
                    }
                  },
                  "description": "card bin resources page",
                  "x-readme-ref-name": "CardBinPageResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": "1926684703962181633",
                        "bin": "559666",
                        "type": 1,
                        "currencies": [
                          "USD"
                        ],
                        "network": "Master",
                        "verification": {
                          "avs": true,
                          "threeDs": false
                        },
                        "purchaseLimit": {
                          "day": "1000000",
                          "single": "1000000",
                          "lifetime": "1000000"
                        },
                        "supportPhysicalCard": false
                      },
                      {
                        "id": "1926684703681163265",
                        "bin": "559666",
                        "type": 0,
                        "currencies": [
                          "USD"
                        ],
                        "network": "Master",
                        "verification": {
                          "avs": true,
                          "threeDs": false
                        },
                        "purchaseLimit": {
                          "day": "1000000",
                          "single": "1000000",
                          "lifetime": "1000000"
                        },
                        "supportPhysicalCard": false
                      }
                    ],
                    "total": 94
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