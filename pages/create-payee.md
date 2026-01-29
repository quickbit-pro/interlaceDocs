# Create a payee bank account

Creates a new bank account for a payee under the current user, returning the account details upon success.

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Business Transfer",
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
    "/open-api/v3/payee": {
      "post": {
        "tags": [
          "Payouts"
        ],
        "summary": "Create a payee bank account",
        "description": "Creates a new bank account for a payee under the current user, returning the account details upon success.",
        "operationId": "create-payee",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "title": "Account",
                "required": [
                  "accountId",
                  "accountNumber",
                  "bankAddress",
                  "currency",
                  "lastName",
                  "payeeAddress",
                  "paymentMethod",
                  "paymentType",
                  "routingCodeList"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the account."
                  },
                  "firstName": {
                    "type": "string",
                    "description": "Recipient's first name. Example: John",
                    "example": "John"
                  },
                  "lastName": {
                    "type": "string",
                    "description": "Recipient's last name. Example: Smith",
                    "example": "Smith"
                  },
                  "paymentType": {
                    "type": "string",
                    "description": "Payment to company or individual bank account.",
                    "enum": [
                      "COMPANY",
                      "INDIVIDUAL"
                    ]
                  },
                  "currency": {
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
                  },
                  "accountNumber": {
                    "type": "string",
                    "description": "Account number."
                  },
                  "bankName": {
                    "type": "string",
                    "description": "Bank name."
                  },
                  "routingCodeList": {
                    "type": "array",
                    "description": "Routing code.",
                    "items": {
                      "required": [
                        "routingCodeType",
                        "routingCodeValue"
                      ],
                      "type": "object",
                      "properties": {
                        "routingCodeType": {
                          "type": "string",
                          "description": "Routing code",
                          "enum": [
                            "ROUTING_NUMBER",
                            "ACH_CODE",
                            "BSB_CODE",
                            "SORT_CODE",
                            "IBAN",
                            "BANK_CODE",
                            "BRANCH_CODE",
                            "PHONE_NUMBER",
                            "SWIFT_CODE"
                          ]
                        },
                        "routingCodeValue": {
                          "type": "string",
                          "description": "Routing code value"
                        }
                      },
                      "description": "Routing code",
                      "x-readme-ref-name": "RoutingCodeDTO"
                    }
                  },
                  "bankAddress": {
                    "required": [
                      "country"
                    ],
                    "type": "object",
                    "properties": {
                      "country": {
                        "type": "string",
                        "description": "Two-letter country code, as defined in ISO 3166-1 alpha-2. Example: US"
                      },
                      "city": {
                        "type": "string",
                        "description": "City. English letters only."
                      },
                      "state": {
                        "type": "string",
                        "description": "State / County / Province / Region. If the country is US or Canada, then district is required and should use the two-letter code for the subdivision. English letters only."
                      },
                      "postalCode": {
                        "type": "string",
                        "description": "Postal / ZIP code of the address."
                      },
                      "addressLine1": {
                        "type": "string",
                        "description": "Line one of the street address."
                      },
                      "addressLine2": {
                        "type": "string",
                        "description": "Line two of the street address."
                      }
                    },
                    "description": "Payee's bank address.",
                    "x-readme-ref-name": "PaymentPayeeBankAddressDTO"
                  },
                  "payeeAddress": {
                    "type": "object",
                    "properties": {
                      "country": {
                        "type": "string",
                        "description": "Two-letter country code, as defined in ISO 3166-1 alpha-2. Example: US"
                      },
                      "city": {
                        "type": "string",
                        "description": "City. English letters only."
                      },
                      "state": {
                        "type": "string",
                        "description": "State / County / Province / Region. If the country is US or Canada, then district is required and should use the two-letter code for the subdivision. English letters only."
                      },
                      "postalCode": {
                        "type": "string",
                        "description": "Postal / ZIP code of the address."
                      },
                      "addressLine1": {
                        "type": "string",
                        "description": "Primary address line (Street address / PO Box / Company name). English letters only, numbers and common symbols allowed."
                      },
                      "addressLine2": {
                        "type": "string",
                        "description": "Secondary address line (Apartment / Suite / Unit / Building). English letters only, numbers and common symbols allowed."
                      }
                    },
                    "description": "Payee Address",
                    "x-readme-ref-name": "Address"
                  },
                  "paymentMethod": {
                    "type": "string",
                    "description": "Payment method. This parameter belongs to LOCAL except SWIFT, For example, ACH is a local in the United States.",
                    "enum": [
                      "ACH",
                      "EFT",
                      "SEPA",
                      "FPS",
                      "CHATS",
                      "LOCAL",
                      "IBG",
                      "FAST",
                      "AUS_PAY_NET",
                      "FED_WIRE",
                      "SWIFT"
                    ]
                  },
                  "comments": {
                    "maxLength": 200,
                    "type": "string",
                    "description": "Remark"
                  }
                },
                "description": "Relevant fields for bank accounts.",
                "x-readme-ref-name": "CreatePayeeReqDTO"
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
                        "accountNumber",
                        "bankAddress",
                        "currency",
                        "id",
                        "lastName",
                        "routingCodeList",
                        "userName"
                      ],
                      "type": "object",
                      "properties": {
                        "id": {
                          "type": "string",
                          "description": "Unique ID generated for the entity."
                        },
                        "firstName": {
                          "type": "string",
                          "description": "Recipient's first name. When paymentType is COMPANY, return empty"
                        },
                        "lastName": {
                          "type": "string",
                          "description": "Recipient's last name."
                        },
                        "userName": {
                          "type": "string",
                          "description": "Recipient's username, automatically generated by concatenating first name and last name. Example: JohnSmith",
                          "example": "JohnSmith"
                        },
                        "accountId": {
                          "type": "string",
                          "description": "The UUID of the account."
                        },
                        "paymentType": {
                          "type": "string",
                          "description": "Payment to company or individual bank account.",
                          "enum": [
                            "COMPANY",
                            "INDIVIDUAL"
                          ]
                        },
                        "currency": {
                          "type": "string",
                          "description": "Currency code."
                        },
                        "accountNumber": {
                          "type": "string",
                          "description": "Account number"
                        },
                        "bankName": {
                          "type": "string",
                          "description": "Bank name"
                        },
                        "routingCodeList": {
                          "type": "array",
                          "description": "Routing code",
                          "items": {
                            "required": [
                              "routingCodeType",
                              "routingCodeValue"
                            ],
                            "type": "object",
                            "properties": {
                              "routingCodeType": {
                                "type": "string",
                                "description": "Routing code",
                                "enum": [
                                  "ROUTING_NUMBER",
                                  "ACH_CODE",
                                  "BSB_CODE",
                                  "SORT_CODE",
                                  "IBAN",
                                  "BANK_CODE",
                                  "BRANCH_CODE",
                                  "PHONE_NUMBER",
                                  "SWIFT_CODE"
                                ]
                              },
                              "routingCodeValue": {
                                "type": "string",
                                "description": "Routing code value"
                              }
                            },
                            "description": "Routing code",
                            "x-readme-ref-name": "RoutingCodeDTO"
                          }
                        },
                        "bankAddress": {
                          "required": [
                            "country"
                          ],
                          "type": "object",
                          "properties": {
                            "country": {
                              "type": "string",
                              "description": "Two-letter country code, as defined in ISO 3166-1 alpha-2. Example: US"
                            },
                            "city": {
                              "type": "string",
                              "description": "City. English letters only."
                            },
                            "state": {
                              "type": "string",
                              "description": "State / County / Province / Region. If the country is US or Canada, then district is required and should use the two-letter code for the subdivision. English letters only."
                            },
                            "postalCode": {
                              "type": "string",
                              "description": "Postal / ZIP code of the address."
                            },
                            "addressLine1": {
                              "type": "string",
                              "description": "Line one of the street address."
                            },
                            "addressLine2": {
                              "type": "string",
                              "description": "Line two of the street address."
                            }
                          },
                          "description": "Bank address",
                          "x-readme-ref-name": "PaymentPayeeAddressDTO"
                        },
                        "payeeAddress": {
                          "type": "object",
                          "properties": {
                            "country": {
                              "type": "string",
                              "description": "Two-letter country code, as defined in ISO 3166-1 alpha-2. Example: US"
                            },
                            "city": {
                              "type": "string",
                              "description": "City. English letters only."
                            },
                            "state": {
                              "type": "string",
                              "description": "State / County / Province / Region. If the country is US or Canada, then district is required and should use the two-letter code for the subdivision. English letters only."
                            },
                            "postalCode": {
                              "type": "string",
                              "description": "Postal / ZIP code of the address."
                            },
                            "addressLine1": {
                              "type": "string",
                              "description": "Primary address line (Street address / PO Box / Company name). English letters only, numbers and common symbols allowed."
                            },
                            "addressLine2": {
                              "type": "string",
                              "description": "Secondary address line (Apartment / Suite / Unit / Building). English letters only, numbers and common symbols allowed."
                            }
                          },
                          "description": "Payee Address",
                          "x-readme-ref-name": "Address"
                        },
                        "comments": {
                          "maxLength": 200,
                          "type": "string",
                          "description": "Remark"
                        },
                        "status": {
                          "maxLength": 200,
                          "type": "string",
                          "description": "Possible status values:\nPENDING: Processing\nREQUEST: Requires additional information\nREVIEWING: Under review\nPASSED: Approved\nCANCELED: Canceled\nBLACK_LISTED: Blocked\nNA: Not applicable\nACTIVE: Active\nDELETED: Deleted\nINACTIVE: Disabled\nTO_BE_MODIFIED: Requires modification\n"
                        }
                      },
                      "description": "result",
                      "x-readme-ref-name": "PayoutPayee"
                    }
                  },
                  "x-readme-ref-name": "PayoutPayeeRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "1887752549419732994",
                    "firstName": "USD-US-local-chat-002",
                    "lastName": "",
                    "userName": "USD-US-local-chat-002",
                    "paymentType": "COMPANY",
                    "currency": "USD",
                    "accountNumber": "345678909876545678",
                    "bankName": "LUSTER SPAREBANK",
                    "accountId": "d644d1ee-4dc0-42f2-8f01-3e142a06d4bc",
                    "routingCodeList": [
                      {
                        "routingCodeType": "ACH_CODE",
                        "routingCodeValue": "314074269"
                      }
                    ],
                    "status": "ACTIVE",
                    "bankAddress": {
                      "country": "US",
                      "city": "LUSTER",
                      "state": "LUSTER",
                      "postalCode": "99999",
                      "addressLine1": "LUSTER",
                      "addressLine2": "LUSTER"
                    },
                    "payeeAddress": {
                      "country": "US",
                      "city": "LUSTER",
                      "state": "LUSTER",
                      "postalCode": "99999",
                      "addressLine1": "LUSTER",
                      "addressLine2": "LUSTER"
                    }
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