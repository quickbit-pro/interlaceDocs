# Get Business Accounts

Returns a list of business accounts under the current user, including their linked bank accounts.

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
    "/open-api/v3/business/accounts": {
      "get": {
        "tags": [
          "Business Account"
        ],
        "summary": "Get Business Accounts",
        "description": "Returns a list of business accounts under the current user, including their linked bank accounts.",
        "operationId": "business-account",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "description": "The UUID of the Business Account entity.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the Business Account entity.",
              "format": "uuid"
            }
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account. ",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account. ",
              "format": "uuid"
            }
          },
          {
            "name": "currency",
            "in": "query",
            "description": "Currency code.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Currency code.",
              "enum": [
                "CNH",
                "USD",
                "HKD",
                "GBP",
                "EUR",
                "AUD",
                "AED",
                "ILS",
                "CAD",
                "SGD",
                "MYR",
                "JPY",
                "IDR"
              ]
            }
          },
          {
            "name": "limit",
            "in": "query",
            "description": "Limits the number of items to be returned.",
            "required": false,
            "schema": {
              "maximum": 10,
              "minimum": 1,
              "type": "string",
              "description": "Limits the number of items to be returned.",
              "format": "number",
              "example": 10,
              "default": "10"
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
                        "list",
                        "total"
                      ],
                      "type": "object",
                      "properties": {
                        "total": {
                          "type": "integer",
                          "description": "total number",
                          "format": "int64"
                        },
                        "list": {
                          "type": "array",
                          "description": "data list",
                          "items": {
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
                            "description": "data list",
                            "x-readme-ref-name": "GlobalSubAccountDTO"
                          }
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "GlobalSubAccountV3PageResponse"
                    }
                  },
                  "x-readme-ref-name": "GlobalSubAccountPageV3RespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": "5d29cf91-e945-44e9-a8d4-be8791651be4",
                        "accountId": "d37deed7-f0e7-4635-a43a-781af0cb59f0",
                        "createTime": "1754879348311",
                        "nickname": "USD Account1",
                        "purpose": "Open a new business account",
                        "currency": "USD",
                        "balanceId": "2f69c1a1-22ca-456e-872d-d92e5dc138b9",
                        "bankAccounts": [
                          {
                            "accountId": "acc_1234567890",
                            "createTime": "1754976000000",
                            "accountName": "John Doe",
                            "accountNo": "1234567890123456",
                            "currency": "USD",
                            "bankName": "Bank of Example",
                            "bankAddress": {
                              "addressLine1": "123 Main St",
                              "addressLine2": "Apt 4B",
                              "city": "New York",
                              "state": "NY",
                              "postalCode": "10001",
                              "country": "US"
                            },
                            "swift": "BOEXUS33",
                            "routingNumber": "021000021",
                            "routingType": "ABA",
                            "branchName": "Example Branch",
                            "branchCode": "EX123",
                            "status": "FROZEN"
                          },
                          {
                            "accountId": "acc_0987654321",
                            "createTime": "1752604800000",
                            "accountName": "Jane Smith",
                            "accountNo": null,
                            "currency": "EUR",
                            "bankName": "Example Bank Europe",
                            "bankAddress": {
                              "addressLine1": "123 Main St",
                              "addressLine2": "Apt 4B",
                              "city": "New York",
                              "state": "NY",
                              "postalCode": "10001",
                              "country": "US"
                            },
                            "swift": "EXBUS33",
                            "routingNumber": null,
                            "routingType": "IBAN",
                            "branchName": "Sample Branch",
                            "branchCode": null,
                            "status": "FROZEN"
                          }
                        ]
                      }
                    ],
                    "total": 1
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