# List all payouts

Retrieves a list of all payout transactions for the current user, optionally supporting pagination and filtering.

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
    "/open-api/v3/payments": {
      "get": {
        "tags": [
          "Payouts"
        ],
        "summary": "List all payouts",
        "description": "Retrieves a list of all payout transactions for the current user, optionally supporting pagination and filtering.",
        "operationId": "list-payouts",
        "parameters": [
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
            "description": "The page to be returned, counting from 1 as the first page.",
            "required": false,
            "schema": {
              "minimum": 1,
              "type": "string",
              "description": "The page to be returned, counting from 1 as the first page.",
              "format": "number",
              "example": 1,
              "default": "1"
            },
            "example": 1
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the account."
            }
          },
          {
            "name": "id",
            "in": "query",
            "description": "Id",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Id"
            }
          },
          {
            "name": "currency",
            "in": "query",
            "description": "Currency code.",
            "required": false,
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
            "name": "clientTransactionId",
            "in": "query",
            "description": "Client transaction id (Idempotent ID)",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Client transaction id (Idempotent ID)"
            }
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
                          "description": "Data list",
                          "items": {
                            "required": [
                              "accountId",
                              "balanceId",
                              "businessId",
                              "businessTypeCode",
                              "clientTransactionId",
                              "createTime",
                              "fees",
                              "fromAmount",
                              "fromCurrency",
                              "message",
                              "payeeId",
                              "status",
                              "toAmount",
                              "toCurrency"
                            ],
                            "type": "object",
                            "properties": {
                              "clientTransactionId": {
                                "type": "string",
                                "description": "Client transaction id"
                              },
                              "businessId": {
                                "type": "string",
                                "description": "Business ID: Depending on the payment type, this field returns the corresponding business ID.\nIf the payment type is 0, this will return the global account ID.\nIf the payment type is 1, this will return the crypto asset ID."
                              },
                              "businessTypeCode": {
                                "type": "integer",
                                "description": "The businessType field is used to indicate the type of payment. The value of this field can be one of the following:\n0: Represents a global account payment type.\n1: Represents a crypto asset payment type.\n",
                                "format": "int32"
                              },
                              "balanceId": {
                                "type": "string",
                                "description": "This is the unique identifier for the wallet involved in the transaction."
                              },
                              "payeeId": {
                                "type": "string",
                                "description": "This is the unique identifier for the beneficiary (recipient) of the payment."
                              },
                              "accountId": {
                                "type": "string",
                                "description": "This is accountId."
                              },
                              "fromAmount": {
                                "type": "string",
                                "description": "Payment amount"
                              },
                              "fromCurrency": {
                                "type": "string",
                                "description": "Payment currency"
                              },
                              "toAmount": {
                                "type": "string",
                                "description": "Amount received"
                              },
                              "toCurrency": {
                                "type": "string",
                                "description": "Currency of arrival"
                              },
                              "status": {
                                "type": "string",
                                "description": "The status of the transaction. Possible values are:\nPENDING: The transaction is pending.\nCLOSED: The transaction is completed.\nFAIL: The transaction has failed."
                              },
                              "message": {
                                "type": "string",
                                "description": "Additional information or details about the transaction (e.g., error messages or status descriptions).\n"
                              },
                              "refund": {
                                "required": [
                                  "amount",
                                  "currency"
                                ],
                                "type": "object",
                                "properties": {
                                  "amount": {
                                    "type": "string",
                                    "description": "Magnitude of the amount, in units of the currency, with a ."
                                  },
                                  "currency": {
                                    "type": "string",
                                    "description": "Currency code for the amount."
                                  }
                                },
                                "description": "Refund info.",
                                "x-readme-ref-name": "PayoutRefundNest"
                              },
                              "createTime": {
                                "type": "string",
                                "description": "The timestamp (in milliseconds) when the transaction was created."
                              },
                              "fees": {
                                "type": "array",
                                "description": "This field contains details about the fees associated with the transaction. Refer to the Fee Resource for more information.",
                                "items": {
                                  "required": [
                                    "amount",
                                    "currency",
                                    "feeType"
                                  ],
                                  "type": "object",
                                  "properties": {
                                    "currency": {
                                      "type": "string",
                                      "description": "Currency code for the amount."
                                    },
                                    "amount": {
                                      "type": "string",
                                      "description": "Magnitude of the amount, in units of the currency, with a .",
                                      "example": "3.14"
                                    },
                                    "feeType": {
                                      "type": "integer",
                                      "description": "Specifies the handling fee charged for the transaction.\n0: This field represents the handling fee charged by the platform for processing the transaction.\n",
                                      "format": "int32",
                                      "example": 0,
                                      "default": 0,
                                      "enum": [
                                        0
                                      ]
                                    }
                                  },
                                  "x-readme-ref-name": "PayoutMoneyBO"
                                }
                              }
                            },
                            "description": "Data",
                            "x-readme-ref-name": "Payout"
                          }
                        }
                      },
                      "description": "Data",
                      "x-readme-ref-name": "PayoutPageResponse"
                    }
                  },
                  "x-readme-ref-name": "PayoutPageRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "total": "383",
                    "list": [
                      {
                        "clientTransactionId": "27085007-8f33-4d1b-b775-71452008eeca",
                        "id": "1e661454-82e5-4e75-876a-b909cb3e4df9",
                        "businessTypeCode": 0,
                        "balanceId": "d644d1ee-4dc0-42f2-8f01-3e142a06d4bc",
                        "payeeId": "1892884241312153602",
                        "fromAmount": "2000",
                        "fromCurrency": "USD",
                        "toAmount": "267.92",
                        "toCurrency": "USD",
                        "accountId": "d644d1ee-4dc0-42f2-8f01-3e142a06d4bc",
                        "status": "CLOSED",
                        "message": "Success",
                        "refund": {
                          "amount": "239.92",
                          "currency": "USD"
                        },
                        "createTime": "1739155110365",
                        "fees": [
                          {
                            "amount": "2",
                            "currency": "USD",
                            "feeType": 0
                          }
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