# Update a cardholder

This endpoint supports updating cardholder information only for US BIN cards. Cardholder updates for Interlace Own HK Visa BIN cards are currently unavailable.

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
    "/open-api/v3/cardholders/{id}": {
      "patch": {
        "tags": [
          "Cardholder"
        ],
        "summary": "Update a cardholder",
        "operationId": "updateCardholder",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The ID of the cardholder.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The ID of the cardholder."
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "phoneCountryCode",
                  "phoneNumber"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the account.",
                    "format": "uuid"
                  },
                  "email": {
                    "type": "string",
                    "description": "User’s email address. Example: user@example.com"
                  },
                  "phoneCountryCode": {
                    "maxLength": 3,
                    "type": "string",
                    "description": "Country code of the cardholder’s mobile number, numbers only, no \"+\", length ≤ 3. Example: 86. Required for 493193 BIN cards."
                  },
                  "phoneNumber": {
                    "maxLength": 15,
                    "type": "string",
                    "description": "Mobile phone number of the cardholder without the country code, length ≤ 15. Example: 13800138000. Required for 493193 BIN cards."
                  }
                },
                "x-readme-ref-name": "UpdateCardholderReqDTO"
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
                        "accountId",
                        "cardBinList",
                        "email",
                        "firstName",
                        "id",
                        "lastName",
                        "status",
                        "userName"
                      ],
                      "type": "object",
                      "properties": {
                        "id": {
                          "type": "string",
                          "description": "cardholderId"
                        },
                        "accountId": {
                          "type": "string",
                          "description": "accountId"
                        },
                        "status": {
                          "type": "string",
                          "description": "status"
                        },
                        "firstName": {
                          "type": "string",
                          "description": "first name"
                        },
                        "lastName": {
                          "type": "string",
                          "description": "last name"
                        },
                        "userName": {
                          "type": "string",
                          "description": "user name"
                        },
                        "email": {
                          "type": "string",
                          "description": "email"
                        },
                        "phoneNumber": {
                          "type": "string",
                          "description": "Phone number without the country code, length ≤ 15. Example: 13800138000"
                        },
                        "phoneCountryCode": {
                          "type": "string",
                          "description": "The international dialing code of the cardholder's mobile phone, numbers only, no \"+\", length ≤ 3. Example: 86"
                        },
                        "dob": {
                          "type": "string",
                          "description": "Date of birth in YYYY-MM-DD format. Example: 1990-01-01"
                        },
                        "nationality": {
                          "type": "string",
                          "description": "Two-letter country code of nationality, as defined in ISO 3166-1 alpha-2. Example: US"
                        },
                        "rejectReason": {
                          "type": "string",
                          "description": "Reject reason"
                        },
                        "address": {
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
                          "description": "User’s address.",
                          "x-readme-ref-name": "Address"
                        },
                        "referenceId": {
                          "type": "string",
                          "description": "Unique identifier for referencing the associated request or resource."
                        },
                        "cardBinList": {
                          "type": "array",
                          "description": "bin List",
                          "items": {
                            "type": "string",
                            "description": "bin List"
                          }
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "Cardholder"
                    }
                  },
                  "x-readme-ref-name": "CardholderRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "1976487535366500354",
                    "status": "PENDING",
                    "accountId": "ab892db2-cb95-4794-a481-013585e15ed2",
                    "firstName": "xu",
                    "lastName": "ming",
                    "userName": "xu ming",
                    "email": "21166115000015@163.com",
                    "phoneCountryCode": "86",
                    "phoneNumber": "18112345678",
                    "address": {
                      "addressLine1": "addressLine1",
                      "addressLine2": "addressLine2",
                      "postalCode": "111222",
                      "country": "CN",
                      "state": "zhengjiang",
                      "city": "hangzhou"
                    },
                    "cardBinList": [
                      "455",
                      "456",
                      "1871360596906217473",
                      "1871360496083530000",
                      "1871360464026470000",
                      "1871360899013545985"
                    ]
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