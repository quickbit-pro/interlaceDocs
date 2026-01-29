# List Infinity Card transactions

If both startTime and endTime are null. It automatically sets a default time range: endTime is set to the end of the current day, and startTime is set to 180 days before that end time.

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
    "/open-api/v3/cards/transaction-list": {
      "get": {
        "tags": [
          "Card Transaction"
        ],
        "summary": "List Infinity Card transactions",
        "operationId": "listCardTransactions",
        "parameters": [
          {
            "name": "id",
            "in": "query",
            "description": "The UUID of the Transaction.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the Transaction.",
              "format": "uuid"
            }
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account. (The default value is the master account id) ",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account. (The default value is the master account id) ",
              "format": "uuid"
            }
          },
          {
            "name": "clientTransactionId",
            "in": "query",
            "description": "Client transaction id.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Client transaction id."
            }
          },
          {
            "name": "cardId",
            "in": "query",
            "description": "The UUID of the Card.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The UUID of the Card.",
              "format": "uuid"
            }
          },
          {
            "name": "type",
            "in": "query",
            "description": "Transaction type: Values: 0:Credit, 1:Consumption, 2:TransferIn, 3:TransferOut, 4:Refund, 5:UnKnow, 6:DeleteCardRefund, 7:Fee_CreateCard, 8:Fee_Credit, 9:Fee_Consumption, 10:Declined_Fee, 11:Frozen, 12:UnFrozen, 13:CardWithdraw, 14:Reversal",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Transaction type: Values: 0:Credit, 1:Consumption, 2:TransferIn, 3:TransferOut, 4:Refund, 5:UnKnow, 6:DeleteCardRefund, 7:Fee_CreateCard, 8:Fee_Credit, 9:Fee_Consumption, 10:Declined_Fee, 11:Frozen, 12:UnFrozen, 13:CardWithdraw, 14:Reversal"
            }
          },
          {
            "name": "status",
            "in": "query",
            "description": "Transaction status. values: `CLOSED`,`PENDING`,`FAIL`",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Transaction status. values: `CLOSED`,`PENDING`,`FAIL`"
            }
          },
          {
            "name": "startTime",
            "in": "query",
            "description": "Transaction start time.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Transaction start time.",
              "format": "timestamp"
            }
          },
          {
            "name": "endTime",
            "in": "query",
            "description": "Transaction end time.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "Transaction end time.",
              "format": "timestamp"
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
                        "list": {
                          "type": "array",
                          "description": "List of data items",
                          "items": {
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string"
                              },
                              "accountId": {
                                "type": "string",
                                "description": "Associated account ID"
                              },
                              "cardId": {
                                "type": "string",
                                "description": "Associated card ID"
                              },
                              "cardholderId": {
                                "type": "string",
                                "description": "Cardholder ID"
                              },
                              "cardTransactionId": {
                                "type": "string",
                                "description": "Card transaction ID"
                              },
                              "currency": {
                                "type": "string",
                                "description": "Currency code"
                              },
                              "amount": {
                                "type": "string",
                                "description": "Transaction amount"
                              },
                              "fee": {
                                "type": "string",
                                "description": "Transaction fee, The fee is not included in the `amount`."
                              },
                              "feeDetails": {
                                "type": "array",
                                "description": "Transaction fee details,Detail items of `fee`",
                                "items": {
                                  "type": "object",
                                  "properties": {
                                    "amount": {
                                      "type": "string",
                                      "description": "Amount"
                                    },
                                    "currency": {
                                      "type": "string",
                                      "description": "Currency code"
                                    },
                                    "feeType": {
                                      "type": "string",
                                      "description": "Fee Type: 0:Platform Settlement Fee, 1:Apple Pay Fee, 2:ATM Withdrawal Fee, 3:Reversal Fee, 4:Refund Fee"
                                    }
                                  },
                                  "description": "Transaction feeDetails",
                                  "x-readme-ref-name": "FeeDetail"
                                }
                              },
                              "clientTransactionId": {
                                "type": "string",
                                "description": "Client custom transaction ID"
                              },
                              "relatedCardTransactionId": {
                                "type": "string",
                                "description": "Related card transaction ID"
                              },
                              "transactionDisplayId": {
                                "type": "string",
                                "description": "transaction display id"
                              },
                              "type": {
                                "type": "integer",
                                "description": "Transaction type: Values: 0:Credit, 1:Consumption, 2:TransferIn, 3:TransferOut, 9:Fee_Consumption, 10:Declined_Fee, 14:Reversal",
                                "format": "int32"
                              },
                              "status": {
                                "type": "string",
                                "description": "Transaction status. values: CLOSED,PENDING,FAIL"
                              },
                              "merchantName": {
                                "type": "string",
                                "description": "Merchant name"
                              },
                              "mcc": {
                                "type": "string",
                                "description": "Merchant category code (MCC) ,exists in consumer transactions."
                              },
                              "mccCategory": {
                                "type": "string",
                                "description": "Industry category of MCC,exists in consumer transactions."
                              },
                              "merchantCity": {
                                "type": "string",
                                "description": "Merchant city,exists in consumer transactions."
                              },
                              "merchantCountry": {
                                "type": "string",
                                "description": "Merchant country,exists in consumer transactions."
                              },
                              "merchantState": {
                                "type": "string",
                                "description": "Merchant state/province,exists in consumer transactions."
                              },
                              "merchantZipcode": {
                                "type": "string",
                                "description": "Merchant postal code,exists in consumer transactions."
                              },
                              "merchantMid": {
                                "type": "string",
                                "description": "Merchant identification number (MID),exists in consumer transactions."
                              },
                              "transactionTime": {
                                "type": "string",
                                "description": "Transaction time"
                              },
                              "transactionCurrency": {
                                "type": "string",
                                "description": "Original transaction currency"
                              },
                              "transactionAmount": {
                                "type": "string",
                                "description": "Original transaction amount"
                              },
                              "createTime": {
                                "type": "string",
                                "description": "Creation time"
                              },
                              "completeTime": {
                                "type": "string",
                                "description": "CompleteTime time"
                              },
                              "remark": {
                                "type": "string",
                                "description": "Reason for transaction failure"
                              },
                              "detail": {
                                "type": "string",
                                "description": "some merchant info"
                              },
                              "businessCodeList": {
                                "type": "array",
                                "description": "Business code identifiers. The complete list of supported business codes and their meanings can be found in the [Business Code Reference](https://developer.interlace.money/docs/card-business-code-reference).",
                                "items": {
                                  "type": "integer",
                                  "description": "Business code identifiers. The complete list of supported business codes and their meanings can be found in the [Business Code Reference](https://developer.interlace.money/docs/card-business-code-reference).",
                                  "format": "int32"
                                }
                              },
                              "direction": {
                                "type": "integer",
                                "description": "Transaction direction: 1 - Credit (incoming funds), 2 - Debit (outgoing funds)",
                                "format": "int32"
                              }
                            },
                            "description": "List of data items",
                            "x-readme-ref-name": "CardTransactionResource"
                          }
                        },
                        "total": {
                          "type": "integer",
                          "description": "Total number of records",
                          "format": "int64"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "PageResourceCardTransactionResource"
                    }
                  },
                  "description": "card transaction resources list",
                  "x-readme-ref-name": "CardTransactionListResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": "6931c160-998d-4fb5-9638-c2ec6f47094d",
                        "accountId": "459c8d9b-de8f-4849-9a73-c9db109568b2",
                        "cardId": "051a843f-4925-499c-ab07-a7650d69ce1c",
                        "cardTransactionId": "4bca6f28-f618-453c-b7b5-d40b3c5c56ea",
                        "currency": "USD",
                        "amount": "0",
                        "fee": "0.5",
                        "feeDetails": [
                          {
                            "amount": "0.5",
                            "currency": "USD",
                            "feeType": 1
                          }
                        ],
                        "clientTransactionId": "73eb7395-df3e-4124-9962-ab4e09359855_Fee_Consumption",
                        "transactionDisplayId": "4645345456",
                        "type": 2,
                        "status": "CLOSED",
                        "merchantName": "",
                        "mcc": "",
                        "mccCategory": "",
                        "merchantCity": "",
                        "merchantCountry": "",
                        "merchantState": "",
                        "merchantZipcode": "",
                        "merchantMid": "",
                        "transactionTime": "1756191281381",
                        "transactionCurrency": "USD",
                        "transactionAmount": "125.5",
                        "createTime": "1753864648246",
                        "completeTime": "1767498148032",
                        "remark": "",
                        "direction": 1,
                        "businessCodeList": [
                          1001
                        ],
                        "detail": "Millaneous General Merchandise US"
                      }
                    ],
                    "total": "1"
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