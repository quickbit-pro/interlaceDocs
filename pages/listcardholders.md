# List all cardholders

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
    "/open-api/v3/cardholders": {
      "get": {
        "tags": [
          "Cardholder"
        ],
        "summary": "List all cardholders",
        "operationId": "listCardholders",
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
            "name": "id",
            "in": "query",
            "description": "The Id of the Cardholder.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The Id of the Cardholder."
            }
          },
          {
            "name": "status",
            "in": "query",
            "description": "The status of the Cardholder.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The status of the Cardholder.",
              "enum": [
                "ACTIVE",
                "PENDING",
                "INACTIVE"
              ]
            }
          },
          {
            "name": "email",
            "in": "query",
            "description": "User’s email address. Example: user@example.com",
            "required": false,
            "schema": {
              "type": "string",
              "description": "User’s email address. Example: user@example.com"
            }
          },
          {
            "name": "referenceId",
            "in": "query",
            "description": "Unique identifier for referencing the associated request or resource.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Unique identifier for referencing the associated request or resource."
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
              "default": "10"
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
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "CardholderPageResponse"
                    }
                  },
                  "x-readme-ref-name": "CardholderPageRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "total": "2",
                    "list": [
                      {
                        "id": "1966028113548103682",
                        "status": "ACTIVE",
                        "accountId": "c2ee9894-4226-46b5-8432-6019ecae4b9b",
                        "firstName": "mmo",
                        "lastName": "mo",
                        "userName": "mmo mo",
                        "email": "643gfsrgls@gmail.com",
                        "address": {
                          "addressLine1": "addressLine1",
                          "addressLine2": "addressLine2",
                          "postalCode": "111222",
                          "country": "CN",
                          "state": "zhengjiang",
                          "city": "hangzhou"
                        },
                        "cardBinList": [
                          "1871360464026470000",
                          "1871360496083530000",
                          "1871360899013545985",
                          "1871360596906217473"
                        ]
                      },
                      {
                        "id": "1968662430434652161",
                        "status": "ACTIVE",
                        "accountId": "c2ee9894-4226-46b5-8432-6019ecae4b9b",
                        "firstName": "mmo",
                        "lastName": "mo",
                        "userName": "mmo mo",
                        "email": "12334srgls@gmail.com",
                        "address": {
                          "addressLine1": "addressLine1",
                          "addressLine2": "addressLine2",
                          "postalCode": "111222",
                          "country": "CN",
                          "state": "zhengjiang",
                          "city": "hangzhou"
                        },
                        "cardBinList": [
                          "1871360464026470000",
                          "1871360496083530000",
                          "1871360899013545985",
                          "1871360596906217473"
                        ]
                      }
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
                  "code": 40000,
                  "message": "Invalid id"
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