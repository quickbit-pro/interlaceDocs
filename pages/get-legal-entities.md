# Get Legal Entity

Retrieves details of a specific legal entity using its unique ID.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Business Account",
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
    "/open-api/v3/business/account/{accountId}/legal-entity/{id}": {
      "get": {
        "tags": [
          "Account Onboarding"
        ],
        "summary": "Get Legal Entity",
        "description": "Retrieves details of a specific legal entity using its unique ID.",
        "operationId": "get-legal-entities",
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "success",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Business code, 000000 means success",
                      "example": "000000"
                    },
                    "message": {
                      "type": "string",
                      "description": "Message description",
                      "example": "success"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "accountId": {
                          "type": "string",
                          "description": "The UUID of the Account.",
                          "example": "123e4567-e89b-12d3-a456-426614174000"
                        },
                        "accountName": {
                          "type": "string",
                          "description": "Account Name",
                          "example": "My Business Account"
                        },
                        "id": {
                          "type": "string",
                          "description": "Unique ID generated for the entity.",
                          "example": "123e4567-e89b-12d3-a456-426614174000"
                        },
                        "status": {
                          "type": "string",
                          "description": "Status of the legal entity onboarding process:\n- **PENDING** — The application has been submitted and is awaiting processing.\n- **PROCESSING** — The application is under review or verification.\n- **AWAIT_ADDITIONAL** — Additional information or documents are required from the applicant.\n- **REVIEW_ADDITIONAL** — The additional documents submitted are being reviewed.\n- **REQUEST** — The entity has requested activation or modification.\n- **FROZEN** — The account or entity has been temporarily frozen due to compliance or risk reasons.\n- **FAILED** — The onboarding or verification process failed.\n- **DELETED** — The entity record has been deleted or permanently deactivated.\n- **INACTIVE** — The entity or account exists but is not yet active.\n- **ACTIVE** — The entity or account is fully active and operational.\n",
                          "example": "PENDING",
                          "enum": [
                            "PENDING",
                            "PROCESSING",
                            "AWAIT_ADDITIONAL",
                            "REVIEW_ADDITIONAL",
                            "REQUEST",
                            "FROZEN",
                            "FAILED",
                            "DELETED",
                            "INACTIVE",
                            "ACTIVE"
                          ]
                        }
                      },
                      "description": "Response data, null if error",
                      "x-readme-ref-name": "CreateLegalEntitiesRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiPageResultGetLegalEntitiesRespDTO"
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