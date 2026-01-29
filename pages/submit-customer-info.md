# Submit customer information for Scan-to-Pay

Merchant use this API to submit customer identity
details (name, phone, ID type, ID number) for compliance validation
before initiating a Scan-to-Pay transaction.
Returns a unique customerId for subsequent payment association.


# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "SCAN TO PAY",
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
    "/open-api/v3/scan2pay/submit-customer-info": {
      "post": {
        "tags": [
          "Customer"
        ],
        "summary": "Submit customer information for Scan-to-Pay",
        "description": "Merchant use this API to submit customer identity\ndetails (name, phone, ID type, ID number) for compliance validation\nbefore initiating a Scan-to-Pay transaction.\nReturns a unique customerId for subsequent payment association.\n",
        "operationId": "submit-customer-info",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "customerEmail",
                  "dateOfBirth",
                  "expiryDate",
                  "firstName",
                  "gender",
                  "idBackBase64",
                  "idFrontBase64",
                  "idHoldBase64",
                  "idType",
                  "issueDate",
                  "lastName",
                  "nationalAddress",
                  "nationalId",
                  "nationality",
                  "phoneCountryCode",
                  "phoneNumber",
                  "transactionCountry"
                ],
                "type": "object",
                "properties": {
                  "customerEmail": {
                    "pattern": "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$",
                    "type": "string",
                    "description": "User's first name. Example: 123@qq.com",
                    "example": "123@qq.com"
                  },
                  "firstName": {
                    "pattern": "^[A-Za-z][A-Za-z\\s'-]{0,49}$",
                    "type": "string",
                    "description": "User's first name. Example: John",
                    "example": "John"
                  },
                  "lastName": {
                    "pattern": "^[A-Za-z][A-Za-z\\s'-]{0,49}$",
                    "type": "string",
                    "description": "User's last name. Example: Smith",
                    "example": "Smith"
                  },
                  "dateOfBirth": {
                    "pattern": "^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$",
                    "type": "string",
                    "description": "Date of birth in YYYY-MM-DD format. Example: 1990-01-01",
                    "example": "1990-01-01"
                  },
                  "gender": {
                    "type": "string",
                    "description": "User’s gender. Use \"M\" for male or \"F\" for female. Example: M",
                    "enum": [
                      "M",
                      "F"
                    ]
                  },
                  "nationality": {
                    "pattern": "^[A-Z]{2}$",
                    "type": "string",
                    "description": "Two-letter country code of nationality, as defined in ISO 3166-1 alpha-2. Example: US",
                    "example": "US"
                  },
                  "nationalId": {
                    "pattern": "^[A-Za-z0-9\\s'-]{1,50}$",
                    "type": "string",
                    "description": "ID number. Required for passport/driver’s license/national ID."
                  },
                  "idType": {
                    "type": "string",
                    "description": "Type of ID.",
                    "enum": [
                      "PASSPORT",
                      "ID_CARD"
                    ]
                  },
                  "issueDate": {
                    "pattern": "^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$",
                    "type": "string",
                    "description": "ID issue date in YYYY-MM-DD format. Example: 2018-05-10",
                    "example": "2018-05-10"
                  },
                  "expiryDate": {
                    "pattern": "^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$",
                    "type": "string",
                    "description": "ID expiry date in YYYY-MM-DD format. Example: 2028-05-10",
                    "example": "2028-05-10"
                  },
                  "transactionCountry": {
                    "type": "string",
                    "description": "Transaction's country",
                    "example": "US"
                  },
                  "nationalAddress": {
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
                    "description": "Billing Address",
                    "x-readme-ref-name": "Address"
                  },
                  "mailAddress": {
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
                    "description": "Billing Address",
                    "x-readme-ref-name": "Address"
                  },
                  "idFrontBase64": {
                    "type": "string",
                    "description": "Front facing documents of identification documents Base64"
                  },
                  "idBackBase64": {
                    "type": "string",
                    "description": "Document on the reverse side of the identification document Base64"
                  },
                  "idHoldBase64": {
                    "type": "string",
                    "description": "Handheld ID photo file Base64"
                  },
                  "phoneNumber": {
                    "pattern": "^[0-9]{4,15}$",
                    "type": "string",
                    "description": "User's phone number without the country code. Example: 13800138000",
                    "example": "1380013800"
                  },
                  "phoneCountryCode": {
                    "pattern": "^[0-9]{1,4}$",
                    "type": "string",
                    "description": "The international dialing code of the user's mobile number, numbers only, no \"+\". Example: 86",
                    "example": "86"
                  }
                },
                "x-readme-ref-name": "SubmitCustomerInfoReqDTO"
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
                        "merchantCustomerId": {
                          "type": "string",
                          "description": "Unique case identifier for KYC.",
                          "example": "194285785469288448"
                        },
                        "accountId": {
                          "type": "string",
                          "description": "Associated account identifier.",
                          "example": "4cf25b88-59c4-499e-8f8b-cc2d03285d35"
                        },
                        "createTime": {
                          "type": "string",
                          "description": "Creation timestamp in milliseconds.",
                          "example": "1694348805123"
                        },
                        "status": {
                          "type": "string",
                          "description": "status result.",
                          "example": "PROCESSING",
                          "enum": [
                            "PROCESSING",
                            "ACTIVATED",
                            "REJECTED"
                          ]
                        },
                        "reason": {
                          "type": "string",
                          "description": "Reason or message for the status.",
                          "example": "Insufficient documentation provided."
                        }
                      },
                      "description": "Response data, null if error",
                      "x-readme-ref-name": "SubmitCustomerInfoRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiResultSubmitCustomerInfoRespDTO"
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