# Get required fields for a payee

Get the required fields for making payments to corporate or individual bank accounts in various countries and currencies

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
    "/open-api/v3/payees/required-fields": {
      "get": {
        "tags": [
          "Payouts"
        ],
        "summary": "Get required fields for a payee",
        "description": "Get the required fields for making payments to corporate or individual bank accounts in various countries and currencies",
        "operationId": "get-payee-required-fields",
        "parameters": [
          {
            "name": "paymentType",
            "in": "query",
            "description": "Payment to company or individual bank account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Payment to company or individual bank account.",
              "example": "COMPANY",
              "enum": [
                "COMPANY",
                "INDIVIDUAL"
              ]
            },
            "example": "COMPANY"
          },
          {
            "name": "currency",
            "in": "query",
            "description": "Currency code.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Currency code.",
              "example": "USD",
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
            "example": "USD"
          },
          {
            "name": "country",
            "in": "query",
            "description": "Country code. Formatted as a two-letter country code specified in ISO 3166-1 alpha-2.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Country code. Formatted as a two-letter country code specified in ISO 3166-1 alpha-2.",
              "example": "US"
            },
            "example": "US"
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
                      "type": "array",
                      "description": "data",
                      "items": {
                        "type": "object",
                        "properties": {
                          "paymentMethod": {
                            "type": "string",
                            "description": "Payment method. This parameter belongs to LOCAL except SWIFT, For example, ACH is a local in the United States.\"ACH\", \"WIRE\", \"EFT\", \"SEPA\", \"FPS\", \"CHATS\", \"LOCAL\", \"IBG\", \"FAST\", \"AUS_PAY_NET\", \"FED_WIRE\", \"SWIFT\""
                          },
                          "fields": {
                            "type": "array",
                            "description": "Fields info.",
                            "items": {
                              "type": "object",
                              "properties": {
                                "filedName": {
                                  "type": "string",
                                  "description": "Field name."
                                },
                                "validationRules": {
                                  "type": "array",
                                  "description": "Validation rules.",
                                  "items": {
                                    "type": "object",
                                    "properties": {
                                      "routingCodeType": {
                                        "type": "string",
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
                                      "fieldName": {
                                        "type": "string"
                                      },
                                      "max": {
                                        "type": "number",
                                        "description": "The maximum value, String type is the maximum length, number type is the maximum value"
                                      },
                                      "min": {
                                        "type": "number",
                                        "description": "Minimum value, String type is the maximum length, number type is the minimum value"
                                      },
                                      "regex": {
                                        "type": "string"
                                      }
                                    },
                                    "description": "Validation rules.",
                                    "x-readme-ref-name": "RequiredFieldVO"
                                  }
                                }
                              },
                              "description": "Fields info.",
                              "x-readme-ref-name": "PayeeRoutingCodeFieldInfo"
                            }
                          }
                        },
                        "description": "data",
                        "x-readme-ref-name": "PayeeRequiredFieldVO"
                      }
                    }
                  },
                  "x-readme-ref-name": "PayeeRequiredRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": [
                    {
                      "paymentMethod": "CHATS",
                      "fields": [
                        {
                          "fieldName": "lastName",
                          "verificationRules": [
                            {
                              "fieldName": "lastName",
                              "max": "70",
                              "min": "1",
                              "regex": "^[a-zA-Z0-9\\s/\\-?:().,'+]{1,70}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "paymentType",
                          "verificationRules": [
                            {
                              "fieldName": "paymentType",
                              "regex": "COMPANY|INDIVIDUAL"
                            }
                          ]
                        },
                        {
                          "fieldName": "currency",
                          "verificationRules": [
                            {
                              "fieldName": "currency",
                              "max": "3",
                              "min": "3",
                              "regex": "^[A-Z]{3}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "bankName",
                          "verificationRules": [
                            {
                              "fieldName": "bankName",
                              "max": "70",
                              "min": "1",
                              "regex": "^[A-Za-z0-9\\s.,\\-'()&]{1,70}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "bankAddress",
                          "verificationRules": [
                            {
                              "fieldName": "country",
                              "max": "2",
                              "min": "2",
                              "regex": "^[A-Z]{2}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "billingAddress",
                          "verificationRules": [
                            {
                              "fieldName": "country",
                              "max": "2",
                              "min": "2",
                              "regex": "^[A-Z]{2}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "paymentMethod",
                          "verificationRules": [
                            {
                              "fieldName": "paymentMethod",
                              "regex": "CHATS"
                            }
                          ]
                        },
                        {
                          "fieldName": "accountNumber",
                          "verificationRules": [
                            {
                              "fieldName": "accountNumber",
                              "max": "34",
                              "min": "1",
                              "regex": "^[A-Za-z0-9]{1,34}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "routingCodeList",
                          "verificationRules": [
                            {
                              "routingCodeType": "BANK_CODE"
                            },
                            {
                              "routingCodeType": "BRANCH_CODE"
                            }
                          ]
                        }
                      ]
                    },
                    {
                      "paymentMethod": "SWIFT",
                      "fields": [
                        {
                          "fieldName": "lastName",
                          "verificationRules": [
                            {
                              "fieldName": "lastName",
                              "max": "70",
                              "min": "1",
                              "regex": "^[a-zA-Z0-9\\s/\\-?:().,'+]{1,70}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "paymentType",
                          "verificationRules": [
                            {
                              "fieldName": "paymentType",
                              "regex": "COMPANY|INDIVIDUAL"
                            }
                          ]
                        },
                        {
                          "fieldName": "currency",
                          "verificationRules": [
                            {
                              "fieldName": "currency",
                              "max": "3",
                              "min": "3",
                              "regex": "^[A-Z]{3}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "bankName",
                          "verificationRules": [
                            {
                              "fieldName": "bankName",
                              "max": "70",
                              "min": "1",
                              "regex": "^[A-Za-z0-9\\s.,\\-'()&]{1,70}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "bankAddress",
                          "verificationRules": [
                            {
                              "fieldName": "country",
                              "max": "2",
                              "min": "2",
                              "regex": "^[A-Z]{2}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "billingAddress",
                          "verificationRules": [
                            {
                              "fieldName": "country",
                              "max": "2",
                              "min": "2",
                              "regex": "^[A-Z]{2}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "paymentMethod",
                          "verificationRules": [
                            {
                              "fieldName": "paymentMethod",
                              "regex": "SWIFT"
                            }
                          ]
                        },
                        {
                          "fieldName": "accountNumber",
                          "verificationRules": [
                            {
                              "fieldName": "accountNumber",
                              "max": "34",
                              "min": "1",
                              "regex": "^[A-Za-z0-9]{1,34}$"
                            }
                          ]
                        },
                        {
                          "fieldName": "routingCodeList",
                          "verificationRules": [
                            {
                              "routingCodeType": "SWIFT_CODE"
                            }
                          ]
                        }
                      ]
                    }
                  ]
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