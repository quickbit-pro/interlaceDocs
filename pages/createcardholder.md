# Create a cardholder

## Card Issuance Tutorials

| Mode                        | Documentation Link                                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MoR Mode - Business Use     | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/card-issuance-integration-for-mor-mode-business-use#/">View Docs</Anchor>                                      |
| MoR Mode - Consumer Use     | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-mor-mode-consumer-use#/">View Docs</Anchor>     |
| Gateway Mode - Business Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-business-use#/">View Docs</Anchor> |
| Gateway Mode - Consumer Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-consumer-use#/">View Docs</Anchor> |
| Distributor                 | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/distributor-api-integration#/">View Docs</Anchor>                             |
| Issuing Physical Cards      | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/issuing-physical-cards#/">View Docs</Anchor>                                                                   |

## Occupation Code

* Valid occupation codes for the occupation field.
* You can find the full list of valid codes [here](https://interlace-global-resources.s3.us-west-1.amazonaws.com/Occupation+Codes.pdf).

## Supported ID Types by Country/Region

* **Mainland China**
  * CN-RIC
  * PASSPORT
* **Hong Kong**
  * HK-HKID
  * PASSPORT
* **Other Countries/Regions**
  * DLN
  * PASSPORT
  * Government-Issued ID Card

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
            font-size: 20px;
            font-weight: 700;
            color: #e65100;
            margin: 0 0 10px 0;
        }
        .alert-content {
            font-size: 14px;
            color: #333;
            line-height: 1.6;
            margin: 0;
        }
        a {
            color: #0b57d0;
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <div class="card-limit-alert">
        <h3 class="alert-title">Important Notice</h3>

        <p class="alert-content">
To ensure data consistency and global compliance, all phone number fields in Cardholder and KYC-related APIs are validated and parsed using Google’s official <a href="https://github.com/google/libphonenumber" target="_blank">libphonenumber</a> library.<br/><br/>

The submitted phone number (countryCode + phoneNumber) will be validated according to the library’s rules, including but not limited to:<br/><br/>

• Validity of the country/region calling code<br/>
• Correctness of the phone number format<br/>
• Whether the number can be parsed as a valid international phone number<br/><br/>

All phone numbers are formatted and normalized through this library before entering the system, ensuring reliability for authentication, notifications, and risk-control processes.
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
    "/open-api/v3/cardholders": {
      "post": {
        "tags": [
          "Cardholder"
        ],
        "summary": "Create a cardholder",
        "operationId": "createCardholder",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "oneOf": [
                  {
                    "title": "BUSINESS USE - MOR (MERCHANT OF RECORD)",
                    "required": [
                      "accountId",
                      "address",
                      "binId",
                      "businessModel",
                      "email",
                      "firstName",
                      "lastName",
                      "phoneCountryCode",
                      "phoneNumber"
                    ],
                    "type": "object",
                    "properties": {
                      "binId": {
                        "type": "string",
                        "description": "The Id of the bin."
                      },
                      "accountId": {
                        "type": "string",
                        "description": "The UUID of the Account.",
                        "format": "uuid"
                      },
                      "businessModel": {
                        "type": "string",
                        "description": "\"B2B_MOR\"",
                        "default": "B2B_MOR"
                      },
                      "firstName": {
                        "type": "string",
                        "description": "User’s first name. Only English alphabet letters (A–Z, a–z) are allowed. Example: John",
                        "example": "John"
                      },
                      "lastName": {
                        "type": "string",
                        "description": "User’s last name. Only English alphabet letters (A–Z, a–z) are allowed. Example: Smith\n\n> **Note:** The combined length of `firstName` and `lastName` (with space) must be ≤ 23 characters.",
                        "example": "Smith"
                      },
                      "nameAbbreviation": {
                        "type": "string",
                        "description": "NameAbbreviation is used as an alternative display name when the full name exceeds length constraints or when a shorter format is needed for presentation."
                      },
                      "referenceId": {
                        "type": "string",
                        "description": "Unique identifier for referencing the associated request or resource."
                      },
                      "email": {
                        "type": "string",
                        "description": "User’s email address. Example: user@gmail.com",
                        "example": "user@gmail.com"
                      },
                      "dob": {
                        "type": "string",
                        "description": "Date of birth in YYYY-MM-DD format. Example: 1990-01-01",
                        "example": "1990-01-01"
                      },
                      "nationality": {
                        "type": "string",
                        "description": "Two-letter country code of nationality, as defined in ISO 3166-1 alpha-2. Example: US",
                        "example": "US"
                      },
                      "phoneNumber": {
                        "maxLength": 15,
                        "type": "string",
                        "description": "Phone number without the country code, length ≤ 15. Example: 13800138000",
                        "example": "1380013800"
                      },
                      "phoneCountryCode": {
                        "maxLength": 3,
                        "type": "string",
                        "description": "The international dialing code of the cardholder's mobile phone, numbers only, no \"+\", length ≤ 3. Example: 86",
                        "example": "86"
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
                      }
                    },
                    "description": "Cardholder creation for Business Use cards.",
                    "x-readme-ref-name": "CreateCardholderB2bMorV2DTO"
                  },
                  {
                    "title": "BUSINESS USE - GATEWAY",
                    "required": [
                      "accountId",
                      "address",
                      "binId",
                      "businessModel",
                      "email",
                      "firstName",
                      "lastName",
                      "phoneCountryCode",
                      "phoneNumber"
                    ],
                    "type": "object",
                    "properties": {
                      "binId": {
                        "type": "string",
                        "description": "The Id of the bin."
                      },
                      "accountId": {
                        "type": "string",
                        "description": "The UUID of the Account.",
                        "format": "uuid"
                      },
                      "businessModel": {
                        "type": "string",
                        "description": "\"B2B_GATEWAY\"",
                        "default": "B2B_GATEWAY"
                      },
                      "firstName": {
                        "type": "string",
                        "description": "User’s first name. Only English alphabet letters (A–Z, a–z) are allowed. Example: John",
                        "example": "John"
                      },
                      "lastName": {
                        "type": "string",
                        "description": "User’s last name. Only English alphabet letters (A–Z, a–z) are allowed. Example: Smith\n\n> **Note:** The combined length of `firstName` and `lastName` (with space) must be ≤ 23 characters.",
                        "example": "Smith"
                      },
                      "nameAbbreviation": {
                        "type": "string",
                        "description": "NameAbbreviation is used as an alternative display name when the full name exceeds length constraints or when a shorter format is needed for presentation."
                      },
                      "referenceId": {
                        "type": "string",
                        "description": "Unique identifier for referencing the associated request or resource."
                      },
                      "email": {
                        "type": "string",
                        "description": "User’s email address. Example: user@gmail.com",
                        "example": "user@gmail.com"
                      },
                      "nationality": {
                        "type": "string",
                        "description": "Two-letter country code of nationality, as defined in ISO 3166-1 alpha-2. Example: US",
                        "example": "US"
                      },
                      "dob": {
                        "type": "string",
                        "description": "Date of birth in YYYY-MM-DD format. Example: 1990-01-01",
                        "example": "1990-01-01"
                      },
                      "phoneNumber": {
                        "maxLength": 15,
                        "type": "string",
                        "description": "Phone number without the country code, length ≤ 15. Example: 13800138000",
                        "example": "1380013800"
                      },
                      "phoneCountryCode": {
                        "maxLength": 3,
                        "type": "string",
                        "description": "The international dialing code of the cardholder's mobile phone, numbers only, no \"+\", length ≤ 3. Example: 86",
                        "example": "86"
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
                      }
                    },
                    "x-readme-ref-name": "CreateCardholderB2BGatewayV2DTO"
                  },
                  {
                    "title": "CONSUMER USE  - GATEWAY",
                    "required": [
                      "accountId",
                      "binId",
                      "businessModel"
                    ],
                    "type": "object",
                    "properties": {
                      "binId": {
                        "type": "string",
                        "description": "The Id of the bin."
                      },
                      "nameAbbreviation": {
                        "type": "string",
                        "description": "NameAbbreviation is used as an alternative display name when the full name exceeds length constraints or when a shorter format is needed for presentation."
                      },
                      "referenceId": {
                        "type": "string",
                        "description": "Unique identifier for referencing the associated request or resource."
                      },
                      "accountId": {
                        "type": "string",
                        "description": "The UUID of the Account.",
                        "format": "uuid"
                      },
                      "businessModel": {
                        "type": "string",
                        "description": "\"B2C_GATEWAY\"",
                        "default": "B2C_GATEWAY"
                      }
                    },
                    "description": "Gateway integrations for Consumer Use cards with sub-merchants management enabled.",
                    "x-readme-ref-name": "CreateCardholderGatewayV2DTO"
                  },
                  {
                    "title": "CONSUMER USE - MOR (MERCHANT OF RECORD)",
                    "required": [
                      "accountId",
                      "address",
                      "binId",
                      "businessModel",
                      "dob",
                      "email",
                      "firstName",
                      "gender",
                      "idFrontId",
                      "idType",
                      "lastName",
                      "nationalId",
                      "nationality",
                      "phoneCountryCode",
                      "phoneNumber",
                      "selfie"
                    ],
                    "type": "object",
                    "properties": {
                      "binId": {
                        "type": "string",
                        "description": "The Id of the bin."
                      },
                      "accountId": {
                        "type": "string",
                        "description": "The UUID of the Account.",
                        "format": "uuid"
                      },
                      "businessModel": {
                        "type": "string",
                        "description": "\"B2C_MOR\"",
                        "default": "B2C_MOR"
                      },
                      "email": {
                        "type": "string",
                        "description": "User’s email address. Example: user@gmail.com",
                        "example": "user@gmail.com"
                      },
                      "firstName": {
                        "type": "string",
                        "description": "User’s first name. Only English alphabet letters (A–Z, a–z) are allowed. Example: John",
                        "example": "John"
                      },
                      "lastName": {
                        "type": "string",
                        "description": "User’s last name. Only English alphabet letters (A–Z, a–z) are allowed. Example: Smith\n\n> **Note:** The combined length of `firstName` and `lastName` (with space) must be ≤ 23 characters.",
                        "example": "Smith"
                      },
                      "nameAbbreviation": {
                        "type": "string",
                        "description": "NameAbbreviation is used as an alternative display name when the full name exceeds length constraints or when a shorter format is needed for presentation."
                      },
                      "referenceId": {
                        "type": "string",
                        "description": "Unique identifier for referencing the associated request or resource."
                      },
                      "dob": {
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
                      "occupation": {
                        "type": "string",
                        "description": "User's occupation code. Refer to the \"Occupation Code\" section on the top of the page for valid codes. Example: 11-1011",
                        "example": "11-1011"
                      },
                      "annualSalary": {
                        "type": "string",
                        "description": "User’s annual salary. Example: 10000 USD",
                        "example": "10000 USD"
                      },
                      "accountPurpose": {
                        "type": "string",
                        "description": "Purpose of the user's account. Example: Living Expense",
                        "example": "Living Expense"
                      },
                      "expectedMonthlyVolume": {
                        "type": "string",
                        "description": "Expected monthly spending. Example: 1000 USD",
                        "example": "1000 USD"
                      },
                      "nationality": {
                        "type": "string",
                        "description": "Two-letter country code of nationality, as defined in ISO 3166-1 alpha-2. Example: US",
                        "example": "US"
                      },
                      "nationalId": {
                        "type": "string",
                        "description": "ID number. Required for passport/driver’s license/national ID. Example: G12345678",
                        "example": "G12345678"
                      },
                      "idType": {
                        "type": "string",
                        "description": "Type of ID.",
                        "enum": [
                          "CN-RIC",
                          "PASSPORT",
                          "HK-HKID",
                          "DLN",
                          "Government-Issued ID Card"
                        ]
                      },
                      "ssn": {
                        "type": "string",
                        "description": "9-digit SSN if country is US. Example: 123456789",
                        "example": "123456789"
                      },
                      "issueDate": {
                        "type": "string",
                        "description": "ID issue date in YYYY-MM-DD format. Example: 2018-05-10",
                        "example": "2018-05-10"
                      },
                      "expiryDate": {
                        "type": "string",
                        "description": "ID expiry date in YYYY-MM-DD format. Example: 2028-05-10",
                        "example": "2028-05-10"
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
                      "idFrontId": {
                        "type": "string",
                        "description": "File ID of the front side of the ID document (from Upload files API). "
                      },
                      "idBackId": {
                        "type": "string",
                        "description": "File ID of the back side of the ID document (returned by the Upload files API). This field is not required for passports. For driver's licenses and non-mainland China ID cards, provide the back-side file ID if available; otherwise, reuse the front-side file ID."
                      },
                      "selfie": {
                        "type": "string",
                        "description": "File ID of the applicant selfie (from Upload files API)."
                      },
                      "ipAddress": {
                        "type": "string",
                        "description": "User's real IP address. Example: 127.0.0.1",
                        "example": "127.0.0.1"
                      },
                      "phoneNumber": {
                        "maxLength": 15,
                        "type": "string",
                        "description": "Phone number without the country code, length ≤ 15. Example: 13800138000",
                        "example": "1380013800"
                      },
                      "phoneCountryCode": {
                        "maxLength": 3,
                        "type": "string",
                        "description": "The international dialing code of the cardholder's mobile phone, numbers only, no \"+\", length ≤ 3. Example: 86",
                        "example": "86"
                      }
                    },
                    "description": "Use integration_mode: B2C_MOR for direct integration in the MOR model.",
                    "x-readme-ref-name": "CreateCardholderB2cMorV2DTO"
                  }
                ]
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
                  "code": "40399",
                  "message": "permission denied"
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