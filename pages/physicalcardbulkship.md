# Bulk ship physical cards

Use this endpoint to ship physical cards in bulk

<br />

<div
  dangerouslySetInnerHTML={{
    __html: `
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Important Notice</title>
    <style>
        .card-limit-alert {
            width: 100%;
            max-width: 600px;
            padding: 16px 20px;
            margin: 20px 0;
            border-radius: 8px;
            background-color: #fff8e6;
            border-left: 4px solid #ffc107;
            box-sizing: border-box;
        }
        .alert-title {
            font-size: 20px; /* 放大两个字号 */
            font-weight: 700;
            color: #e65100;
            margin: 0 0 10px 0;
        }
        .alert-content {
            font-size: 14px;
            color: #333;
            line-height: 1.5;
            margin: 0;
        }
        .alert-emphasis-red {
            color: red;
            font-weight: 600;
        }
    </style>
</head>
<body>
    <div class="card-limit-alert">
        <h3 class="alert-title">Important Notice</h3>

        <p class="alert-content">
            The postalCode field must be accurate and consistent with addressLine1, addressLine2, and city. Any incorrect or mismatched postal code will result in 
            <span class="alert-emphasis-red">the entire batch of cards being rejected and destroyed at your cost</span>.
        </p>
    </div>
</body>
</html>
    `,
  }}
/>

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
    "/open-api/v3/physical-cards/bulk-ship": {
      "post": {
        "tags": [
          "Physical Card"
        ],
        "summary": "Bulk ship physical cards",
        "description": "Use this endpoint to ship physical cards in bulk",
        "operationId": "physicalCardBulkShip",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "cardIds",
                  "email",
                  "firstName",
                  "lastName",
                  "phoneCountryCode",
                  "phoneNumber",
                  "shippingAddress"
                ],
                "type": "object",
                "properties": {
                  "cardIds": {
                    "type": "array",
                    "description": "Infinity Card id collection.(All card IDs provided in this field must belong to the same card BIN.)",
                    "format": "uuid",
                    "items": {
                      "type": "string",
                      "description": "Infinity Card id collection.(All card IDs provided in this field must belong to the same card BIN.)",
                      "format": "uuid"
                    }
                  },
                  "email": {
                    "type": "string",
                    "description": "Recipient's Email."
                  },
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account.",
                    "format": "uuid"
                  },
                  "phoneNumber": {
                    "type": "string",
                    "description": "Recipient's Phone Number."
                  },
                  "phoneCountryCode": {
                    "type": "string",
                    "description": "Recipient's Phone Code."
                  },
                  "firstName": {
                    "type": "string",
                    "description": "Recipient's FirstName."
                  },
                  "lastName": {
                    "type": "string",
                    "description": "Recipient's LastName."
                  },
                  "shippingAddress": {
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
                  }
                },
                "x-readme-ref-name": "BulkShipReqDTO"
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
                      "required": [
                        "status",
                        "taskId"
                      ],
                      "type": "object",
                      "properties": {
                        "status": {
                          "type": "string",
                          "example": "SUCCESS",
                          "enum": [
                            "SUCCESS",
                            "FAILED",
                            "PENDING"
                          ]
                        },
                        "taskId": {
                          "type": "string"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "BulkshipResource"
                    }
                  },
                  "description": "bulk ship physical cards resource",
                  "x-readme-ref-name": "BulkshipResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "status": "SUCCESS",
                    "taskId": "1922843616390578177"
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