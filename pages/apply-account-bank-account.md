# Create Virtual Account

Creates and links a new Virtual Account (VA) to the business account.

<br />

## Tutorial

Before using this API, please refer to the <Anchor label="Integration Guide" target="_blank" href="https://developer.interlace.money/docs/getting-started-with-baas#/">Integration Guide</Anchor> for sample workflows.

<br />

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
    "/open-api/v3/business/account/{accountId}/bank-account": {
      "post": {
        "tags": [
          "Account Onboarding"
        ],
        "summary": "Create Virtual Account",
        "description": "Creates and links a new Virtual Account (VA) to the business account.",
        "operationId": "apply-account-bank-account",
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "nickname"
                ],
                "type": "object",
                "properties": {
                  "nickname": {
                    "type": "string",
                    "description": "nickname",
                    "example": "My Savings Account"
                  },
                  "purpose": {
                    "type": "string",
                    "description": "Purpose of Application"
                  }
                },
                "x-readme-ref-name": "ApplyAccountBankAccountReqDTO"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "success",
            "content": {
              "application/json": {
                "schema": {
                  "required": [
                    "accountId",
                    "balanceId",
                    "createTime",
                    "currency",
                    "id",
                    "nickname",
                    "purpose"
                  ],
                  "type": "object",
                  "properties": {
                    "id": {
                      "type": "string",
                      "description": "Unique ID generated for the business account entity.",
                      "example": "cae9efe2-b577-4632-8c57-8822ddb8542a"
                    },
                    "accountId": {
                      "type": "string",
                      "description": "The UUID of the Account.",
                      "example": "cae9efe2-b577-4632-8c57-8822ddb8542a"
                    },
                    "createTime": {
                      "type": "string",
                      "description": "The timestamp.",
                      "example": "1755498145103"
                    },
                    "nickname": {
                      "type": "string",
                      "description": "The nickname of the Business Account.",
                      "example": "My Business Account"
                    },
                    "purpose": {
                      "type": "string",
                      "description": "The purpose of the Business Account.",
                      "example": "General Business Operations"
                    },
                    "currency": {
                      "type": "string",
                      "description": "Currency code.",
                      "example": "USD"
                    },
                    "balanceId": {
                      "type": "string",
                      "description": "The UUID of the Balance id.",
                      "example": "b1a2c3d4-e5f6-7890-abcd-ef1234567890"
                    },
                    "bankAccounts": {
                      "type": "array",
                      "description": "The bank accounts.",
                      "items": {
                        "required": [
                          "accountId",
                          "accountName",
                          "bankAddress",
                          "bankName",
                          "branchName",
                          "createTime",
                          "currency",
                          "routingType",
                          "status"
                        ],
                        "type": "object",
                        "properties": {
                          "accountId": {
                            "type": "string",
                            "description": "The UUID of the Account.",
                            "example": "cae9efe2-b577-4632-8c57-8822ddb8542a"
                          },
                          "createTime": {
                            "type": "string",
                            "description": "The timestamp.",
                            "example": "1755498145103"
                          },
                          "accountName": {
                            "type": "string",
                            "description": "The account holder's name.",
                            "example": "John Doe"
                          },
                          "accountNo": {
                            "type": "string",
                            "description": "The account number.",
                            "example": "123456789"
                          },
                          "currency": {
                            "type": "string",
                            "description": "The currency.",
                            "example": "USD"
                          },
                          "bankName": {
                            "type": "string",
                            "description": "The bank Name.",
                            "example": "Bank of Examples"
                          },
                          "bankAddress": {
                            "required": [
                              "addressLine1",
                              "city",
                              "country",
                              "postalCode",
                              "state"
                            ],
                            "type": "object",
                            "properties": {
                              "addressLine1": {
                                "type": "string",
                                "description": "Primary address line (Street address / PO Box / Company name). English letters only, numbers and common symbols allowed.",
                                "example": "123 Main St"
                              },
                              "addressLine2": {
                                "type": "string",
                                "description": "Secondary address line (Apartment / Suite / Unit / Building). English letters only, numbers and common symbols allowed.",
                                "example": "Apt 4B"
                              },
                              "city": {
                                "type": "string",
                                "description": "City. English letters only.",
                                "example": "New York"
                              },
                              "state": {
                                "type": "string",
                                "description": "**State / County / Province / Region**: Required for all countries.  \n  - For the US and Canada: must provide the subdivision using the two-letter code (e.g., WA for Washington State).  \n  - For other countries without a state/province, repeat the country name.  \n  - Allowed characters: English letters, numbers, and common symbols."
                              },
                              "country": {
                                "type": "string",
                                "description": "Two-letter country code, as defined in ISO 3166-1 alpha-2. Example: US",
                                "example": "US"
                              },
                              "postalCode": {
                                "type": "string",
                                "description": "Postal / ZIP code of the address.",
                                "example": "10001"
                              }
                            },
                            "description": "The bank address.",
                            "x-readme-ref-name": "Address"
                          },
                          "swift": {
                            "type": "string",
                            "description": "The SWIFT/BIC",
                            "example": "BOFAUS3N"
                          },
                          "routingNumber": {
                            "type": "string",
                            "description": "The Routing number",
                            "example": "026009593"
                          },
                          "routingType": {
                            "type": "string",
                            "description": "The Routing type",
                            "example": "ABA"
                          },
                          "branchName": {
                            "type": "string",
                            "description": "The bank branch",
                            "example": "Downtown Branch"
                          },
                          "branchCode": {
                            "type": "string",
                            "description": "The branch code",
                            "example": "123456"
                          },
                          "status": {
                            "type": "string",
                            "description": "Account status, possible values: ACTIVE (enabled), FROZEN (temporarily disabled), INACTIVE (permanently disabled)",
                            "example": "ACTIVE"
                          }
                        },
                        "description": "The bank accounts.",
                        "x-readme-ref-name": "BankAccountDTO"
                      }
                    }
                  },
                  "x-readme-ref-name": "ApiResultApplyAccountBankAccountRespDTO"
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