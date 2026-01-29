# Create a payout transaction

Initiates a payout transaction using the verified payout parameters, including the sub-account ID and the check-payout ID returned from the verification step.

## Tutorial

Before using this API, please refer to the <Anchor label="Integration Guide" target="_blank" href="https://developer.interlace.money/docs/payout-quick-start#/">Integration Guide</Anchor> for sample workflows.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Business Transfer",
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
    "/open-api/v3/payment": {
      "post": {
        "tags": [
          "Payouts"
        ],
        "summary": "Create a payout transaction",
        "description": "Initiates a payout transaction using the verified payout parameters, including the sub-account ID and the check-payout ID returned from the verification step.",
        "operationId": "create-payout-transaction",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "checkId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the account."
                  },
                  "checkId": {
                    "type": "string",
                    "description": "Check-payout-param ID returned by the interface"
                  }
                },
                "x-readme-ref-name": "CreatePayoutReqDTO"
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
                    },
                    "data": {
                      "required": [
                        "clientTransactionId",
                        "id"
                      ],
                      "type": "object",
                      "properties": {
                        "clientTransactionId": {
                          "type": "string",
                          "description": "Customer transaction id"
                        },
                        "id": {
                          "type": "string",
                          "description": "Business payment ID"
                        }
                      },
                      "x-readme-ref-name": "CreatePayout"
                    }
                  },
                  "x-readme-ref-name": "CreatePayoutResp"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "8cc1ee6d-9e8d-4087-a312-ae76e2b0d10b",
                    "clientTransactionId": "5471f2b7-6357-4b55-9ca5-d24eeda5ad6e"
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
                  "code": "400001",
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