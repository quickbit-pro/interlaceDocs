# Get a blockchain transfer KYT

Returns transfer KYT information of blockchain deposit.

# OpenAPI definition

```json
{
  "openapi": "3.0.0",
  "info": {
    "title": "Crypto Connect",
    "version": "v3"
  },
  "externalDocs": {
    "url": "https://developer.interlace.money",
    "description": "Interface Developer"
  },
  "tags": [
    {
      "name": "Blockchain Transfer"
    }
  ],
  "paths": {
    "/open-api/v3/cryptoconnect/transfers/{id}/kyt": {
      "get": {
        "operationId": "cryptoconnect-get-transfer-kyt",
        "summary": "Get a blockchain transfer KYT",
        "description": "Returns transfer KYT information of blockchain deposit.",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "description": "The UUID of the BlockchainBlockchainTransfer.",
            "schema": {
              "type": "string",
              "format": "uuid",
              "x-readme-ref-name": "Reference.Common.Types.UUID"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "The request has succeeded.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "required": [
                    "code",
                    "message",
                    "data"
                  ],
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Message"
                    },
                    "data": {
                      "allOf": [
                        {
                          "type": "object",
                          "required": [
                            "score",
                            "riskLevel"
                          ],
                          "properties": {
                            "score": {
                              "type": "string",
                              "format": "number",
                              "description": "Score."
                            },
                            "riskLevel": {
                              "type": "string",
                              "enum": [
                                "LOW",
                                "MIDDLE",
                                "HIGH",
                                "SEVERE"
                              ],
                              "description": "KYT risk level."
                            },
                            "details": {
                              "type": "array",
                              "items": {
                                "type": "object",
                                "required": [
                                  "strategy"
                                ],
                                "properties": {
                                  "strategy": {
                                    "type": "string",
                                    "description": "Strategy name."
                                  }
                                },
                                "x-readme-ref-name": "BlockchainTransferRiskDetail"
                              }
                            }
                          },
                          "x-readme-ref-name": "BlockchainTransferRisk"
                        }
                      ],
                      "description": "Data"
                    }
                  }
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "score": "60",
                    "riskLevel": "LOW",
                    "details": [
                      {
                        "strategy": "Fraud Shop"
                      },
                      {
                        "strategy": "Underground Bank"
                      },
                      {
                        "strategy": "Money Mule"
                      }
                    ]
                  }
                }
              }
            }
          },
          "400": {
            "description": "The server could not understand the request due to invalid syntax.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "allOf": [
                    {
                      "type": "object",
                      "required": [
                        "code",
                        "message"
                      ],
                      "properties": {
                        "code": {
                          "type": "string",
                          "description": "Code"
                        },
                        "message": {
                          "type": "string",
                          "description": "Message"
                        }
                      },
                      "x-readme-ref-name": "Reference.Common.ErrorResult"
                    }
                  ],
                  "example": {
                    "code": "400001",
                    "message": "Invalid parameter"
                  },
                  "x-readme-ref-name": "Reference.Common.InvalidParameterErrorResult"
                }
              }
            }
          },
          "403": {
            "description": "Access is forbidden.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "allOf": [
                    {
                      "type": "object",
                      "required": [
                        "code",
                        "message"
                      ],
                      "properties": {
                        "code": {
                          "type": "string",
                          "description": "Code"
                        },
                        "message": {
                          "type": "string",
                          "description": "Message"
                        }
                      },
                      "x-readme-ref-name": "Reference.Common.ErrorResult"
                    }
                  ],
                  "example": {
                    "code": "403000",
                    "message": "Permission denied"
                  },
                  "x-readme-ref-name": "Reference.Common.ForbiddenErrorResult"
                }
              }
            }
          }
        },
        "tags": [
          "Blockchain Transfer"
        ],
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
        "in": "header",
        "name": "x-access-token"
      }
    }
  },
  "servers": [
    {
      "url": "https://api-sandbox.interlace.money",
      "description": "Sandbox",
      "variables": {}
    }
  ]
}
```