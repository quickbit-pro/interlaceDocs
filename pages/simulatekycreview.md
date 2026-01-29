# Simulate KYC Review

Simple endpoint to simulate kyc review requests. Only available on `sandbox` environment.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Testing",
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
    "/open-api/v3/vcc/simulate/kyc/review": {
      "post": {
        "tags": [
          "Test"
        ],
        "summary": "Simulate KYC Review",
        "description": "Simple endpoint to simulate kyc review requests. Only available on `sandbox` environment.",
        "operationId": "simulateKycReview",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "status"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the account.",
                    "format": "uuid"
                  },
                  "status": {
                    "type": "string",
                    "description": "The status to which the account should be updated.",
                    "example": "Passed",
                    "enum": [
                      "Passed",
                      "Canceled"
                    ]
                  },
                  "message": {
                    "type": "string",
                    "description": "Optional message or reason for the KYC review status."
                  }
                },
                "x-readme-ref-name": "SimulateKycReviewRequest"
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
                    "reasonCode": {
                      "type": "string",
                      "description": "reason code"
                    },
                    "responseCode": {
                      "type": "string",
                      "description": "response code"
                    }
                  },
                  "description": "simulate authorization response",
                  "x-readme-ref-name": "SimulateAuthorizationResponse"
                },
                "example": {
                  "reasonCode": "APPROVE",
                  "responseCode": "APPROVE"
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