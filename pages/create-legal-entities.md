# Create Legal Entity

Creates a new legal entity for business onboarding. The request should include company information, legal representative details, and supporting KYC documents. A unique entity ID will be returned upon successful submission.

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
    "/open-api/v3/business/account/{accountId}/legal-entity": {
      "post": {
        "tags": [
          "Account Onboarding"
        ],
        "summary": "Create Legal Entity",
        "description": "Creates a new legal entity for business onboarding. The request should include company information, legal representative details, and supporting KYC documents. A unique entity ID will be returned upon successful submission.",
        "operationId": "create-legal-entities",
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
                "oneOf": [
                  {
                    "required": [
                      "businessInfo",
                      "personInfo",
                      "personType",
                      "shareholders"
                    ],
                    "type": "object",
                    "properties": {
                      "personType": {
                        "type": "string",
                        "description": "Person Type",
                        "example": "COMPANY",
                        "default": "COMPANY",
                        "enum": [
                          "COMPANY"
                        ]
                      },
                      "businessInfo": {
                        "required": [
                          "attachmentAddress",
                          "attachmentCorporateRecords",
                          "attachmentCorporateResolution",
                          "attachmentFatca",
                          "attachmentFinancialStatements",
                          "attachmentFiscalCertificate",
                          "attachmentLicense",
                          "attachmentRegistrationNumber",
                          "attachmentSourceOfFunds",
                          "attachmentTaxIdNumber",
                          "businessNameEn",
                          "businessNumber",
                          "email",
                          "industry",
                          "phone",
                          "phonePrefix",
                          "registrationAddress",
                          "registrationDate",
                          "taxNumber"
                        ],
                        "type": "object",
                        "properties": {
                          "phonePrefix": {
                            "type": "string",
                            "description": "Mobile Number Prefix",
                            "example": "+1"
                          },
                          "website": {
                            "type": "string",
                            "description": "Website"
                          },
                          "phone": {
                            "type": "string",
                            "description": "Mobile Number",
                            "example": "1234567890"
                          },
                          "registrationDate": {
                            "type": "string",
                            "description": "Registration Date",
                            "example": "2020-01-01"
                          },
                          "taxNumber": {
                            "type": "string",
                            "description": "Tax Number",
                            "example": "123-45-6789"
                          },
                          "industry": {
                            "type": "string",
                            "description": "6-digit NAICS code ([**NAICS_code**](https://qbit-develop.oss-accelerate.aliyuncs.com/global-account/b8c8ea84-92c6-4dd5-9db1-9f121f527e37/1760523281354/NAICS.xlsx))",
                            "example": "Technology"
                          },
                          "businessNumber": {
                            "type": "string",
                            "description": "Business Number",
                            "example": "Tech Solutions Inc."
                          },
                          "attachmentLicense": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Certificate of Company License(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentLicense"
                          },
                          "attachmentAddress": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Proof of Address",
                            "x-readme-ref-name": "AttachmentPoa"
                          },
                          "registrationAddress": {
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
                          "businessNameEn": {
                            "type": "string",
                            "description": "Business Name in English",
                            "example": "Tech Solutions Inc."
                          },
                          "email": {
                            "type": "string",
                            "description": "email",
                            "example": "xxx@.com"
                          },
                          "attachmentCorporateRecords": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Articles of Association or Memorandum of Association(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentCorporateRecord"
                          },
                          "attachmentCorporateResolution": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Company/Corporate Resolution(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentCorporateResolution"
                          },
                          "attachmentFiscalCertificate": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Company Fiscal Registration Certificate(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentFiscalCertificate"
                          },
                          "attachmentFatca": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "FATCA – W8Ben or W9 Filing(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentFatca"
                          },
                          "attachmentFinancialStatements": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Financial Statements(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentFinancialStatement"
                          },
                          "attachmentRegistrationNumber": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Government Issued Certificate of Company Registration Number(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentRegistrationNumber"
                          },
                          "attachmentSourceOfFunds": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Source of Funds Certification(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentPof"
                          },
                          "attachmentTaxIdNumber": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Tax Identification Number or Equivalent(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentTaxIdNumber"
                          }
                        },
                        "description": "Business Information",
                        "x-readme-ref-name": "BusinessInfo"
                      },
                      "shareholders": {
                        "type": "array",
                        "description": "Shareholder Information List",
                        "items": {
                          "required": [
                            "personInfo",
                            "ratio"
                          ],
                          "type": "object",
                          "properties": {
                            "personInfo": {
                              "required": [
                                "address",
                                "attachmentAddress",
                                "attachmentFatca",
                                "attachmentIdentity",
                                "attachmentSourceOfFunds",
                                "birthday",
                                "firstName",
                                "gender",
                                "idNo",
                                "identityType",
                                "lastName",
                                "region"
                              ],
                              "type": "object",
                              "properties": {
                                "birthday": {
                                  "type": "string",
                                  "description": "yyyy-MM-dd",
                                  "example": "US"
                                },
                                "firstName": {
                                  "type": "string",
                                  "description": "First Name",
                                  "example": "John"
                                },
                                "lastName": {
                                  "type": "string",
                                  "description": "Last Name",
                                  "example": "Doe"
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
                                  "description": "The bank address.",
                                  "x-readme-ref-name": "Address"
                                },
                                "gender": {
                                  "type": "string",
                                  "description": "Country of Citizenship in ISO 3166-1 alpha-2 format",
                                  "example": "MALE",
                                  "enum": [
                                    "MALE",
                                    "FEMALE"
                                  ]
                                },
                                "identityType": {
                                  "type": "string",
                                  "description": "Identity Type",
                                  "example": "PASSPORT",
                                  "enum": [
                                    "CN-RIC",
                                    "PASSPORT"
                                  ]
                                },
                                "attachmentAddress": {
                                  "required": [
                                    "fileId"
                                  ],
                                  "type": "object",
                                  "properties": {
                                    "fileId": {
                                      "type": "string",
                                      "description": "File Id",
                                      "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                                    }
                                  },
                                  "description": "Proof of Address",
                                  "x-readme-ref-name": "AttachmentPoa"
                                },
                                "region": {
                                  "type": "string",
                                  "description": "Region",
                                  "example": "CA"
                                },
                                "idNo": {
                                  "type": "string",
                                  "description": "ID Number",
                                  "example": "123456789"
                                },
                                "attachmentIdentity": {
                                  "required": [
                                    "fileId"
                                  ],
                                  "type": "object",
                                  "properties": {
                                    "fileId": {
                                      "type": "string",
                                      "description": "File Id",
                                      "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                                    }
                                  },
                                  "description": "Certificate of Identification(pdf/jpeg/png, limit 8M)",
                                  "x-readme-ref-name": "AttachmentIdentity"
                                },
                                "attachmentFatca": {
                                  "required": [
                                    "fileId"
                                  ],
                                  "type": "object",
                                  "properties": {
                                    "fileId": {
                                      "type": "string",
                                      "description": "File Id",
                                      "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                                    }
                                  },
                                  "description": "FATCA – W8Ben or W9 Filing(pdf/jpeg/png, limit 8M)",
                                  "x-readme-ref-name": "AttachmentFatca"
                                },
                                "attachmentSourceOfFunds": {
                                  "required": [
                                    "fileId"
                                  ],
                                  "type": "object",
                                  "properties": {
                                    "fileId": {
                                      "type": "string",
                                      "description": "File Id",
                                      "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                                    }
                                  },
                                  "description": "Source of Funds Certification(pdf/jpeg/png, limit 8M)",
                                  "x-readme-ref-name": "AttachmentPof"
                                }
                              },
                              "description": "Personal Information",
                              "x-readme-ref-name": "PersonInfo"
                            },
                            "ratio": {
                              "type": "string",
                              "description": "Shareholder Percentage",
                              "example": "0.5"
                            }
                          },
                          "description": "Shareholder Information List",
                          "x-readme-ref-name": "ShareholdersItem"
                        }
                      },
                      "personInfo": {
                        "required": [
                          "address",
                          "attachmentAddress",
                          "attachmentFatca",
                          "attachmentIdentity",
                          "attachmentSourceOfFunds",
                          "birthday",
                          "firstName",
                          "gender",
                          "idNo",
                          "identityType",
                          "lastName",
                          "region"
                        ],
                        "type": "object",
                        "properties": {
                          "birthday": {
                            "type": "string",
                            "description": "yyyy-MM-dd",
                            "example": "US"
                          },
                          "firstName": {
                            "type": "string",
                            "description": "First Name",
                            "example": "John"
                          },
                          "lastName": {
                            "type": "string",
                            "description": "Last Name",
                            "example": "Doe"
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
                            "description": "The bank address.",
                            "x-readme-ref-name": "Address"
                          },
                          "gender": {
                            "type": "string",
                            "description": "Country of Citizenship in ISO 3166-1 alpha-2 format",
                            "example": "MALE",
                            "enum": [
                              "MALE",
                              "FEMALE"
                            ]
                          },
                          "identityType": {
                            "type": "string",
                            "description": "Identity Type",
                            "example": "PASSPORT",
                            "enum": [
                              "CN-RIC",
                              "PASSPORT"
                            ]
                          },
                          "attachmentAddress": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Proof of Address",
                            "x-readme-ref-name": "AttachmentPoa"
                          },
                          "region": {
                            "type": "string",
                            "description": "Region",
                            "example": "CA"
                          },
                          "idNo": {
                            "type": "string",
                            "description": "ID Number",
                            "example": "123456789"
                          },
                          "attachmentIdentity": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Certificate of Identification(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentIdentity"
                          },
                          "attachmentFatca": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "FATCA – W8Ben or W9 Filing(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentFatca"
                          },
                          "attachmentSourceOfFunds": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Source of Funds Certification(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentPof"
                          }
                        },
                        "description": "Personal Information",
                        "x-readme-ref-name": "PersonInfo"
                      }
                    },
                    "x-readme-ref-name": "CompanyInfoDetail"
                  },
                  {
                    "required": [
                      "personInfo",
                      "personType"
                    ],
                    "type": "object",
                    "properties": {
                      "personType": {
                        "type": "string",
                        "description": "Person Type",
                        "example": "INDIVIDUAL",
                        "default": "INDIVIDUAL",
                        "enum": [
                          "INDIVIDUAL"
                        ]
                      },
                      "personInfo": {
                        "required": [
                          "address",
                          "attachmentAddress",
                          "attachmentFatca",
                          "attachmentIdentity",
                          "attachmentSourceOfFunds",
                          "birthday",
                          "firstName",
                          "gender",
                          "idNo",
                          "identityType",
                          "lastName",
                          "region"
                        ],
                        "type": "object",
                        "properties": {
                          "birthday": {
                            "type": "string",
                            "description": "yyyy-MM-dd",
                            "example": "US"
                          },
                          "firstName": {
                            "type": "string",
                            "description": "First Name",
                            "example": "John"
                          },
                          "lastName": {
                            "type": "string",
                            "description": "Last Name",
                            "example": "Doe"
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
                            "description": "The bank address.",
                            "x-readme-ref-name": "Address"
                          },
                          "gender": {
                            "type": "string",
                            "description": "Country of Citizenship in ISO 3166-1 alpha-2 format",
                            "example": "MALE",
                            "enum": [
                              "MALE",
                              "FEMALE"
                            ]
                          },
                          "identityType": {
                            "type": "string",
                            "description": "Identity Type",
                            "example": "PASSPORT",
                            "enum": [
                              "CN-RIC",
                              "PASSPORT"
                            ]
                          },
                          "attachmentAddress": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Proof of Address",
                            "x-readme-ref-name": "AttachmentPoa"
                          },
                          "region": {
                            "type": "string",
                            "description": "Region",
                            "example": "CA"
                          },
                          "idNo": {
                            "type": "string",
                            "description": "ID Number",
                            "example": "123456789"
                          },
                          "attachmentIdentity": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Certificate of Identification(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentIdentity"
                          },
                          "attachmentFatca": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "FATCA – W8Ben or W9 Filing(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentFatca"
                          },
                          "attachmentSourceOfFunds": {
                            "required": [
                              "fileId"
                            ],
                            "type": "object",
                            "properties": {
                              "fileId": {
                                "type": "string",
                                "description": "File Id",
                                "example": "6b4ed6df-fb42-4f7c-a9e2-f35f99056a90"
                              }
                            },
                            "description": "Source of Funds Certification(pdf/jpeg/png, limit 8M)",
                            "x-readme-ref-name": "AttachmentPof"
                          }
                        },
                        "description": "Personal Information",
                        "x-readme-ref-name": "PersonInfo"
                      }
                    },
                    "x-readme-ref-name": "PersonInfoDetail"
                  }
                ]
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
                        "accountId": {
                          "type": "string",
                          "description": "The UUID of the Account.",
                          "example": "123e4567-e89b-12d3-a456-426614174000"
                        },
                        "accountName": {
                          "type": "string",
                          "description": "Account Name",
                          "example": "My Business Account"
                        },
                        "id": {
                          "type": "string",
                          "description": "Unique ID generated for the entity.",
                          "example": "123e4567-e89b-12d3-a456-426614174000"
                        },
                        "status": {
                          "type": "string",
                          "description": "Status of the legal entity onboarding process:\n- **PENDING** — The application has been submitted and is awaiting processing.\n- **PROCESSING** — The application is under review or verification.\n- **AWAIT_ADDITIONAL** — Additional information or documents are required from the applicant.\n- **REVIEW_ADDITIONAL** — The additional documents submitted are being reviewed.\n- **REQUEST** — The entity has requested activation or modification.\n- **FROZEN** — The account or entity has been temporarily frozen due to compliance or risk reasons.\n- **FAILED** — The onboarding or verification process failed.\n- **DELETED** — The entity record has been deleted or permanently deactivated.\n- **INACTIVE** — The entity or account exists but is not yet active.\n- **ACTIVE** — The entity or account is fully active and operational.\n",
                          "example": "PENDING",
                          "enum": [
                            "PENDING",
                            "PROCESSING",
                            "AWAIT_ADDITIONAL",
                            "REVIEW_ADDITIONAL",
                            "REQUEST",
                            "FROZEN",
                            "FAILED",
                            "DELETED",
                            "INACTIVE",
                            "ACTIVE"
                          ]
                        }
                      },
                      "description": "Response data, null if error",
                      "x-readme-ref-name": "CreateLegalEntitiesRespDTO"
                    }
                  },
                  "x-readme-ref-name": "ApiPageResultCreateLegalEntitiesRespDTO"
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