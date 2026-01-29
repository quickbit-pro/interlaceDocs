# Submit account KYC

Submit KYC information for the specified account.


## Card Issuance Tutorials

| Mode                        | Documentation Link                                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MoR Mode - Business Use     | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/card-issuance-integration-for-mor-mode-business-use#/">View Docs</Anchor>                                      |
| MoR Mode - Consumer Use     | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-mor-mode-consumer-use#/">View Docs</Anchor>     |
| Gateway Mode - Business Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-business-use#/">View Docs</Anchor> |
| Gateway Mode - Consumer Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-consumer-use#/">View Docs</Anchor> |
| Distributor                 | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/distributor-api-integration#/">View Docs</Anchor>                             |
| Issuing Physical Cards      | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/issuing-physical-cards#/">View Docs</Anchor>                                                                   |

## Banking Integration Tutorial

A step-by-step <Anchor label="guide" target="_blank" href="https://developer.interlace.money/docs/getting-started-with-baas#/">guide</Anchor> for onboarding entities, creating virtual accounts, and initiating fund transfers.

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
    "/open-api/v3/accounts/{accountId}/kyc": {
      "post": {
        "tags": [
          "CDD"
        ],
        "summary": "Submit account KYC",
        "description": "Submit KYC information for the specified account.\n",
        "operationId": "submitAccountKyc",
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "description": "The UUID of the account.",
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
                "oneOf": [
                  {
                    "title": "Account Kyc",
                    "required": [
                      "address",
                      "dateOfBirth",
                      "expiryDate",
                      "firstName",
                      "gender",
                      "idFrontId",
                      "idType",
                      "issueDate",
                      "lastName",
                      "nationalId",
                      "nationality",
                      "phoneCountryCode",
                      "phoneNumber",
                      "selfie",
                      "sourceType"
                    ],
                    "type": "object",
                    "properties": {
                      "firstName": {
                        "type": "string",
                        "description": "User's first name. Example: John",
                        "example": "John"
                      },
                      "lastName": {
                        "type": "string",
                        "description": "User's last name. Example: Smith",
                        "example": "Smith"
                      },
                      "dateOfBirth": {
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
                        "description": "ID number. Required for passport/driver’s license/national ID."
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
                        "description": "9-digit SSN if the country is US. Example: 123456789",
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
                        "description": "Address",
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
                      "phoneNumber": {
                        "maxLength": 15,
                        "type": "string",
                        "description": "User's phone number without the country code, length ≤ 15. Example: 13800138000",
                        "example": "1380013800"
                      },
                      "phoneCountryCode": {
                        "maxLength": 3,
                        "type": "string",
                        "description": "The international dialing code of the user's mobile number, numbers only, no \"+\", length ≤ 3. Example: 86",
                        "example": "86"
                      },
                      "sourceType": {
                        "type": "string",
                        "description": "\"api\"",
                        "default": "api"
                      }
                    },
                    "description": "KYC completed via Interlace. Used when the KYC process is performed directly in our system.",
                    "x-readme-ref-name": "AccountKycReqDTO"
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
                        "caseId",
                        "createTime",
                        "status"
                      ],
                      "type": "object",
                      "properties": {
                        "caseId": {
                          "type": "string",
                          "description": "Unique case identifier for KYC."
                        },
                        "accountId": {
                          "type": "string",
                          "description": "Associated account identifier."
                        },
                        "createTime": {
                          "type": "string",
                          "description": "Creation timestamp in milliseconds."
                        },
                        "status": {
                          "type": "string",
                          "description": "status result.\nPASSED verification passed.\nBLACKLISTED blacklisted. Account cannot be submitted under any circumstances.\nCANCELED All information must be resubmitted.\nREQUEST Partial information must be resubmitted.\nAWAIT_ADDITIONAL pending additional information from user.\nCHECK_ADDITIONAL additional information submitted, waiting for review.\nPENDING\tcurrently under review.\n"
                        },
                        "reason": {
                          "type": "string",
                          "description": "Reason or message for the status."
                        }
                      },
                      "x-readme-ref-name": "AccountKyc"
                    }
                  },
                  "x-readme-ref-name": "SumsubAccountKycRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "caseId": "cae9efe2-b577-4632-8c57-8822ddb8542a",
                    "accountId": "053b4288-7f47-4dc5-bf59-402a5bebf44c",
                    "createTime": "1755498145103",
                    "status": "PASSED",
                    "reason": "ok"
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