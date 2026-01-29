# Activate a physical card

### KYC Completed

* The card must be linked to a KYC-verified cardholder. Include the cardholderId in the request to ensure KYC information is correctly associated.

### No Prior KYC

* If no KYC information exists, complete KYC using the following APIs before activation:
  * Mainland China users: [Cardholder Identity API](https://developer.interlace.money/v3.0/reference/confirm-cardholder-identity)
  * Non-Mainland China users: [Generate cardholder identity URL](/v3.0/reference/cardholder-identity)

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
    "/open-api/v3/physical-cards/{id}/activate": {
      "post": {
        "tags": [
          "Physical Card"
        ],
        "summary": "Activate a physical card",
        "operationId": "physicalCardActivate",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The UUID of the Card.",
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
                  "accountId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account.",
                    "format": "uuid"
                  },
                  "cardholderId": {
                    "type": "string",
                    "description": "cardholder id (Only for B2C mode)"
                  }
                },
                "x-readme-ref-name": "ActivatePhysicalCardReqDTO"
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
                      "description": "Return code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "id": {
                          "type": "string",
                          "description": "Physical Card ID"
                        },
                        "accountId": {
                          "type": "string",
                          "description": "Account ID"
                        },
                        "cardId": {
                          "type": "string",
                          "description": "Virtual Card ID"
                        },
                        "shippingAddress": {
                          "type": "object",
                          "properties": {
                            "addressLine1": {
                              "type": "string",
                              "description": "First line of the address"
                            },
                            "addressLine2": {
                              "type": "string",
                              "description": "Second line of the address"
                            },
                            "city": {
                              "type": "string",
                              "description": "City"
                            },
                            "country": {
                              "type": "string",
                              "description": "Country"
                            },
                            "postalCode": {
                              "type": "string",
                              "description": "Postal code"
                            },
                            "state": {
                              "type": "string",
                              "description": "State"
                            }
                          },
                          "description": "Card address",
                          "x-readme-ref-name": "AddressResource"
                        },
                        "phoneNumber": {
                          "type": "string",
                          "description": "Phone Number"
                        },
                        "email": {
                          "type": "string",
                          "description": "Email Address"
                        },
                        "phoneCountryCode": {
                          "type": "string",
                          "description": "Phone Number Prefix"
                        },
                        "firstName": {
                          "type": "string",
                          "description": "First Name"
                        },
                        "lastName": {
                          "type": "string",
                          "description": "Last Name"
                        },
                        "batchNumber": {
                          "type": "string",
                          "description": "Batch Number"
                        },
                        "cardStyle": {
                          "type": "string",
                          "description": "Card Style"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "PhysicalCardResource"
                    }
                  },
                  "description": "physical card resources",
                  "x-readme-ref-name": "PhysicalCardResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e",
                    "accountId": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e",
                    "cardId": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e",
                    "shippingAddress": {
                      "addressLine1": "123 Main Street",
                      "addressLine2": "Apt 4B",
                      "city": "New York",
                      "state": "NY",
                      "country": "US",
                      "postalCode": "10001"
                    },
                    "phoneNumber": "13765987596",
                    "email": "user1234@gmail.com",
                    "phoneCountryCode": "86",
                    "firstName": "John",
                    "lastName": "Smith",
                    "batchNumber": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e",
                    "cardStyle": "Plastic"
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