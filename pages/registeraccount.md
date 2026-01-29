# Register an account

Account registration interface, used to register a new user account with required information.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Core Resource",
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
    "/open-api/v3/accounts/register": {
      "post": {
        "tags": [
          "Accounts"
        ],
        "summary": "Register an account",
        "description": "Account registration interface, used to register a new user account with required information.",
        "operationId": "registerAccount",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "email",
                  "name",
                  "parentAccountId"
                ],
                "type": "object",
                "properties": {
                  "phoneCountryCode": {
                    "maxLength": 3,
                    "type": "string",
                    "description": "The international dialing code of the user's mobile number, numbers only, no \"+\", length ≤ 3. Example: 86",
                    "example": "86"
                  },
                  "phoneNumber": {
                    "type": "string",
                    "description": "User's phone number with the country code. Example: 14155552671",
                    "example": "14155552671"
                  },
                  "email": {
                    "type": "string",
                    "description": "User's email address. Example: user@gmail.com",
                    "example": "user@gmail.com"
                  },
                  "name": {
                    "type": "string",
                    "description": "Name of the account holder. Example: John Smith",
                    "example": "John Smith"
                  },
                  "parentAccountId": {
                    "type": "string",
                    "description": "For Gateway mode clients, this field must be the master-merchant account ID.\nFor Distributor mode clients, if the downstream merchant operates in Gateway mode, this field must be the master-merchant account ID.\nSub-merchant account IDs are not supported."
                  }
                },
                "x-readme-ref-name": "AccountRegisterReqDTO"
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
                      "required": [
                        "createTime",
                        "displayId",
                        "id",
                        "status",
                        "type"
                      ],
                      "type": "object",
                      "properties": {
                        "id": {
                          "type": "string",
                          "description": "Unique ID generated for the account entity."
                        },
                        "type": {
                          "type": "integer",
                          "description": "account type 0:api client 1:api client customer",
                          "format": "int32"
                        },
                        "status": {
                          "type": "string",
                          "description": "The status of the account object. Possible values:\nNA – Status not available or not yet assigned.\nACTIVE – Account is active and available for use.\nCONTROL – Account is under control or monitoring due to compliance/risk checks.\nPENDING – Account is in the process of activation or under review.\nFROZEN – Account is temporarily disabled and cannot be used.\nCLEARED – Account has been cleared, closed, or fully settled.\n"
                        },
                        "verifiedName": {
                          "type": "string",
                          "description": "account name"
                        },
                        "verifiedNameEn": {
                          "type": "string",
                          "description": "account name english"
                        },
                        "displayId": {
                          "type": "string",
                          "description": "The unique numeric ID assigned."
                        },
                        "createTime": {
                          "type": "string",
                          "description": "The create time of the account."
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "CommonAccountRegisterVO"
                    }
                  },
                  "x-readme-ref-name": "AccountRegisterDataVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "cae9efe2-b577-4632-8c57-8822ddb8542a",
                    "createTime": "1755498145103",
                    "type": 0,
                    "status": "ACTIVE",
                    "verifiedName": "wangwu0213",
                    "verifiedNameEn": "wangwu0213",
                    "displayId": "251759"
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